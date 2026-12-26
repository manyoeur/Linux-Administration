
# ការតំឡើង Primary & Secondary DNS Server (BIND9) នៅលើ Ubuntu OS

> **Hands-On Lab:** Installing and Configuring BIND9 Primary (Master) & Secondary (Slave) DNS Server on Ubuntu Server 22.04 / 24.04 LTS

| ព័ត៌មានលំហាត់ (Lab Info) | ព័ត៌មានលម្អិត (Details) | ព័ត៌មាននិស្សិត (Student Info) | បំពេញព័ត៌មាន (Fill In) |
| :--- | :--- | :--- | :--- |
| **មុខវិជ្ជា (Course)** | Linux System Administration | **ឈ្មោះនិស្សិត / ក្រុម** | `________________________` |
| **ប្រព័ន្ធប្រតិបត្តិការ (OS)** | Ubuntu Server 22.04 / 24.04 LTS | **អត្តលេខ (Student ID)** | `________________________` |
| **សេវាកម្ម / រយៈពេល** | BIND9 (Master + Slave) • ១២០ នាទី | **កាលបរិច្ឆេទ (Date)** | `________________________` |

---

## ១. គោលបំណងនៃលំហាត់ (Lab Objectives)

BIND9 (Berkeley Internet Name Domain) គឺជាកម្មវិធី DNS Server ដ៏ពេញនិយមលើប្រព័ន្ធ Linux។ ក្នុងបរិស្ថានពិត ការដាក់ Secondary (Slave) DNS Server បន្ថែមជួយធានា High Availability និង Failover នៅពេល Primary Server មានបញ្ហា។ បន្ទាប់ពីបញ្ចប់លំហាត់នេះ និស្សិតនឹងអាច៖

- កំណត់ Static IP និងតំឡើង `BIND9` នៅលើ Primary DNS Server (`ns1.lab.local`) និង Secondary DNS Server (`ns2.lab.local`)។
- បង្កើត **Forward Lookup Zone** (`SOA, NS, A, CNAME, MX`) និង **Reverse Lookup Zone** (`PTR`) នៅលើ Primary Server។
- កំណត់ **Zone Transfer (AXFR / NOTIFY)** ដោយប្រើ `allow-transfer` និង `also-notify` ពី Primary ទៅ Secondary Server។
- ផ្ទៀងផ្ទាត់ Syntax ដោយ `named-checkconf` / `named-checkzone`, បើក TCP/UDP Port 53 លើ UFW និងពិនិត្យ Zone Cache ក្នុង `/var/cache/bind/`។
- សាកល្បង DNS Resolution និង **Failover Test** នៅលើ Client ដោយប្រើ `dig` និង `nslookup` ពេលបញ្ឈប់ Primary Server។

## ២. តម្រូវការប្រព័ន្ធ និងបរិស្ថានអនុវត្ត (Prerequisites & Lab Environment)

- **កម្មវិធី Virtualization៖** VMware Workstation Pro / Player ឬ Oracle VirtualBox។
- **ម៉ាស៊ីន DNS Server (២ គ្រឿង)៖** Ubuntu Server 22.04 / 24.04 LTS សម្រាប់ `ns1.lab.local` (Primary) និង `ns2.lab.local` (Secondary)។
- **ម៉ាស៊ីន Client (១ គ្រឿង)៖** Ubuntu Desktop / Server ឬ Windows 10/11 ស្ថិតក្នុង LAN Segment ដូចគ្នា (`DNS-LAB-NET`)។
- **ការភ្ជាប់ Internet បណ្តោះអាសន្ន៖** ត្រូវការដើម្បីតំឡើងកញ្ចប់ `bind9` និងសាកល្បង External DNS Forwarding ទៅកាន់ `8.8.8.8`។

> [!IMPORTANT]
> ១) ក្នុង Zone Files រាល់ឈ្មោះ FQDN (ឧទាហរណ៍ `ns1.lab.local.` និង `ns2.lab.local.`) ត្រូវតែមាន **សញ្ញាចុច (Trailing Dot `.`) នៅខាងចុង**។
> ២) រាល់ពេលកែសម្រួល Record លើ Primary Server ត្រូវ **ដំឡើងលេខ Serial Number ជានិច្ច** ដើម្បីឱ្យ Secondary Server ដឹង និងធ្វើ Zone Transfer ស្វ័យប្រវត្តិ។

## ៣. ដ្យាក្រាមបណ្តាញ និងតារាងអាសយដ្ឋាន IP / DNS Records

