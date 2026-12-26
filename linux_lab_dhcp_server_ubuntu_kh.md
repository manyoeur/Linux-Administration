[linux_lab_dhcp_server_ubuntu_kh.md](https://github.com/user-attachments/files/36869136/linux_lab_dhcp_server_ubuntu_kh.md)
# លំហាត់អនុវត្ត៖ ការតំឡើង និងកំណត់រចនាសម្ព័ន្ធ DHCP Server នៅលើ Ubuntu OS

> **Hands-On Lab:** Installing and Configuring ISC DHCP Server (`isc-dhcp-server`) on Ubuntu Server 22.04 / 24.04 LTS

| ព័ត៌មានលំហាត់ (Lab Info) | ព័ត៌មានលម្អិត (Details) | ព័ត៌មាននិស្សិត (Student Info) | បំពេញព័ត៌មាន (Fill In) |
| :--- | :--- | :--- | :--- |
| **មុខវិជ្ជា (Course)** | Linux System Administration | **ឈ្មោះនិស្សិត / ក្រុម** | `________________________` |
| **ប្រព័ន្ធប្រតិបត្តិការ (OS)** | Ubuntu Server 22.04 / 24.04 LTS | **អត្តលេខ (Student ID)** | `________________________` |
| **រយៈពេលអនុវត្ត** | ៩០ នាទី (90 Minutes) | **កាលបរិច្ឆេទ (Date)** | `________________________` |

---

## ១. គោលបំណងនៃលំហាត់ (Lab Objectives)

បន្ទាប់ពីបញ្ចប់លំហាត់អនុវត្តនេះ និស្សិតនឹងអាចយល់ដឹង និងអនុវត្តជំនាញគ្រប់គ្រង DHCP Server នៅលើប្រព័ន្ធប្រតិបត្តិការ Ubuntu Linux បានយ៉ាងស្ទាត់ជំនាញ ដូចខាងក្រោម៖

- **កំណត់ Static IP Address នៅលើ Ubuntu Server** ដោយប្រើប្រាស់ `Netplan` មុនពេលតំឡើង DHCP Service។
- តំឡើង និងគ្រប់គ្រងកញ្ចប់កម្មវិធី `isc-dhcp-server` និងកំណត់ Network Interface សម្រាប់ស្តាប់សំណើ DHCP។
- កំណត់រចនាសម្ព័ន្ធឯកសារ `/etc/dhcp/dhcpd.conf` រួមមាន Subnet, IP Pool (Range), Default Gateway, DNS Server, Lease Time និង **DHCP Reservation (Fixed IP)** តាម MAC Address។
- ផ្ទៀងផ្ទាត់ Syntax របស់ Configuration File, គ្រប់គ្រង Service តាម `systemctl` និងអនុញ្ញាត UDP Port 67 នៅលើ **UFW Firewall**។
- សាកល្បងទទួល IP ដោយស្វ័យប្រវត្តិនៅលើ Ubuntu និង Windows Client ព្រមទាំងត្រួតពិនិត្យ **DHCP Leases** និង **DORA Logs**។

## ២. តម្រូវការប្រព័ន្ធ និងបរិស្ថានអនុវត្ត (Prerequisites & Lab Environment)

- **កម្មវិធី Virtualization៖** VMware Workstation Pro / Player ឬ Oracle VirtualBox។
- **ម៉ាស៊ីន Server (១ គ្រឿង)៖** Ubuntu Server 22.04 LTS ឬ 24.04 LTS (RAM យ៉ាងតិច 1 GB, មានសិទ្ធិ `sudo`)។
- **ម៉ាស៊ីន Client (១ ឬ ២ គ្រឿង)៖** Ubuntu Desktop / Server Client និង/ឬ Windows 10/11 សម្រាប់សាកល្បងទទួល Dynamic IP និង Reserved IP។
- **ការភ្ជាប់ Network របស់ VM៖** ភ្ជាប់ Network Adapter របស់ Server និង Client ទាំងអស់ចូលទៅក្នុង **LAN Segment / Internal Network** តែមួយ (ឧទាហរណ៍៖ `DHCP-LAB-NET`)។

> [!IMPORTANT]
> ប្រសិនបើប្រើ **Host-Only Network** នៅលើ VMware ឬ VirtualBox ត្រូវប្រាកដថាបាន **បិទ (Disable) មុខងារ Built-in DHCP Server របស់កម្មវិធី VM** ជាមុនសិន ដើម្បីកុំឱ្យមានជម្លោះ (Rogue DHCP Conflict) ជាមួយ Ubuntu DHCP Server ដែលយើងបង្កើត។ ក្នុងជំហានតំឡើងកញ្ចប់កម្មវិធី (`apt install`) Server ត្រូវការភ្ជាប់ Internet (NAT Adapter) ជាបណ្តោះអាសន្ន រួចប្តូរមក LAN Segment វិញ។

## ៣. ដ្យាក្រាមបណ្តាញ និងតារាងអាសយដ្ឋាន IP (Network Diagram & IP Table)

រចនាសម្ព័ន្ធបណ្តាញ (Network Topology) នៃលំហាត់អនុវត្តប្រើប្រាស់ Subnet `192.168.100.0/24`។ Ubuntu DHCP Server មាន Static IP `192.168.100.10` ហើយផ្តល់ Dynamic IP ចាប់ពី `.50` ដល់ `.150` ដល់ Client 1 និងផ្តល់ Fixed IP (`.200`) ដល់ Client 2 តាមរយៈ MAC Address Reservation។

```mermaid
flowchart TB
    subgraph LAN["Broadcast Domain: DHCP-LAB-NET (192.168.100.0/24)"]
        SRV["Ubuntu DHCP Server<br/>ubuntu-dhcp-srv (isc-dhcp-server)<br/>ens33: 192.168.100.10/24 | UDP 67"]
        GW["Router / Default Gateway<br/>R1-Gateway (Simulated)<br/>eth0: 192.168.100.1/24"]
        SW["Virtual LAN Switch<br/>LAN Segment: DHCP-LAB-NET"]
        C1["Client 1 (Ubuntu Client)<br/>ubuntu-client01 (Dynamic DHCP)<br/>Pool: 192.168.100.50 - 192.168.100.150"]
        C2["Client 2 (Reserved Host)<br/>client02-reserved (Fixed IP)<br/>MAC: 00:0c:29:ab:cd:ef -> 192.168.100.200/24"]

        SRV -- "ens33 (.10)" --- SW
        GW -- "Gateway (.1)" --- SW
        SW -- "Dynamic IP (DORA)" --- C1
        SW -- "Reserved IP (.200)" --- C2
    end
```

### តារាងទី ១៖ តារាងអាសយដ្ឋាន IP របស់ឧបករណ៍ក្នុង Lab (IP Addressing Table)

| ឧបករណ៍ (Device) | Interface | IP Address / Mask | Gateway | តួនាទី (Role) |
| :--- | :--- | :--- | :--- | :--- |
| **ubuntu-dhcp-srv** | `ens33` | `192.168.100.10/24` | `192.168.100.1` | DHCP Server (Static IP) |
| **R1-Gateway** | `eth0 / G0/0` | `192.168.100.1/24` | — | Default Gateway (Simulated) |
| **ubuntu-client01** | `ens33` | DHCP (Pool `.50–.150`) | `192.168.100.1` | Dynamic DHCP Client |
| **client02-reserved** | `Ethernet` | `192.168.100.200/24` | `192.168.100.1` | Static Reservation (MAC) |

### តារាងទី ២៖ ប៉ារ៉ាម៉ែត្រកំណត់រចនាសម្ព័ន្ធ DHCP Scope (DHCP Configuration Parameters)

| ប៉ារ៉ាម៉ែត្រ (Parameter) | តម្លៃកំណត់ (Value) | ការពិពណ៌នា (Description) |
| :--- | :--- | :--- |
| **Subnet & Netmask** | `192.168.100.0 / 255.255.255.0` | អាសយដ្ឋានបណ្តាញមេ (`/24`) សម្រាប់ LAN Segment |
| **Dynamic IP Pool** | `192.168.100.50 – 192.168.100.150` | ចន្លោះ IP ចំនួន 101 អាសយដ្ឋានសម្រាប់ចែកជូន Client ស្វ័យប្រវត្តិ |
| **Default Gateway** | `192.168.100.1` | អាសយដ្ឋាន Router (`option routers`) សម្រាប់ចេញក្រៅ Subnet |
| **DNS Servers** | `8.8.8.8, 1.1.1.1` | ម៉ាស៊ីនមេបកប្រែឈ្មោះ Domain (Google & Cloudflare DNS) |
| **Domain Name** | `lab.local` | ឈ្មោះ Domain ផ្ទៃក្នុងសម្រាប់បណ្តាញ Lab |
| **Lease Time** | `600s` (Default) / `7200s` (Max) | រយៈពេលខ្ចី IP (១០ នាទី ដើម្បីងាយស្រួលតាមដាន Renewal ក្នុង Lab) |
| **Static Reservation** | `00:0c:29:ab:cd:ef -> .200` | ផ្តល់ IP ថេរ `192.168.100.200` ដល់ Client 2 (ក្រៅ Dynamic Pool) |

## ៤. ជំហានអនុវត្តលម្អិត (Step-by-Step Configuration Guide)

### ជំហានទី ១៖ ពិនិត្យ Network Interface និងកំណត់ Static IP ដោយប្រើ Netplan

ម៉ាស៊ីន DHCP Server ត្រូវតែមាន Static IP Address ជានិច្ច ដើម្បីឱ្យ Client អាចទាក់ទងមកសុំ និងបន្តអាយុ IP (Renew Lease) បានត្រឹមត្រូវ។ ជាដំបូង សូមពិនិត្យឈ្មោះ Network Interface របស់ម៉ាស៊ីន Ubuntu Server (ជាទូទៅគឺ `ens33` លើ VMware ឬ `enp0s3` លើ VirtualBox)៖

```bash
ip -br link show
ls /etc/netplan/
```

បើកកែសម្រួលឯកសារ Netplan (ឧទាហរណ៍ `/etc/netplan/00-installer-config.yaml` ឬ `50-cloud-init.yaml`) ដោយប្រើ `nano` រួចកំណត់ Static IP `192.168.100.10/24` (ឯកសារ YAML ត្រូវរក្សាការដកឃ្លា Space ឱ្យត្រឹមត្រូវ ហាមប្រើ Tab)៖

```bash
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
        - 192.168.100.10/24
      routes:
        - to: default
          via: 192.168.100.1
      nameservers:
        addresses: [8.8.8.8, 1.1.1.1]
```

កំណត់ Permission សុវត្ថិភាព រួចអនុវត្តការផ្លាស់ប្តូរ Netplan និងផ្ទៀងផ្ទាត់អាសយដ្ឋាន IP ថ្មី៖

```bash
sudo chmod 600 /etc/netplan/00-installer-config.yaml
sudo netplan apply
ip addr show ens33
```

### ជំហានទី ២៖ ធ្វើបច្ចុប្បន្នភាពប្រព័ន្ធ និងតំឡើង ISC DHCP Server

ធ្វើបច្ចុប្បន្នភាពបញ្ជីកញ្ចប់កម្មវិធី (APT Repository) ហើយតំឡើងកញ្ចប់កម្មវិធី `isc-dhcp-server` (ត្រូវការតភ្ជាប់ Internet ជាបណ្តោះអាសន្ន)៖

```bash
sudo apt update
sudo apt install isc-dhcp-server -y
dhcpd --version
```

> **កំណត់សម្គាល់៖** បន្ទាប់ពីតំឡើងភ្លាម Service អាចបង្ហាញស្ថានភាព `failed` ជាធម្មតា ព្រោះយើងមិនទាន់បានកំណត់ Interface និង Subnet នៅឡើយទេ។ (សម្រាប់បរិស្ថាន Production ជំនាន់ថ្មីៗលើ Ubuntu 24.04+ ក្រុមហ៊ុន ISC ក៏មាន **Kea DHCP** ជាជម្រើសជំនួសផងដែរ ប៉ុន្តែ `isc-dhcp-server` នៅតែជាស្តង់ដារសំខាន់សម្រាប់មូលដ្ឋាន Linux Administration)។

### ជំហានទី ៣៖ កំណត់ Network Interface សម្រាប់ DHCP Server

កែសម្រួលឯកសារ `/etc/default/isc-dhcp-server` ដើម្បីប្រាប់ DHCP Daemon ឱ្យដំណើរការ និងស្តាប់សំណើ IPv4 តែនៅលើ Interface `ens33` ប៉ុណ្ណោះ៖

```bash
sudo nano /etc/default/isc-dhcp-server
```

```bash
# Specify the IPv4 listening interface:
INTERFACESv4="ens33"
INTERFACESv6=""
```

### ជំហានទី ៤៖ បម្រុងទុក និងកំណត់រចនាសម្ព័ន្ធឯកសារ `/etc/dhcp/dhcpd.conf`

មុនពេលកែសម្រួលឯកសារ Configuration សំខាន់ៗនៅលើ Linux អ្នកគ្រប់គ្រងប្រព័ន្ធគួរតែបង្កើតឯកសារបម្រុងទុក (Backup) ជាមុនសិន៖

```bash
sudo cp /etc/dhcp/dhcpd.conf /etc/dhcp/dhcpd.conf.bak
sudo nano /etc/dhcp/dhcpd.conf
```

បន្ថែម ឬកែសម្រួលខ្លឹមសារ Configuration ខាងក្រោមចូលទៅក្នុងឯកសារ (សូមជំនួស MAC Address ក្នុងប្លុក `host client02-reserved` ដោយ MAC Address ពិតប្រាកដរបស់ម៉ាស៊ីន Client 2 របស់អ្នក)៖

```conf
# Set this server as the official DHCP server for the local LAN
authoritative;

# Global DHCP Options
option domain-name "lab.local";
option domain-name-servers 8.8.8.8, 1.1.1.1;
default-lease-time 600;
max-lease-time 7200;

# Subnet Declaration & Dynamic IP Pool
subnet 192.168.100.0 netmask 255.255.255.0 {
    range 192.168.100.50 192.168.100.150;
    option subnet-mask 255.255.255.0;
    option routers 192.168.100.1;
    option broadcast-address 192.168.100.255;
}

# Static DHCP Reservation (Fixed IP by MAC Address)
host client02-reserved {
    hardware ethernet 00:0c:29:ab:cd:ef;
    fixed-address 192.168.100.200;
}
```

**ការពន្យល់ពាក្យបញ្ជាសំខាន់ៗក្នុង `dhcpd.conf`៖**

- `authoritative;` — បញ្ជាក់ថា Server នេះជា DHCP Server ផ្លូវការសម្រាប់ Subnet នេះ (ឆ្លើយតប DHCPNAK ប្រសិនបើ Client សុំ IP ខុស Subnet)។
- `range 192.168.100.50 192.168.100.150;` — កំណត់ចន្លោះ Dynamic IP Pool ដែលចែកជូន Client ស្វ័យប្រវត្តិ។
- `option routers` និង `option domain-name-servers` — ផ្តល់ Default Gateway និង DNS Servers ដល់ Client ដោយស្វ័យប្រវត្តិ។
- `host ... { hardware ethernet ...; fixed-address ...; }` — កំណត់ DHCP Reservation ដើម្បីផ្តល់ IP ដដែលជានិច្ចដល់ឧបករណ៍សំខាន់ៗ (ដូចជា Printer ឬ Admin PC) ដោយជ្រើសរើស IP នៅក្រៅ Dynamic Range។

### ជំហានទី ៥៖ ផ្ទៀងផ្ទាត់ Syntax, ចាប់ផ្តើម Service និងបើក Firewall (UFW)

មុនពេល Restart Service ត្រូវប្រើពាក្យបញ្ជា `dhcpd -t` ដើម្បីពិនិត្យកំហុសអក្ខរាវិរុទ្ធ (Syntax) ដូចជាការភ្លេចសញ្ញា Semicolon (`;`) ឬសញ្ញាវង់ក្រចក `{}`៖

```bash
# 1. Test dhcpd.conf syntax (must return no errors)
sudo dhcpd -t -cf /etc/dhcp/dhcpd.conf

# 2. Restart, enable at boot, and check service status
sudo systemctl restart isc-dhcp-server
sudo systemctl enable isc-dhcp-server
sudo systemctl status isc-dhcp-server

# 3. Allow DHCP server traffic (UDP Port 67) in UFW firewall
sudo ufw allow 67/udp
sudo ufw status
```

> **លទ្ធផលដែលត្រូវឃើញ៖** នៅក្នុង `systemctl status isc-dhcp-server` ត្រូវបង្ហាញពាក្យ `active (running)` ពណ៌បៃតង។

### ជំហានទី ៦៖ សាកល្បងទទួល IP នៅលើ Client Machines (Client Verification)

ប្រាកដថា Network Adapter របស់ Ubuntu Server និង Client ទាំងអស់ត្រូវបានភ្ជាប់ចូល LAN Segment (`DHCP-LAB-NET`) ដូចគ្នា ហើយម៉ាស៊ីន Client កំណត់ទទួល IP ជា DHCP (Automatic)។

**ក. សាកល្បងនៅលើ Ubuntu Client (`ubuntu-client01`)៖**

```bash
# Release old IP and request a new lease with verbose DORA output
sudo dhclient -r ens33
sudo dhclient -v ens33

# Verify assigned IP, default gateway, and connectivity to server
ip addr show ens33
ip route
ping -c 4 192.168.100.10
```

**ខ. សាកល្បងនៅលើ Windows Client (ប្រសិនបើប្រើ Windows 10/11 ក្នុង Command Prompt)៖**

```cmd
ipconfig /release
ipconfig /renew
ipconfig /all
ping 192.168.100.10
```

### ជំហានទី ៧៖ ត្រួតពិនិត្យ DHCP Leases និង System Logs នៅលើ Server

ត្រឡប់មកម៉ាស៊ីន Ubuntu DHCP Server វិញ ដើម្បីពិនិត្យមើលបញ្ជី IP ដែលបានចែកជូន Client (Leases) និងតាមដានកញ្ចប់ព័ត៌មាន DORA (`DHCPDISCOVER -> DHCPOFFER -> DHCPREQUEST -> DHCPACK`) នៅក្នុង System Logs៖

```bash
# 1. View active DHCP leases issued to clients
cat /var/lib/dhcp/dhcpd.leases

# 2. Inspect DORA handshake logs via systemd journal
sudo journalctl -u isc-dhcp-server -n 30 --no-pager

# 3. Verify dhcpd is listening on UDP Port 67
sudo ss -ulnp | grep 67
```

## ៥. ការដោះស្រាយបញ្ហាទូទៅ (Common Troubleshooting Guide)

| រោគសញ្ញា / កំហុស (Error / Symptom) | មូលហេតុ (Possible Cause) | វិធីដោះស្រាយ (Resolution) |
| :--- | :--- | :--- |
| `Job for isc-dhcp-server failed` | កំហុស Syntax ក្នុង `dhcpd.conf` (ភ្លេច `;` ឬ `{}`) ឬកំណត់ឈ្មោះ Interface ខុស | រត់ `sudo dhcpd -t` និង `journalctl -xeu isc-dhcp-server` ដើម្បីមើលបន្ទាត់ខុស |
| `No subnet declaration for ens33` | Static IP របស់ Server មិនស្ថិតក្នុង Subnet `192.168.100.0/24` ដូចក្នុង `dhcpd.conf` | ពិនិត្យ `ip a` ហើយកែ Netplan ឱ្យត្រូវនឹង Subnet រួចរត់ `sudo netplan apply` |
| Client ទទួលបាន IP ផ្សេង (មិនមែន `.100.x`) | បើក Built-in DHCP របស់ VMware/VirtualBox ឬភ្ជាប់ Network Adapter ខុស Segment | បិទ Hypervisor DHCP ហើយដាក់ Server និង Client ក្នុង LAN Segment តែមួយ |
| Client 2 មិនទទួលបាន Reserved IP (`.200`) | បញ្ចូល MAC Address ខុស ឬ Client កំពុងកាន់ Lease ចាស់ | ផ្ទៀងផ្ទាត់ MAC ដោយ `ip link` / `getmac` រួច Restart Server និងរត់ `dhclient -r && dhclient` |

## ៦. លំហាត់អនុវត្តបន្ថែម និងសំណួរត្រួតពិនិត្យ (Lab Tasks & Review Questions)

### ក. កិច្ចការអនុវត្តដែលនិស្សិតត្រូវបំពេញ និងថតអេក្រង់បញ្ជូន (Deliverable Tasks)

- [ ] **កិច្ចការទី ១ (DHCP Pool & Service Status)៖** កំណត់ DHCP Server តាមដ្យាក្រាមខាងលើ ហើយថតអេក្រង់លទ្ធផល `systemctl status isc-dhcp-server` ដែលបង្ហាញ `active (running)`។
- [ ] **កិច្ចការទី ២ (Dynamic IP Assignment)៖** បង្ហាញលទ្ធផល `ip addr` (ឬ `ipconfig /all`) នៅលើ Client 1 ដែលទទួលបាន IP ក្នុងចន្លោះ `192.168.100.50–150` ព្រមទាំង Ping ទៅ Server ជោគជ័យ។
- [ ] **កិច្ចការទី ៣ (DHCP Reservation)៖** រក MAC Address ពិតប្រាកដរបស់ Client 2 ហើយបន្ថែមប្លុក `host` ក្នុង `dhcpd.conf` ដើម្បីឱ្យ Client 2 ទទួលបាន Fixed IP `192.168.100.200` ជានិច្ច។
- [ ] **កិច្ចការទី ៤ (Leases & DORA Logs)៖** ថតអេក្រង់លទ្ធផល `cat /var/lib/dhcp/dhcpd.leases` និង `journalctl -u isc-dhcp-server` ដែលបង្ហាញដំណើរការ DORA ពេញលេញ។

### ខ. សំណួរត្រួតពិនិត្យការយល់ដឹង (Review Questions)

1. ហេតុអ្វីបានជាម៉ាស៊ីន DHCP Server ចាំបាច់ត្រូវកំណត់ Static IP Address មុនពេលដំឡើង DHCP Service?
2. តើដំណើរការ DORA ក្នុងពិធីការ DHCP មាន ៤ ដំណាក់កាលអ្វីខ្លះ? ចូរបញ្ជាក់លេខ UDP Port របស់ Server និង Client។
3. តើឯកសារ `/etc/default/isc-dhcp-server` និង `/etc/dhcp/dhcpd.conf` មានតួនាទីខុសគ្នាដូចម្តេច?
4. ហេតុអ្វីបានជា Fixed IP ក្នុង DHCP Reservation (`192.168.100.200`) គួរត្រូវកំណត់នៅក្រៅ Dynamic Pool (`.50–.150`)?
5. តើពាក្យបញ្ជាអ្វីខ្លះត្រូវប្រើដើម្បីពិនិត្យ Syntax របស់ `dhcpd.conf` និងពិនិត្យបញ្ជី IP ដែលបានចែកជូន Client?

### តារាងទី ៣៖ លក្ខណៈវិនិច្ឆ័យវាយតម្លៃពិន្ទុលំហាត់ (Lab Evaluation Rubric)

| ល.រ | ផ្នែកវាយតម្លៃ (Criteria) | ពិន្ទុពេញ | ពិន្ទុទទួលបាន |
| :---: | :--- | :---: | :---: |
| ១ | ការកំណត់ Static IP តាម Netplan និងតំឡើង `isc-dhcp-server` | 20% | |
| ២ | ការកំណត់ `dhcpd.conf` (Subnet, Pool, Gateway, DNS, Lease Time) | 30% | |
| ៣ | ការកំណត់ DHCP Reservation តាម MAC Address និងសាកល្បង Client | 30% | |
| ៤ | ការត្រួតពិនិត្យ Leases / DORA Logs និងការឆ្លើយសំណួរត្រួតពិនិត្យ | 20% | |
| **សរុប** | **ពិន្ទុសរុប (Total Score)** | **100%** | |
