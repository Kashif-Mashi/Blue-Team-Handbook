# BIND 9 Primary and Secondary DNS Server with TSIG

[Back to assignments](../README.md)

---

## Assignment

Build a two-server authoritative DNS setup with **BIND 9** on **CentOS Stream 9**:

- A **primary** server (`ns1`) that holds the forward zone `dns.test` and the reverse zone `56.168.192.in-addr.arpa`.
- A **secondary** server (`ns2`) that copies both zones from the primary automatically.
- Zone transfers protected with a **TSIG** key, so a transfer request without the key is refused.

---

## Lab Environment

| Item | Value |
| :--- | :--- |
| OS | CentOS Stream 9 in VirtualBox (2 CPUs, 4096 MB RAM, 10 GB disk) |
| DNS software | BIND 9.16 (`bind-9.16.50-14.el9`) |
| Primary (ns1) | `ns1.dns.test`, `192.168.56.10/24` on `enp0s8` |
| Secondary (ns2) | `ns2.dns.test`, `192.168.56.11/24` on `enp0s8` |
| NAT adapter | `enp0s3` (`10.0.2.15/24`), used for package downloads |
| Forward zone | `dns.test` |
| Reverse zone | `56.168.192.in-addr.arpa` |
| TSIG key | `ns1-ns2-key` (`hmac-sha256`) |
| Test host | `www.dns.test` = `192.168.56.50` |
| Client | Windows Command Prompt (SSH) |

---

## Theory

**DNS** turns names into IP addresses. A **zone** is the part of the DNS namespace one server is responsible for.

| Term | Meaning |
| :--- | :--- |
| Forward zone | Name to IP (`A` records), here `dns.test` |
| Reverse zone | IP to name (`PTR` records), here `56.168.192.in-addr.arpa` |
| Primary (master) | Holds the original zone files |
| Secondary (slave) | Keeps a copy of the zones and gets updates from the primary |
| `NOTIFY` | The primary tells the secondary when a zone changes |
| `AXFR` | A full zone transfer from primary to secondary |
| SOA serial | Version number of the zone. The secondary copies the zone when the primary's serial is higher |

**TSIG** (Transaction Signature) protects zone transfers with a shared secret key. Both servers hold the same key. The secondary signs its transfer request with it. The primary only answers requests that are signed with the right key, so anyone who just types `dig ... AXFR` gets nothing.

---

## Step 1: Check the Network Interfaces on ns1

```bash
ip a
```

`enp0s3` (NAT) has `10.0.2.15/24` and `enp0s8` (Host-Only) has `192.168.56.10/24`. Both are up.

![ip a on ns1](Screenshots/1.png)

---

## Step 2: Log in with SSH from Windows

From the Windows Command Prompt I connected to the primary over the Host-Only network.

```bash
ssh kashif@192.168.56.10
```

![SSH login to ns1](Screenshots/2.png)

---

## Step 3: Check the VirtualBox Network Adapters

Adapter 1 is attached to **NAT**. It gives the VM internet access for `dnf`.

![Adapter 1 NAT](Screenshots/3.png)

Adapter 2 is attached to the **VirtualBox Host-Only Ethernet Adapter**. It is the private network between Windows, ns1 and ns2.

![Adapter 2 Host-Only](Screenshots/4.png)

---

## Step 4: Set the Hostname and Find the Network Profile

```bash
sudo hostnamectl set-hostname ns1.dns.test
nmcli con show
```

| Command | Meaning |
| :--- | :--- |
| `hostnamectl set-hostname` | Set the server name to `ns1.dns.test` |
| `nmcli con show` | List the NetworkManager connection profiles with their UUIDs |

The active profile for `enp0s8` is `hostonly-ns1` with UUID `3b8f9507-3e2c-4efd-a941-e33ac0dd2bc5`. The list also holds an older, inactive profile with the same name `hostonly-ns1`, so I use the **UUID** to pick the right one.

![nmcli con show](Screenshots/5.png)

---

## Step 5: Set the Static IP and Allow SSH

```bash
sudo nmcli con mod 3b8f9507-3e2c-4efd-a941-e33ac0dd2bc5 ipv4.addresses 192.168.56.10/24 ipv4.method manual
sudo nmcli con up 3b8f9507-3e2c-4efd-a941-e33ac0dd2bc5
sudo firewall-cmd --add-service=ssh --permanent && sudo firewall-cmd --reload
ip a
```