រចនាសម្ព័ន្ធ Primary & Secondary BIND9 DNS Server ប្រើប្រាស់ Subnet `192.168.100.0/24`។ Primary Server (`ns1`, `.20`) ផ្ទុកឯកសារ Zone ដើម ហើយធ្វើ Zone Transfer (AXFR តាម TCP Port 53) ទៅកាន់ Secondary Server (`ns2`, `.21`) ដោយស្វ័យប្រវត្តិ។

```mermaid
flowchart TB
    subgraph LAN["Internal LAN Zone: lab.local (192.168.100.0/24)"]
        NS1["Primary DNS Server (Master)<br/>ns1.lab.local: 192.168.100.20/24<br/>Zones: /etc/bind/zones/"]
        NS2["Secondary DNS Server (Slave)<br/>ns2.lab.local: 192.168.100.21/24<br/>Cache: /var/cache/bind/"]
        SW["Virtual LAN Switch<br/>LAN Segment: DNS-LAB-NET"]
        CLI["Client PC (Ubuntu / Windows)<br/>client01.lab.local: 192.168.100.50/24<br/>DNS: .20 (Primary), .21 (Secondary)"]
        SRV["Internal Target Hosts<br/>gw (.1) | www (.30) | portal -> www<br/>mail (.40) | MX 10"]

        NS1 <-. "Zone Transfer (AXFR / NOTIFY • TCP 53)" .-> NS2
        NS1 -- "ns1 (.20)" --- SW
        NS2 -- "ns2 (.21)" --- SW
        SW -- "DNS Query (Port 53)" --- CLI
        SW -- "A / CNAME / MX / PTR" --- SRV
    end
```

### តារាងទី ១៖ តារាងអាសយដ្ឋាន IP របស់ឧបករណ៍ក្នុង Lab (IP Addressing Table)

| Hostname (FQDN) | Interface | IP Address / Mask | DNS Server | តួនាទី (Role) |
| :--- | :--- | :--- | :--- | :--- |
| **ns1.lab.local** | `ens33` | `192.168.100.20/24` | `192.168.100.20, .21` | Primary BIND9 DNS (Master) |
| **ns2.lab.local** | `ens33` | `192.168.100.21/24` | `192.168.100.21, .20` | Secondary BIND9 DNS (Slave) |
| **gw.lab.local** | `eth0 / G0/0` | `192.168.100.1/24` | `8.8.8.8, 1.1.1.1` | Default Gateway / Upstream |
| **www.lab.local** | `ens33` | `192.168.100.30/24` | `192.168.100.20, .21` | Web Server (A + CNAME) |
| **mail.lab.local** | `ens33` | `192.168.100.40/24` | `192.168.100.20, .21` | Mail Server (A + MX) |
| **client01.lab.local** | `ens33` | `192.168.100.50/24` | `192.168.100.20, .21` | Ubuntu / Windows Client |

### តារាងទី ២៖ ផែនការកំណត់ DNS Records ក្នុង Zone `lab.local` (DNS Records Plan)

| Record Name | Type | Value / Target | Zone File | ការពិពណ៌នា (Description) |
| :--- | :---: | :--- | :--- | :--- |
| **lab.local.** | `NS` | `ns1 & ns2.lab.local.` | `db.lab.local` | Primary & Secondary Name Servers |
| **ns1 / ns2** | `A` | `192.168.100.20 / .21` | `db.lab.local` | IP របស់ Primary & Secondary DNS |
| **www** | `A` | `192.168.100.30` | `db.lab.local` | IP របស់ម៉ាស៊ីន Web Server |
| **portal** | `CNAME` | `www.lab.local.` | `db.lab.local` | ឈ្មោះ Alias ចង្អុលទៅ `www` |
| **lab.local.** | `MX 10` | `mail.lab.local.` | `db.lab.local` | កំណត់ម៉ាស៊ីនទទួល Email |
| **1, 20, 21, 30, 40** | `PTR` | `gw / ns1 / ns2 / www...` | `db.192.168.100` | បកប្រែ IP ត្រឡប់ជា Domain |

## ៤. ជំហានអនុវត្តលម្អិត (Step-by-Step Configuration Guide)

### ជំហានទី ១៖ កំណត់ Hostname និង Static IP លើ Primary DNS Server (`ns1.lab.local`)

```bash
sudo hostnamectl set-hostname ns1.lab.local
sudo nano /etc/netplan/00-installer-config.yaml
```

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    ens33:
      dhcp4: no
      addresses: [192.168.100.20/24]
      routes:
        - to: default
          via: 192.168.100.1
      nameservers:
        search: [lab.local]
        addresses: [192.168.100.20, 192.168.100.21, 8.8.8.8]
