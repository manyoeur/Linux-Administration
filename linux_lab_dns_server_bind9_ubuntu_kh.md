[linux_lab_dns_server_bind9_ubuntu_kh.md](https://github.com/user-attachments/files/36869411/linux_lab_dns_server_bind9_ubuntu_kh.md)
# ការតំឡើង និងកំណត់រចនាសម្ព័ន្ធ DNS Server (BIND9) នៅលើ Ubuntu OS

> **Hands-On Lab:** Installing and Configuring Authoritative & Caching BIND9 DNS Server on Ubuntu Server 22.04 / 24.04 LTS

| ព័ត៌មានលំហាត់ (Lab Info) | ព័ត៌មានលម្អិត (Details) | ព័ត៌មាននិស្សិត (Student Info) | បំពេញព័ត៌មាន (Fill In) |
| :--- | :--- | :--- | :--- |
| **មុខវិជ្ជា (Course)** | Linux System Administration | **ឈ្មោះនិស្សិត / ក្រុម** | `________________________` |
| **ប្រព័ន្ធប្រតិបត្តិការ (OS)** | Ubuntu Server 22.04 / 24.04 LTS | **អត្តលេខ (Student ID)** | `________________________` |
| **សេវាកម្ម / រយៈពេល** | BIND9 (`named`) • ៩០ នាទី | **កាលបរិច្ឆេទ (Date)** | `________________________` |

---

## ១. គោលបំណងនៃលំហាត់ (Lab Objectives)

BIND9 (Berkeley Internet Name Domain) គឺជាកម្មវិធី DNS Server ដ៏ពេញនិយម និងជាស្តង់ដារលើប្រព័ន្ធ Linux។ បន្ទាប់ពីបញ្ចប់លំហាត់អនុវត្តនេះ និស្សិតនឹងអាច៖

- កំណត់ Hostname (`ns1.lab.local`) និង Static IP Address (`192.168.100.20/24`) នៅលើ Ubuntu Server ដោយប្រើ `Netplan`។
- តំឡើងកញ្ចប់កម្មវិធី `bind9`, `bind9utils` និង `dnsutils` ព្រមទាំងកំណត់ Access Control List (ACL) និង Forwarders ក្នុង `named.conf.options`។
- បង្កើត **Forward Lookup Zone** (`lab.local`) ជាមួយ Records `SOA`, `NS`, `A`, `CNAME`, `MX` និង **Reverse Lookup Zone** (`PTR`)។
- ផ្ទៀងផ្ទាត់ Syntax ដោយ `named-checkconf` និង `named-checkzone`, គ្រប់គ្រង `named.service` និងបើក TCP/UDP Port 53 លើ UFW Firewall។
- សាកល្បង Forward Lookup, Reverse Lookup និង External Forwarding ដោយប្រើ `dig`, `nslookup` និង `host`។

## ២. តម្រូវការប្រព័ន្ធ និងបរិស្ថានអនុវត្ត (Prerequisites & Lab Environment)

- **កម្មវិធី Virtualization៖** VMware Workstation Pro / Player ឬ Oracle VirtualBox។
- **ម៉ាស៊ីន DNS Server (១ គ្រឿង)៖** Ubuntu Server 22.04 LTS ឬ 24.04 LTS (RAM យ៉ាងតិច 1 GB, មានសិទ្ធិ `sudo`)។
- **ម៉ាស៊ីន Client (១ គ្រឿង)៖** Ubuntu Desktop / Server ឬ Windows 10/11 ស្ថិតក្នុង LAN Segment ដូចគ្នា (`DNS-LAB-NET`)។
- **ការភ្ជាប់ Internet បណ្តោះអាសន្ន៖** ត្រូវការដើម្បីតំឡើងកញ្ចប់ `bind9` និងសាកល្បង DNS Forwarding ទៅកាន់ `8.8.8.8`។

> [!IMPORTANT]
> នៅក្នុង Zone Files របស់ BIND9 (`db.lab.local` និង `db.192.168.100`) រាល់ឈ្មោះ Fully Qualified Domain Name (FQDN) ដូចជា `ns1.lab.local.` ត្រូវតែមាន **សញ្ញាចុច (Trailing Dot `.`) នៅខាងចុង**។ ប្រសិនបើភ្លេចចុចខាងចុង BIND9 នឹងបន្ថែមឈ្មោះ Domain ស្វ័យប្រវត្តិ (ឧទាហរណ៍ `ns1.lab.local.lab.local`) ដែលនាំឱ្យខុស Record។

## ៣. ដ្យាក្រាមបណ្តាញ និងតារាងអាសយដ្ឋាន IP / DNS Records

រចនាសម្ព័ន្ធបណ្តាញ (Network Topology) នៃលំហាត់ BIND9 DNS Server ប្រើប្រាស់ Subnet `192.168.100.0/24` សម្រាប់ Domain `lab.local`។ ម៉ាស៊ីន Client (`192.168.100.50`) បញ្ជូនសំណើ DNS Query ទៅកាន់ `ns1.lab.local` (`192.168.100.20`) តាម UDP/TCP Port 53។

```mermaid
flowchart TB
    subgraph LAN["Internal LAN Zone: lab.local (192.168.100.0/24)"]
        DNS["Ubuntu BIND9 DNS Server<br/>ns1.lab.local (named.service)<br/>ens33: 192.168.100.20/24 | TCP/UDP 53"]
        GW["Gateway / Upstream DNS<br/>gw.lab.local: 192.168.100.1/24<br/>Forwarders: 8.8.8.8, 1.1.1.1"]
        SW["Virtual LAN Switch<br/>LAN Segment: DNS-LAB-NET"]
        CLI["Client PC (Ubuntu / Windows)<br/>client01.lab.local: 192.168.100.50/24<br/>DNS: 192.168.100.20 (dig / nslookup)"]
        SRV["Internal Target Records<br/>www.lab.local (.30) | portal -> www<br/>mail.lab.local (.40) | MX 10"]

        DNS -- "ns1 (.20)" --- SW
        GW -- "Gateway (.1)" --- SW
        SW -- "DNS Query (Port 53)" --- CLI
        SW -- "A / CNAME / MX / PTR" --- SRV
    end
```

### តារាងទី ១៖ តារាងអាសយដ្ឋាន IP របស់ឧបករណ៍ក្នុង Lab (IP Addressing Table)

| Hostname (FQDN) | Interface | IP Address / Mask | DNS Server | តួនាទី (Role) |
| :--- | :--- | :--- | :--- | :--- |
| **ns1.lab.local** | `ens33` | `192.168.100.20/24` | `127.0.0.1 / .20` | Primary BIND9 DNS Server |
| **gw.lab.local** | `eth0 / G0/0` | `192.168.100.1/24` | `8.8.8.8, 1.1.1.1` | Default Gateway / Upstream |
| **www.lab.local** | `ens33` | `192.168.100.30/24` | `192.168.100.20` | Web Server (A + CNAME) |
| **mail.lab.local** | `ens33` | `192.168.100.40/24` | `192.168.100.20` | Mail Server (A + MX) |
| **client01.lab.local** | `ens33` | `192.168.100.50/24` | `192.168.100.20` | Ubuntu / Windows Client |

### តារាងទី ២៖ ផែនការកំណត់ DNS Records ក្នុង Zone `lab.local` (DNS Records Plan)

| Record Name | Type | Value / Target | Zone File | ការពិពណ៌នា (Description) |
| :--- | :---: | :--- | :--- | :--- |
| **lab.local.** | `NS` | `ns1.lab.local.` | `db.lab.local` | កំណត់ Name Server ផ្លូវការ |
| **ns1** | `A` | `192.168.100.20` | `db.lab.local` | IP របស់ម៉ាស៊ីន DNS Server |
| **www** | `A` | `192.168.100.30` | `db.lab.local` | IP របស់ម៉ាស៊ីន Web Server |
| **portal** | `CNAME` | `www.lab.local.` | `db.lab.local` | ឈ្មោះ Alias ចង្អុលទៅ `www` |
| **lab.local.** | `MX 10` | `mail.lab.local.` | `db.lab.local` | កំណត់ម៉ាស៊ីនទទួល Email |
| **20, 30, 40** | `PTR` | `ns1 / www / mail` | `db.192.168.100` | បកប្រែ IP ត្រឡប់ជា Domain |

## ៤. ជំហានអនុវត្តលម្អិត (Step-by-Step Configuration Guide)

### ជំហានទី ១៖ កំណត់ Hostname និង Static IP ដោយប្រើ Netplan

កំណត់ឈ្មោះម៉ាស៊ីន DNS Server ជា `ns1.lab.local` ហើយកំណត់ Static IP Address `192.168.100.20/24` ដោយប្រើ Netplan៖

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
      addresses:
        - 192.168.100.20/24
      routes:
        - to: default
          via: 192.168.100.1
      nameservers:
        search: [lab.local]
        addresses: [192.168.100.20, 8.8.8.8]
```

អនុវត្ត Netplan និងផ្ទៀងផ្ទាត់ Static IP៖

```bash
sudo chmod 600 /etc/netplan/00-installer-config.yaml
sudo netplan apply
ip addr show ens33
```

### ជំហានទី ២៖ ធ្វើបច្ចុប្បន្នភាពប្រព័ន្ធ និងតំឡើង BIND9 DNS Server

តំឡើងកញ្ចប់កម្មវិធី `bind9`, `bind9utils`, `bind9-doc` និង `dnsutils` (សម្រាប់ពាក្យបញ្ជា `dig` និង `nslookup`) រួចពិនិត្យកំណែ BIND9៖

```bash
sudo apt update
sudo apt install bind9 bind9utils bind9-doc dnsutils -y
named -v
```

### ជំហានទី ៣៖ កំណត់រចនាសម្ព័ន្ធ Global Options (`/etc/bind/named.conf.options`)

បម្រុងទុកឯកសារដើម រួចកែសម្រួល `/etc/bind/named.conf.options` ដើម្បីអនុញ្ញាតឱ្យបណ្តាញ LAN (`192.168.100.0/24`) សាកសួរ Recursive Query និងបញ្ជូនសំណើ Domain ខាងក្រៅទៅកាន់ Forwarders (`8.8.8.8`, `1.1.1.1`)៖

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
    listen-on port 53 { 127.0.0.1; 192.168.100.20; };
    listen-on-v6 { none; };
    forwarders {
        8.8.8.8;
        1.1.1.1;
    };
    dnssec-validation auto;
};
```

### ជំហានទី ៤៖ ប្រកាស Forward និង Reverse Zones (`/etc/bind/named.conf.local`)

ប្រកាស Forward Zone (`lab.local`) និង Reverse Zone (`100.168.192.in-addr.arpa`) នៅក្នុង `/etc/bind/named.conf.local` ដោយចង្អុលទៅកាន់ថតឯកសារ `/etc/bind/zones/`៖

```bash
sudo nano /etc/bind/named.conf.local
```

```conf
zone "lab.local" {
    type master;
    file "/etc/bind/zones/db.lab.local";
};

zone "100.168.192.in-addr.arpa" {
    type master;
    file "/etc/bind/zones/db.192.168.100";
};
```

### ជំហានទី ៥៖ បង្កើត Forward Zone File និង Reverse Zone File

បង្កើតថតឯកសារ `/etc/bind/zones` រួចបង្កើត **Forward Zone File** (`db.lab.local`) សម្រាប់បកប្រែឈ្មោះ Domain ទៅជា IP Address៖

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
@       IN      MX 10   mail.lab.local.
; A Records (Hostname -> IPv4)
ns1     IN      A       192.168.100.20
gw      IN      A       192.168.100.1
www     IN      A       192.168.100.30
mail    IN      A       192.168.100.40
client01 IN     A       192.168.100.50
; CNAME Record (Alias)
portal  IN      CNAME   www.lab.local.
```

បន្ទាប់មក បង្កើត **Reverse Zone File** (`db.192.168.100`) សម្រាប់បកប្រែ IP Address ត្រឡប់ទៅជាឈ្មោះ Domain (PTR Records)៖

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
; Name Server Record
@       IN      NS      ns1.lab.local.
; PTR Records (Last Octet -> FQDN)
1       IN      PTR     gw.lab.local.
20      IN      PTR     ns1.lab.local.
30      IN      PTR     www.lab.local.
40      IN      PTR     mail.lab.local.
50      IN      PTR     client01.lab.local.
```

### ជំហានទី ៦៖ ផ្ទៀងផ្ទាត់ Syntax, ចាប់ផ្តើម Service និងបើក Firewall (UFW)

ប្រើពាក្យបញ្ជា `named-checkconf` និង `named-checkzone` ដើម្បីផ្ទៀងផ្ទាត់ថាគ្មានកំហុស Syntax មុនពេល Restart Service៖

```bash
# 1. Check main config and both zone files
sudo named-checkconf
sudo named-checkzone lab.local /etc/bind/zones/db.lab.local
sudo named-checkzone 100.168.192.in-addr.arpa /etc/bind/zones/db.192.168.100

# 2. Restart, enable at boot, and verify BIND9 status
sudo systemctl restart named
sudo systemctl enable named
sudo systemctl status named

# 3. Allow DNS (TCP/UDP Port 53) in UFW and verify listening port
sudo ufw allow Bind9
sudo ss -tulnp | grep :53
```

### ជំហានទី ៧៖ សាកល្បង DNS Resolution នៅលើ Server និង Client

កំណត់ DNS Server នៅលើម៉ាស៊ីន Client (`192.168.100.50`) ឱ្យចង្អុលមក `192.168.100.20` រួចសាកល្បង Forward Lookup, CNAME, MX, Reverse Lookup និង External Forwarding៖

```bash
# 1. Forward Lookup (A Record & CNAME Alias)
dig @192.168.100.20 www.lab.local +short
dig @192.168.100.20 portal.lab.local

# 2. Mail Exchanger (MX) & Reverse Lookup (PTR)
dig @192.168.100.20 lab.local MX +short
dig @192.168.100.20 -x 192.168.100.30 +short

# 3. External DNS Forwarding Test & nslookup (Ubuntu / Windows)
dig @192.168.100.20 google.com +short
nslookup www.lab.local 192.168.100.20
```

## ៥. ការដោះស្រាយបញ្ហាទូទៅ (Common Troubleshooting Guide)

| រោគសញ្ញា / កំហុស (Error / Symptom) | មូលហេតុ (Possible Cause) | វិធីដោះស្រាយ (Resolution) |
| :--- | :--- | :--- |
| `named.service failed to start` | ភ្លេចសញ្ញា `;` ឬ `{}` ក្នុង `named.conf.options` / `named.conf.local` | រត់ `sudo named-checkconf` និង `journalctl -xeu named` ដើម្បីមើលបន្ទាត់ខុស |
| `SERVFAIL / NXDOMAIN` | ភ្លេចសញ្ញាចុច (`.`) នៅចុង FQDN ឬខុស Serial / SOA ក្នុង Zone File | រត់ `sudo named-checkzone lab.local /etc/bind/zones/db.lab.local` |
| `status: REFUSED` | IP របស់ Client មិនស្ថិតក្នុង ACL `trusted` របស់ `allow-query` | បន្ថែម Subnet របស់ Client ក្នុង `acl "trusted"` រួច Restart `named` |
| Connection timed out ពីម៉ាស៊ីន Client | UFW Firewall បិទ Port 53 ឬ `listen-on` មិនមាន IP `192.168.100.20` | រត់ `sudo ufw allow Bind9` និងពិនិត្យ `sudo ss -tulnp \| grep :53` |

## ៦. លំហាត់អនុវត្តបន្ថែម និងសំណួរត្រួតពិនិត្យ (Lab Tasks & Review Questions)

### ក. កិច្ចការអនុវត្តដែលនិស្សិតត្រូវបំពេញ និងថតអេក្រង់បញ្ជូន (Deliverable Tasks)

- [ ] **កិច្ចការទី ១ (Zone Validation & Service Status)៖** ថតអេក្រង់លទ្ធផល `named-checkzone` (បង្ហាញ `OK`) និង `systemctl status named` ដែលបង្ហាញ `active (running)`។
- [ ] **កិច្ចការទី ២ (Forward & Alias Resolution)៖** បង្ហាញលទ្ធផល `dig www.lab.local` និង `dig portal.lab.local` ពីម៉ាស៊ីន Client ដែលបកប្រែបាន `192.168.100.30`។
- [ ] **កិច្ចការទី ៣ (Add Custom Host & PTR)៖** បន្ថែម A Record ថ្មីឈ្មោះ `ftp.lab.local -> 192.168.100.60` និង PTR Record ក្នុង Reverse Zone រួចដំឡើង Serial Number និងតេស្តដោយ `dig -x 192.168.100.60`។
- [ ] **កិច្ចការទី ៤ (MX & External Forwarding)៖** ថតអេក្រង់លទ្ធផល `dig lab.local MX` និង `nslookup google.com 192.168.100.20`។

### ខ. សំណួរត្រួតពិនិត្យការយល់ដឹង (Review Questions)

1. តើ Forward Lookup Zone និង Reverse Lookup Zone មានតួនាទីខុសគ្នាដូចម្តេច? តើ Reverse Zone ប្រើ Record ប្រភេទអ្វី?
2. ចូរពន្យល់ពីភាពខុសគ្នារវាង `A` Record, `CNAME` Record និង `MX` Record។
3. ហេតុអ្វីបានជាត្រូវដាក់សញ្ញាចុច (`.`) នៅខាងចុងឈ្មោះ FQDN (ឧទាហរណ៍ `ns1.lab.local.`) ក្នុង BIND9 Zone Files?
4. តើ DNS ប្រើប្រាស់ UDP Port 53 និង TCP Port 53 ក្នុងករណីខុសគ្នាដូចម្តេច?
5. តើពាក្យបញ្ជាអ្វីខ្លះត្រូវប្រើដើម្បីពិនិត្យ Syntax របស់ `named.conf` និង Zone File មុនពេល Restart BIND9?

### តារាងទី ៣៖ លក្ខណៈវិនិច្ឆ័យវាយតម្លៃពិន្ទុលំហាត់ (Lab Evaluation Rubric)

| ល.រ | ផ្នែកវាយតម្លៃ (Criteria) | ពិន្ទុពេញ | ពិន្ទុទទួលបាន |
| :---: | :--- | :---: | :---: |
| ១ | ការកំណត់ Static IP តាម Netplan, តំឡើង BIND9 និង Options/ACL | 20% | |
| ២ | ការបង្កើត Forward Zone (`SOA, NS, A, CNAME, MX`) និង Reverse Zone (`PTR`) | 35% | |
| ៣ | ការផ្ទៀងផ្ទាត់ Syntax, Firewall និងតេស្ត `dig` / `nslookup` ពី Client | 25% | |
| ៤ | ការបន្ថែម Record `ftp.lab.local` និងការឆ្លើយសំណួរត្រួតពិនិត្យ | 20% | |
| **សរុប** | **ពិន្ទុសរុប (Total Score)** | **100%** | |