| Part | Meaning |
| :--- | :--- |
| `nmcli con mod ... ipv4.addresses ... ipv4.method manual` | Give the profile a fixed address instead of DHCP |
| `nmcli con up` | Re-activate the profile so the change applies |
| `firewall-cmd --add-service=ssh --permanent` | Keep SSH allowed after a reboot |
| `firewall-cmd --reload` | Apply the permanent rules |

NetworkManager printed a warning about the duplicate profile name and asked for the UUID, which is what I used. The connection activated, `ssh` was already enabled (`ALREADY_ENABLED`), and both firewall commands returned `success`.

![Static IP and firewall](Screenshots/6.png)

---

## Step 6: Install BIND 9 and Generate the TSIG Key

```bash
sudo dnf install -y bind bind-utils
sudo tsig-keygen -a hmac-sha256 ns1-ns2-key | sudo tee /etc/named/tsig.key
sudo chown root:named /etc/named/tsig.key
sudo chmod 640 /etc/named/tsig.key
```

| Command | Meaning |
| :--- | :--- |
| `dnf install -y bind bind-utils` | Install the BIND server and tools such as `dig` |
| `tsig-keygen -a hmac-sha256 ns1-ns2-key` | Create a key named `ns1-ns2-key` using HMAC-SHA256 |
| `\| sudo tee /etc/named/tsig.key` | Save the key to a file and also print it |
| `chown root:named` | The `named` group may read the key |
| `chmod 640` | Owner reads and writes, group reads, others get nothing |

![Install BIND and generate key](Screenshots/7.png)

---

## Step 7: Check the Key and Back Up `named.conf`

```bash
sudo cat /etc/named/tsig.key
sudo cp /etc/named.conf /etc/named.conf.bak
```

DNF reported that `bind-32:9.16.50-14.el9` and `bind-utils` were **already installed**, so there was nothing to do. The key file holds the `ns1-ns2-key` definition with the `hmac-sha256` algorithm and a secret. The backup `named.conf.bak` is saved before I replace the original.

![Verify key and back up named.conf](Screenshots/8.png)

---

## Step 8: Configure the Primary Server

I wrote a new `/etc/named.conf` with `sudo tee /etc/named.conf >/dev/null <<'EOF'`. The heredoc (`<<'EOF'`) saves everything I type until the line `EOF` into the file.

It starts by loading the key:

```
include "/etc/named/tsig.key";
```

Main settings from the options block:

| Setting | Value | Meaning |
| :--- | :--- | :--- |
| `listen-on port 53` | `127.0.0.1; 192.168.56.10;` | Listen on localhost and the Host-Only address |
| `listen-on-v6` | `none` | No IPv6 |
| `allow-query` | `localhost; 192.168.56.0/24;` | Only the lab network may ask questions |
| `allow-recursion` | `localhost; 192.168.56.0/24;` | Only the lab network may use the server as a resolver |
| `recursion` | `yes` | Recursive queries are enabled for the allowed clients |
| `dnssec-validation` | `no` | DNSSEC validation is off |

The forward zone is a master zone. Transfers need the TSIG key and the secondary is notified:

```
zone "dns.test" IN {
    type master;
    file "data/db.dns.test";
    allow-transfer { key ns1-ns2-key; };
    also-notify { 192.168.56.11; };
    notify yes;
};
```

The reverse zone `56.168.192.in-addr.arpa` follows the same pattern with the file `data/db.192.168.56`. Its last lines are scrambled in the screenshot by the terminal display, but the zone loads and transfers correctly later in this lab.

![named.conf options and zones](Screenshots/9.png)

---

## Step 9: Create the Zone Files

Both files are written with `sudo tee ... <<'EOF'`.

**Forward zone** `/var/named/data/db.dns.test`:

```
$TTL 86400
@   IN SOA  ns1.dns.test. admin.dns.test. (
            2026122601 ; serial
            3600       ; refresh
            900        ; retry
            604800     ; expire
            86400 )    ; negative TTL
@       IN NS   ns1.dns.test.
@       IN NS   ns2.dns.test.
ns1     IN A    192.168.56.10
ns2     IN A    192.168.56.11
www     IN A    192.168.56.50
```

**Reverse zone** `/var/named/data/db.192.168.56`:

```
$TTL 86400
@   IN SOA  ns1.dns.test. admin.dns.test. (
            2026122601 ; serial
            3600       ; refresh
            900        ; retry
            604800     ; expire
            86400 )    ; negative TTL
@       IN NS   ns1.dns.test.
@       IN NS   ns2.dns.test.
10      IN PTR  ns1.dns.test.
11      IN PTR  ns2.dns.test.
50      IN PTR  www.dns.test.
```

| Record | Meaning |
| :--- | :--- |
| `SOA` | Start of authority: primary server, admin contact, serial and timers |
| `NS` | The name servers for the zone (ns1 and ns2) |
| `A` | Name to IPv4 address |
| `PTR` | IP (last number) to name |

![Zone files](Screenshots/10.png)

---

## Step 10: Set Permissions, Validate, Open the Firewall and Start named

```bash
sudo chown root:named /etc/named.conf
sudo chmod 640 /etc/named.conf
sudo chown -R named:named /var/named/data
sudo restorecon -Rv /etc/named.conf /etc/named/tsig.key /var/named

sudo named-checkconf
sudo named-checkzone dns.test /var/named/data/db.dns.test
sudo named-checkzone 56.168.192.in-addr.arpa /var/named/data/db.192.168.56

sudo firewall-cmd --add-service=dns --permanent && sudo firewall-cmd --reload
sudo systemctl enable --now named
dig @192.168.56.10 www.dns.test +short
```

| Command | Meaning |
| :--- | :--- |
| `chown` and `chmod` | The `named` user must be able to read the config and write in `/var/named/data` |
| `restorecon -Rv` | Reset the SELinux labels so `named` may use these files |
| `named-checkconf` | Check `named.conf` for syntax errors. No output means no errors |
| `named-checkzone` | Check a zone file and print the loaded serial |
| `firewall-cmd --add-service=dns` | Allow DNS (port 53) through the firewall |
| `systemctl enable --now named` | Start the DNS server now and at every boot |
| `dig @192.168.56.10 www.dns.test +short` | Ask ns1 for the address of `www.dns.test` |

Results: both zones loaded with serial `2026122601` and returned `OK`, both firewall commands returned `success`, and the `dig` query answered **`192.168.56.50`**.

![Validation, firewall and first query](Screenshots/11.png)

---

## Step 11: Clone ns1 to Create ns2

Instead of installing BIND again, I cloned the finished ns1 VM. A clone already has BIND, the TSIG key and the firewall rule.

First I shut ns1 down from its terminal:

```bash
poweroff
```

![poweroff on ns1](Screenshots/12.png)

In VirtualBox Manager the VM `centos os` shows **Powered Off**. A right-click opens the menu, and I chose **Clone...**.

![Clone menu](Screenshots/13.png)

In the Clone dialog I kept **Full Clone** (an independent copy) with **Current Machine State**. The MAC address policy is **Generate new MAC addresses for all network adapters**, so ns2 does not share MAC addresses with ns1.

![Clone dialog](Screenshots/14.png)

---

## Step 12: Rename ns2 and Change Its IP

On the clone I set the new hostname and changed the Host-Only address to `192.168.56.11`.

```bash
sudo hostnamectl set-hostname ns2.dns.test
nmcli -t -f NAME,UUID,DEVICE con show --active
sudo nmcli con mod 3b8f9507-3e2c-4efd-a941-e33ac0dd2bc5 connection.id hostonly-ns2
```

A few commands failed on the way and are visible in the screenshot: the first `nmcli` call had spaces inside the `-f` list, one UUID was mistyped, and the duplicate profile name caused warnings. Renaming the profile to `hostonly-ns2` removed the duplicate-name problem.

![ns2 hostname and profile](Screenshots/15.png)

Then I set the static address and restarted the connection:

```bash
sudo nmcli con mod hostonly-ns2 ipv4.addresses 192.168.56.11/24 ipv4.method manual
sudo nmcli con down hostonly-ns2
sudo nmcli con up hostonly-ns2
nmcli -t -f NAME,UUID,DEVICE con show --active
ip -br addr show enp0s8
```

`ip -br addr show enp0s8` shows `UP` with `192.168.56.11/24`. The prompt still says `ns1` here because a shell keeps its old hostname until a new login.

![ns2 static IP](Screenshots/16.png)

---

## Step 13: Configure ns2 as a Secondary

On ns2 both zones are `type slave`. Each one names the primary and the TSIG key, and stores its copy in `/var/named/slaves`:

```
zone "dns.test" IN {
    type slave;
    masters { 192.168.56.10 key ns1-ns2-key; };
    file "slaves/db.dns.test";
};
```

The reverse zone `56.168.192.in-addr.arpa` is set up the same way with the file `slaves/db.192.168.56`.

```bash
sudo chown root:named /etc/named.conf
sudo chmod 640 /etc/named.conf
sudo chown -R named:named /var/named/slaves
sudo restorecon -Rv /etc/named.conf /etc/named/tsig.key /var/named/slaves

sudo named-checkconf
sudo firewall-cmd --add-service=dns --permanent && sudo firewall-cmd --reload
sudo systemctl restart named
sudo ls -la /var/named/slaves
```

`firewall-cmd` printed `ALREADY_ENABLED: dns` because the clone inherited the rule from ns1. Right after this first start, `/var/named/slaves` was still empty (`total 0`) and the AXFR test printed `host unreachable`. ns1 could not be reached at that moment, so no zone had been copied yet.

![ns2 slave config](Screenshots/17.png)

---

## Step 14: Check That ns2 Works

I logged in to ns2 from Windows and checked the service and the Host-Only address.

```bash
ssh kashif@192.168.56.11
ip -br addr show enp0s8
sudo systemctl status named --no-pager
dig @192.168.56.10 www.dns.test +short
```

`enp0s8` is `UP` with `192.168.56.11/24`. `named.service` is **active (running)**, enabled, and the log says it is **listening on 192.168.56.11:53**. ns1 now answers from ns2's side: `dig @192.168.56.10 www.dns.test +short` returns `192.168.56.50`.

The log also shows `network unreachable` lines for the Internet root servers and a managed-keys warning. They concern the root hints, not the zone copy, and the lookups below still work.

![ns2 named status](Screenshots/18.png)

---

## Step 15: Final Verification on ns2

```bash
sudo systemctl restart named
sudo ls -la /var/named/slaves
dig @192.168.56.11 www.dns.test +short
dig @192.168.56.11 -x 192.168.56.50 +short
dig @192.168.56.10 dns.test AXFR
```

| Command | Meaning |
| :--- | :--- |
| `ls -la /var/named/slaves` | Check that ns2 stored both zone copies |
| `dig @192.168.56.11 www.dns.test +short` | Forward lookup, answered by **ns2** |
| `dig @192.168.56.11 -x 192.168.56.50 +short` | Reverse lookup (PTR), answered by **ns2** |
| `dig @192.168.56.10 dns.test AXFR` | Ask ns1 for a full zone transfer **without** the TSIG key |

![Final verification](Screenshots/19.png)

| Check | Expected | Result |
| :--- | :--- | :--- |
| Slave zone files in `/var/named/slaves` | `db.dns.test` and `db.192.168.56` | Both present, owned by `named:named` (288 and 390 bytes) |
| Forward lookup on ns2 | `192.168.56.50` | `192.168.56.50` |
| Reverse lookup on ns2 | `www.dns.test.` | `www.dns.test.` |
| Zone transfer without the key | Refused | `; Transfer failed.` |

The secondary answers both lookups from its own copy of the zones. A plain `AXFR` without the key is refused, so only a server that holds `ns1-ns2-key` can copy the zones.

---

## Checklist

| Task | Done |
| :--- | :---: |
| ns1 network, hostname and static IP set | Yes |
| BIND 9 installed and TSIG key `ns1-ns2-key` generated | Yes |
| Forward and reverse zones created and validated | Yes |
| ns1 answers `www.dns.test` | Yes |
| ns1 cloned to ns2 with new MAC addresses | Yes |
| ns2 renamed and set to `192.168.56.11/24` | Yes |
| ns2 configured as slave with the TSIG key | Yes |
| Both zone files copied to `/var/named/slaves` | Yes |
| Forward and reverse lookups answered by ns2 | Yes |
| Transfer without the key refused | Yes |

---

## Summary

I built a primary and a secondary authoritative DNS server with BIND 9 on CentOS Stream 9. ns1 serves `dns.test` and `56.168.192.in-addr.arpa` and only allows zone transfers signed with the TSIG key `ns1-ns2-key`. ns2 is a clone of ns1 with its own name and IP and holds both zones as a slave. Lookups work on ns2 for the forward and reverse names, and a keyless `AXFR` request fails.