```

```bash
sudo chmod 600 /etc/netplan/00-installer-config.yaml
sudo netplan apply && ip addr show ens33
```

### ជំហានទី ២៖ តំឡើង BIND9 នៅលើ Primary Server (`ns1.lab.local`)

```bash
sudo apt update
sudo apt install bind9 bind9utils bind9-doc dnsutils -y
named -v
```

### ជំហានទី ៣៖ កំណត់ Global Options លើ Primary Server (`/etc/bind/named.conf.options`)

កំណត់ ACL `trusted` សម្រាប់បណ្តាញ LAN `192.168.100.0/24`, បិទ `allow-transfer` ជា Default (ដើម្បីសុវត្ថិភាព) និងបញ្ជូនសំណើខាងក្រៅទៅ Forwarders៖

```bash
sudo cp /etc/bind/named.conf.options /etc/bind/named.conf.options.bak
sudo nano /etc/bind/named.conf.options
```

```conf
acl "trusted" {
    192.168.100.0/24;
    localhost;
    localnets;
};

options {
    directory "/var/cache/bind";
    recursion yes;
    allow-query { trusted; };
    allow-recursion { trusted; };
    allow-transfer { none; };
    listen-on port 53 { 127.0.0.1; 192.168.100.20; };
    listen-on-v6 { none; };
    forwarders { 8.8.8.8; 1.1.1.1; };
    dnssec-validation auto;
};
```

### ជំហានទី ៤៖ ប្រកាស Master Zones និងអនុញ្ញាត Zone Transfer (`/etc/bind/named.conf.local`)

ប្រកាស Forward និង Reverse Zones ជា `type master` ហើយបន្ថែម `allow-transfer` និង `also-notify` ទៅកាន់ IP របស់ Secondary Server (`192.168.100.21`)៖

```bash
sudo nano /etc/bind/named.conf.local
```

```conf
zone "lab.local" {
    type master;
    file "/etc/bind/zones/db.lab.local";
    allow-transfer { 192.168.100.21; };
    also-notify { 192.168.100.21; };
};

zone "100.168.192.in-addr.arpa" {
    type master;
    file "/etc/bind/zones/db.192.168.100";
    allow-transfer { 192.168.100.21; };
    also-notify { 192.168.100.21; };
};
```

### ជំហានទី ៥៖ បង្កើត Forward Zone File និង Reverse Zone File លើ Primary Server

បង្កើត Forward Zone (`db.lab.local`) និង Reverse Zone (`db.192.168.100`) ដោយបញ្ចូល NS និង A/PTR Records សម្រាប់ទាំង `ns1` និង `ns2`៖

```bash
sudo mkdir -p /etc/bind/zones
sudo nano /etc/bind/zones/db.lab.local
```

```dns
$TTL    604800
@       IN      SOA     ns1.lab.local. admin.lab.local. (
                              2026122601 ; Serial (YYYYMMDDnn)
                                  604800 ; Refresh
                                   86400 ; Retry
                                 2419200 ; Expire
                                  604800 ) ; Negative Cache TTL
; Name Server & Mail Exchanger Records
@       IN      NS      ns1.lab.local.
@       IN      NS      ns2.lab.local.
@       IN      MX 10   mail.lab.local.
; A Records (Hostname -> IPv4)
ns1     IN      A       192.168.100.20
ns2     IN      A       192.168.100.21
gw      IN      A       192.168.100.1
www     IN      A       192.168.100.30
mail    IN      A       192.168.100.40
client01 IN     A       192.168.100.50
; CNAME Record (Alias)
portal  IN      CNAME   www.lab.local.
```

```bash
sudo nano /etc/bind/zones/db.192.168.100
```

```dns
$TTL    604800
@       IN      SOA     ns1.lab.local. admin.lab.local. (
                              2026122601 ; Serial
                                  604800 ; Refresh
                                   86400 ; Retry
                                 2419200 ; Expire
                                  604800 ) ; Negative Cache TTL
; Name Server Records
@       IN      NS      ns1.lab.local.
@       IN      NS      ns2.lab.local.
; PTR Records (Last Octet -> FQDN)
1       IN      PTR     gw.lab.local.
20      IN      PTR     ns1.lab.local.
21      IN      PTR     ns2.lab.local.
30      IN      PTR     www.lab.local.
40      IN      PTR     mail.lab.local.
50      IN      PTR     client01.lab.local.
```

### ជំហានទី ៦៖ ផ្ទៀងផ្ទាត់ Syntax, ចាប់ផ្តើម Service និងបើក Firewall លើ Primary Server

```bash
sudo named-checkconf
sudo named-checkzone lab.local /etc/bind/zones/db.lab.local
sudo named-checkzone 100.168.192.in-addr.arpa /etc/bind/zones/db.192.168.100
sudo systemctl restart named && sudo systemctl enable named
sudo ufw allow Bind9 && sudo ss -tulnp | grep :53
```

### ជំហានទី ៧៖ តំឡើង និងកំណត់រចនាសម្ព័ន្ធ Secondary (Slave) DNS Server (`ns2.lab.local`)

នៅលើម៉ាស៊ីន Ubuntu Server ទី ២ (`ns2.lab.local`) សូមកំណត់ Static IP `192.168.100.21/24` ហើយតំឡើង BIND9។ Secondary Server មិនចាំបាច់បង្កើត Zone Files ដោយដៃទេ ព្រោះវានឹងទាញយកពី Primary Server (`192.168.100.20`) ស្វ័យប្រវត្តិមករក្សាទុកក្នុង `/var/cache/bind/`៖

```bash
# 1. Set hostname & Static IP (192.168.100.21/24) in Netplan, then install BIND9
sudo hostnamectl set-hostname ns2.lab.local
sudo apt update && sudo apt install bind9 bind9utils dnsutils -y

# 2. Configure /etc/bind/named.conf.options on ns2.lab.local
sudo nano /etc/bind/named.conf.options
```

```conf
acl "trusted" { 192.168.100.0/24; localhost; localnets; };

options {
    directory "/var/cache/bind";
    recursion yes;
    allow-query { trusted; };
    allow-recursion { trusted; };
    allow-transfer { none; };
    listen-on port 53 { 127.0.0.1; 192.168.100.21; };
    listen-on-v6 { none; };
    forwarders { 8.8.8.8; 1.1.1.1; };
    dnssec-validation auto;
};
```

បន្ទាប់មក ប្រកាស Slave Zones ក្នុង `/etc/bind/named.conf.local` លើ `ns2` ដោយចង្អុល `masters` ទៅ `192.168.100.20` រួច Restart Service និងពិនិត្យការទាញយក Zone Files៖

```bash
sudo nano /etc/bind/named.conf.local
```

```conf
zone "lab.local" {
    type slave;
    file "/var/cache/bind/db.lab.local";
    masters { 192.168.100.20; };
};

zone "100.168.192.in-addr.arpa" {
    type slave;
    file "/var/cache/bind/db.192.168.100";
    masters { 192.168.100.20; };
};
```

```bash
# Validate, restart named, allow firewall, and verify transferred zone files
sudo named-checkconf
sudo systemctl restart named && sudo systemctl enable named
sudo ufw allow Bind9
ls -l /var/cache/bind/
sudo journalctl -u named -n 20 --no-pager
```

### ជំហានទី ៨៖ សាកល្បង DNS Resolution និង Failover Test នៅលើ Client

កំណត់ DNS Server ទាំងពីរ (`192.168.100.20` និង `192.168.100.21`) លើម៉ាស៊ីន Client រួចសាកល្បង Query ទៅទាំង Primary និង Secondary ព្រមទាំងសាកល្បង Failover៖

```bash
# 1. Query Primary (ns1) and Secondary (ns2) for Forward, CNAME, MX & PTR
dig @192.168.100.20 www.lab.local +short
dig @192.168.100.21 www.lab.local +short
dig @192.168.100.21 portal.lab.local +short
dig @192.168.100.21 lab.local MX +short
dig @192.168.100.21 -x 192.168.100.30 +short
dig @192.168.100.21 google.com +short

# 2. Failover Test: Stop named on ns1, verify ns2 still resolves, then start ns1
# On ns1: sudo systemctl stop named
nslookup www.lab.local 192.168.100.21
# On ns1: sudo systemctl start named
```

## ៥. ការដោះស្រាយបញ្ហាទូទៅ (Common Troubleshooting Guide)

| រោគសញ្ញា / កំហុស (Error / Symptom) | មូលហេតុ (Possible Cause) | វិធីដោះស្រាយ (Resolution) |
| :--- | :--- | :--- |
| `named.service failed to start` | ភ្លេចសញ្ញា `;` ឬ `{}` ក្នុង `named.conf.options` / `named.conf.local` | រត់ `sudo named-checkconf` និង `journalctl -xeu named` ដើម្បីមើលបន្ទាត់ខុស |
| `SERVFAIL / NXDOMAIN` | ភ្លេចសញ្ញាចុច (`.`) នៅចុង FQDN ឬខុស SOA ក្នុង Zone File | រត់ `sudo named-checkzone lab.local /etc/bind/zones/db.lab.local` |
| `AXFR failed / transfer refused` | Primary មិនបានបន្ថែម IP `192.168.100.21` ក្នុង `allow-transfer` ឬ Firewall បិទ TCP 53 | ពិនិត្យ `allow-transfer { 192.168.100.21; };` និងបើក `ufw allow Bind9` |
| Secondary មិនធ្វើបច្ចុប្បន្នភាព Record ថ្មី | ភ្លេចដំឡើងលេខ Serial Number ក្នុង SOA លើ Primary Server | បង្កើន Serial (ឧ. `2026122602`) លើ `ns1` រួចរត់ `sudo rndc reload` |

## ៦. លំហាត់អនុវត្តបន្ថែម និងសំណួរត្រួតពិនិត្យ (Lab Tasks & Review Questions)

### ក. កិច្ចការអនុវត្តដែលនិស្សិតត្រូវបំពេញ និងថតអេក្រង់បញ្ជូន (Deliverable Tasks)

- [ ] **កិច្ចការទី ១ (Primary Zone Validation)៖** ថតអេក្រង់ `named-checkzone` (បង្ហាញ `OK`) និង `systemctl status named` លើទាំង `ns1` និង `ns2`។
- [ ] **កិច្ចការទី ២ (Automatic Zone Transfer)៖** បង្ហាញលទ្ធផល `ls -l /var/cache/bind/` និង `journalctl -u named` លើ `ns2` ដែលបញ្ជាក់ថា Zone Transfer ជោគជ័យ។
- [ ] **កិច្ចការទី ៣ (Dynamic Sync Test)៖** បន្ថែម A Record `ftp.lab.local -> 192.168.100.60` និង PTR លើ `ns1`, ដំឡើង Serial ជា `2026122602`, Reload `ns1` រួចតេស្ត `dig @192.168.100.21 ftp.lab.local` លើ `ns2`។
- [ ] **កិច្ចការទី ៤ (Failover Verification)៖** បញ្ឈប់ `named` លើ `ns1` ជាបណ្តោះអាសន្ន ហើយថតអេក្រង់ `nslookup www.lab.local 192.168.100.21` ដែលនៅតែដោះស្រាយឈ្មោះបានធម្មតា។

### ខ. សំណួរត្រួតពិនិត្យការយល់ដឹង (Review Questions)

1. ហេតុអ្វីបានជាអង្គភាព ឬក្រុមហ៊ុនចាំបាច់ត្រូវមានទាំង Primary (Master) និង Secondary (Slave) DNS Server?
2. តើ Zone Transfer (AXFR) ប្រើប្រាស់ Protocol និង Port លេខប៉ុន្មាន? តើ `allow-transfer` និង `also-notify` មានតួនាទីអ្វី?
3. ហេតុអ្វីបានជាត្រូវដំឡើងលេខ Serial Number ក្នុង SOA Record រាល់ពេលកែសម្រួល Zone File លើ Primary Server?
4. ចូរពន្យល់ពីភាពខុសគ្នារវាង `A` Record, `CNAME` Record, `MX` Record និង `PTR` Record។
5. ហេតុអ្វីបានជា Secondary Server រក្សាទុក Zone Files ក្នុង `/var/cache/bind/` ជំនួសឱ្យ `/etc/bind/zones/`?

### តារាងទី ៣៖ លក្ខណៈវិនិច្ឆ័យវាយតម្លៃពិន្ទុលំហាត់ (Lab Evaluation Rubric)

| ល.រ | ផ្នែកវាយតម្លៃ (Criteria) | ពិន្ទុពេញ | ពិន្ទុទទួលបាន |
| :---: | :--- | :---: | :---: |
| ១ | ការកំណត់ Static IP, តំឡើង BIND9 និង Options/ACL លើ `ns1` & `ns2` | 20% | |
| ២ | ការបង្កើត Forward Zone (`SOA, NS, A, CNAME, MX`) & Reverse Zone (`PTR`) | 30% | |
| ៣ | ការកំណត់ Secondary (Slave) DNS, Zone Transfer (AXFR) & Failover Test | 30% | |
| ៤ | ការធ្វើ Sync Record ថ្មី (`ftp.lab.local`) និងការឆ្លើយសំណួរត្រួតពិនិត្យ | 20% | |
| **សរុប** | **ពិន្ទុសរុប (Total Score)** | **100%** | |
