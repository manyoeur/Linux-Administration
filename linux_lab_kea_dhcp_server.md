# លំហាត់អនុវត្ត៖ ការតំឡើង និងកំណត់រចនាសម្ព័ន្ធ Kea DHCP Server នៅលើ Ubuntu OS

> **Hands-On Lab:** Installing and Configuring ISC Kea DHCPv4 Server (JSON) on Ubuntu Server 22.04 / 24.04 LTS

| ព័ត៌មានលំហាត់ (Lab Info) | ព័ត៌មានលម្អិត (Details) | ព័ត៌មាននិស្សិត (Student Info) | បំពេញព័ត៌មាន (Fill In) |
| :--- | :--- | :--- | :--- |
| **មុខវិជ្ជា (Course)** | Linux System Administration | **ឈ្មោះនិស្សិត / ក្រុម** | `________________________` |
| **ប្រព័ន្ធប្រតិបត្តិការ (OS)** | Ubuntu Server 22.04 / 24.04 LTS | **អត្តលេខ (Student ID)** | `________________________` |
| **សេវាកម្ម / រយៈពេល** | ISC Kea DHCPv4 • ៩០ នាទី | **កាលបរិច្ឆេទ (Date)** | `________________________` |

---

## ១. គោលបំណងនៃលំហាត់ (Lab Objectives)

ISC Kea DHCP គឺជាម៉ាស៊ីនមេ DHCP ជំនាន់ថ្មីផ្លូវការរបស់ ISC ដែលជំនួស `isc-dhcp-server` ចាស់ ដោយប្រើប្រាស់ទម្រង់ឯកសារ JSON ដ៏ទំនើប និងមានដំណើរការលឿនជាងមុន។ បន្ទាប់ពីបញ្ចប់លំហាត់នេះ និស្សិតនឹងអាច៖

- **កំណត់ Static IP Address នៅលើ Ubuntu Server** ដោយប្រើប្រាស់ `Netplan` មុនពេលតំឡើង Kea DHCP។
- តំឡើង និងគ្រប់គ្រងកញ្ចប់កម្មវិធី `kea-dhcp4-server` នៅលើ Ubuntu Server 22.04 / 24.04 LTS។
- កំណត់រចនាសម្ព័ន្ធឯកសារ JSON `/etc/kea/kea-dhcp4.conf` រួមមាន Interface, Lease Database (Memfile CSV), Subnet4, Pool, Option Data (Gateway, DNS, Domain) និង **Host Reservation** តាម MAC Address។
- ផ្ទៀងផ្ទាត់ JSON Syntax ដោយ `kea-dhcp4 -t`, គ្រប់គ្រង Service តាម `systemctl` និងបើក UDP Port 67 នៅលើ **UFW Firewall**។
- សាកល្បងទទួល IP នៅលើ Ubuntu និង Windows Client ព្រមទាំងត្រួតពិនិត្យ `kea-leases4.csv` និង **DORA Logs**។

## ២. តម្រូវការប្រព័ន្ធ និងបរិស្ថានអនុវត្ត (Prerequisites & Lab Environment)

- **កម្មវិធី Virtualization៖** VMware Workstation Pro / Player ឬ Oracle VirtualBox។
- **ម៉ាស៊ីន Server (១ គ្រឿង)៖** Ubuntu Server 22.04 LTS ឬ 24.04 LTS (RAM យ៉ាងតិច 1 GB, មានសិទ្ធិ `sudo`)។
- **ម៉ាស៊ីន Client (១ ឬ ២ គ្រឿង)៖** Ubuntu Desktop / Server Client និង/ឬ Windows 10/11 សម្រាប់សាកល្បងទទួល Dynamic IP និង Reserved IP។
- **ការភ្ជាប់ Network របស់ VM៖** ភ្ជាប់ Network Adapter របស់ Server និង Client ទាំងអស់ចូលទៅក្នុង **LAN Segment / Internal Network** តែមួយ (ឧទាហរណ៍៖ `DHCP-LAB-NET`)។

> [!IMPORTANT]
> ប្រសិនបើធ្លាប់តំឡើង `isc-dhcp-server` នៅលើម៉ាស៊ីននេះពីមុន សូមបញ្ឈប់វាជាមុនសិន (`sudo systemctl disable --now isc-dhcp-server`) និងត្រូវ **បិទ Built-in DHCP Server របស់ VMware / VirtualBox** ដើម្បីជៀសវាងជម្លោះ UDP Port 67 និង Rogue DHCP Conflict។

## ៣. ដ្យាក្រាមបណ្តាញ និងតារាងអាសយដ្ឋាន IP (Network Diagram & IP Table)

រចនាសម្ព័ន្ធបណ្តាញ (Network Topology) សម្រាប់លំហាត់ Kea DHCPv4 ប្រើប្រាស់ Subnet `192.168.100.0/24`។ ម៉ាស៊ីន Server មាន Static IP `192.168.100.10` ហើយចែក Dynamic IP ចាប់ពី `.50` ដល់ `.150` ដល់ Client 1 និងផ្តល់ Fixed IP (`.200`) ដល់ Client 2 តាមរយៈ Host Reservation ក្នុងឯកសារ JSON។

```mermaid
flowchart TB
    subgraph LAN["Broadcast Domain: DHCP-LAB-NET (192.168.100.0/24)"]
        SRV["Ubuntu Kea DHCP Server<br/>ubuntu-dhcp-srv (kea-dhcp4-server)<br/>ens33: 192.168.100.10/24 | UDP 67"]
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
| **ubuntu-dhcp-srv** | `ens33` | `192.168.100.10/24` | `192.168.100.1` | Kea DHCPv4 Server (Static) |
| **R1-Gateway** | `eth0 / G0/0` | `192.168.100.1/24` | — | Default Gateway (Simulated) |
| **ubuntu-client01** | `ens33` | DHCP (Pool `.50–.150`) | `192.168.100.1` | Dynamic DHCP Client |
| **client02-reserved** | `Ethernet` | `192.168.100.200/24` | `192.168.100.1` | Kea Host Reservation (MAC) |

### តារាងទី ២៖ ប៉ារ៉ាម៉ែត្រកំណត់រចនាសម្ព័ន្ធ Kea DHCPv4 Scope (Configuration Parameters)

| ប៉ារ៉ាម៉ែត្រ JSON (Key) | តម្លៃកំណត់ (Value) | ការពិពណ៌នា (Description) |
| :--- | :--- | :--- |
| **interfaces-config** | `"ens33"` | កំណត់ Network Interface ស្តាប់សំណើ DHCPv4 ផ្ទាល់ក្នុង JSON |
| **subnet4 (id: 1)** | `192.168.100.0/24` | អាសយដ្ឋានបណ្តាញមេ (`/24`) សម្រាប់ LAN Segment |
| **pools** | `192.168.100.50 - 192.168.100.150` | ចន្លោះ IP ចំនួន 101 អាសយដ្ឋានសម្រាប់ចែកជូន Client ស្វ័យប្រវត្តិ |
| **option-data (routers)** | `192.168.100.1` | អាសយដ្ឋាន Default Gateway សម្រាប់ចេញក្រៅ Subnet |
| **option-data (DNS)** | `8.8.8.8, 1.1.1.1` | ម៉ាស៊ីនមេបកប្រែឈ្មោះ Domain (Google & Cloudflare DNS) |
| **valid-lifetime / timers** | `600s` (Renew: `300s`, Rebind: `525s`) | រយៈពេលខ្ចី IP (T1=50%, T2=87.5%) ងាយស្រួលតាមដានក្នុង Lab |
| **reservations** | `00:0c:29:ab:cd:ef -> .200` | ផ្តល់ IP ថេរ `192.168.100.200` ដល់ Client 2 (ក្រៅ Dynamic Pool) |

## ៤. ជំហានអនុវត្តលម្អិត (Step-by-Step Configuration Guide)

### ជំហានទី ១៖ ពិនិត្យ Network Interface និងកំណត់ Static IP ដោយប្រើ Netplan

ម៉ាស៊ីន Kea DHCP Server ត្រូវតែមាន Static IP Address ជានិច្ច ដើម្បីឱ្យ Client អាចទាក់ទងមកសុំ និងបន្តអាយុ IP (Renew Lease) បានត្រឹមត្រូវ។ ជាដំបូង សូមពិនិត្យឈ្មោះ Network Interface (ឧទាហរណ៍ `ens33` លើ VMware ឬ `enp0s3` លើ VirtualBox)៖

```bash
ip -br link show
ls /etc/netplan/
```

បើកកែសម្រួលឯកសារ Netplan (ឧទាហរណ៍ `/etc/netplan/00-installer-config.yaml`) ដោយប្រើ `nano` រួចកំណត់ Static IP `192.168.100.10/24`៖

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

កំណត់ Permission សុវត្ថិភាព រួចអនុវត្ត Netplan និងផ្ទៀងផ្ទាត់អាសយដ្ឋាន IP៖

```bash
sudo chmod 600 /etc/netplan/00-installer-config.yaml
sudo netplan apply
ip addr show ens33
```

### ជំហានទី ២៖ ធ្វើបច្ចុប្បន្នភាពប្រព័ន្ធ និងតំឡើង ISC Kea DHCPv4 Server

ធ្វើបច្ចុប្បន្នភាព APT Repository ហើយតំឡើងកញ្ចប់កម្មវិធី `kea-dhcp4-server` (ត្រូវការភ្ជាប់ Internet បណ្តោះអាសន្ន) រួចពិនិត្យកំណែ Kea ដែលបានតំឡើង៖

```bash
sudo apt update
sudo apt install kea-dhcp4-server -y
kea-dhcp4 -v
```

> **កំណត់សម្គាល់៖** ខុសពី `isc-dhcp-server` ដែលបែងចែកឯកសារជាពីរ (`/etc/default/isc-dhcp-server` និង `/etc/dhcp/dhcpd.conf`), **Kea DHCPv4** ប្រមូលផ្តុំការកំណត់ទាំងអស់ (Interface, Subnet, Options, Reservations, Logging) នៅក្នុងឯកសារ JSON តែមួយគឺ `/etc/kea/kea-dhcp4.conf`។

### ជំហានទី ៣៖ បម្រុងទុក និងកំណត់រចនាសម្ព័ន្ធឯកសារ `/etc/kea/kea-dhcp4.conf`

បម្រុងទុកឯកសារដើមជាមុនសិន រួចបើកកែសម្រួល `/etc/kea/kea-dhcp4.conf`៖

```bash
sudo cp /etc/kea/kea-dhcp4.conf /etc/kea/kea-dhcp4.conf.bak
sudo nano /etc/kea/kea-dhcp4.conf
```

បញ្ចូលខ្លឹមសារ JSON ខាងក្រោម (លុបខ្លឹមសារចាស់ចេញទាំងអស់ រួចជំនួស `hw-address` ដោយ MAC Address ពិតរបស់ Client 2 របស់អ្នក)៖

```json
{
  "Dhcp4": {
    "interfaces-config": { "interfaces": [ "ens33" ] },
    "lease-database": {
      "type": "memfile",
      "lfc-interval": 3600,
      "name": "/var/lib/kea/kea-leases4.csv"
    },
    "renew-timer": 300,
    "rebind-timer": 525,
    "valid-lifetime": 600,
    "max-valid-lifetime": 7200,
    "option-data": [
      { "name": "domain-name-servers", "data": "8.8.8.8, 1.1.1.1" },
      { "name": "domain-name", "data": "lab.local" }
    ],
    "subnet4": [
      {
        "id": 1,
        "subnet": "192.168.100.0/24",
        "pools": [ { "pool": "192.168.100.50 - 192.168.100.150" } ],
        "option-data": [ { "name": "routers", "data": "192.168.100.1" } ],
        "reservations": [
          {
            "hw-address": "00:0c:29:ab:cd:ef",
            "ip-address": "192.168.100.200",
            "hostname": "client02-reserved"
          }
        ]
      }
    ],
    "loggers": [
      {
        "name": "kea-dhcp4",
        "output_options": [ { "output": "stdout" } ],
        "severity": "INFO",
        "debuglevel": 0
      }
    ]
  }
}
```

**ការពន្យល់ប្លុក JSON សំខាន់ៗក្នុង `kea-dhcp4.conf`៖**

- `interfaces-config` — កំណត់ Network Interface (`ens33`) ដែល Kea ស្តាប់សំណើ DHCPv4។
- `lease-database` — ប្រើ `memfile` ដើម្បីរក្សាទុកបញ្ជី IP Leases ជាឯកសារ CSV (`/var/lib/kea/kea-leases4.csv`) ដែលងាយស្រួលអាន និងវិភាគ។
- `renew-timer` / `rebind-timer` / `valid-lifetime` — កំណត់ម៉ោង T1 (`300s`), T2 (`525s`) និងអាយុកាល IP សរុប (`600s`)។
- `subnet4` & `reservations` — កំណត់ Subnet ID, Dynamic Pool, Default Gateway (`routers`) និង Fixed IP តាម `hw-address`។

### ជំហានទី ៤៖ ផ្ទៀងផ្ទាត់ JSON Syntax, ចាប់ផ្តើម Service និងបើក Firewall (UFW)

ឯកសារ JSON តឹងរ៉ឹងលើសញ្ញាក្បៀស (`,`) និងសញ្ញាវង់ក្រចក `{}` / `[]`។ ត្រូវប្រើពាក្យបញ្ជា `kea-dhcp4 -t` ដើម្បីពិនិត្យ Syntax ជាមុនសិន មុនពេល Restart Service៖

```bash
# 1. Validate JSON syntax of kea-dhcp4.conf
sudo kea-dhcp4 -t /etc/kea/kea-dhcp4.conf

# 2. Restart, enable at boot, and verify service status
sudo systemctl restart kea-dhcp4-server
sudo systemctl enable kea-dhcp4-server
sudo systemctl status kea-dhcp4-server

# 3. Allow DHCP traffic (UDP Port 67) in UFW firewall
sudo ufw allow 67/udp
sudo ufw status
```

> **លទ្ធផលដែលត្រូវឃើញ៖** ពាក្យបញ្ជា `kea-dhcp4 -t` មិនត្រូវបង្ហាញ Error ឡើយ ហើយ `systemctl status kea-dhcp4-server` ត្រូវបង្ហាញ `active (running)` ពណ៌បៃតង។

### ជំហានទី ៥៖ សាកល្បងទទួល IP នៅលើ Client Machines (Client Verification)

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

**ខ. សាកល្បងនៅលើ Windows Client (Windows 10/11 ក្នុង Command Prompt)៖**

```cmd
ipconfig /release
ipconfig /renew
ipconfig /all
ping 192.168.100.10
```

### ជំហានទី ៦៖ ត្រួតពិនិត្យ Kea Leases (CSV) និង System Logs នៅលើ Server

ត្រឡប់មកម៉ាស៊ីន Ubuntu Kea DHCP Server វិញ ដើម្បីពិនិត្យបញ្ជី IP Leases ក្នុងឯកសារ CSV និងតាមដានដំណើរការ DORA (`DHCPDISCOVER -> DHCPOFFER -> DHCPREQUEST -> DHCPACK`) នៅក្នុង `systemd journal`៖

```bash
# 1. View active DHCPv4 leases in CSV format
cat /var/lib/kea/kea-leases4.csv

# 2. Inspect Kea DHCPv4 DORA logs via systemd journal
sudo journalctl -u kea-dhcp4-server -n 30 --no-pager

# 3. Verify kea-dhcp4 is listening on UDP Port 67
sudo ss -ulnp | grep 67
```

## ៥. ការដោះស្រាយបញ្ហាទូទៅ (Common Troubleshooting Guide)

| រោគសញ្ញា / កំហុស (Error / Symptom) | មូលហេតុ (Possible Cause) | វិធីដោះស្រាយ (Resolution) |
| :--- | :--- | :--- |
| `Syntax check failed (JSON parsing error)` | លើសសញ្ញាក្បៀស (Trailing Comma) នៅធាតុចុងក្រោយ ឬខ្វះសញ្ញា `{}` / `[]` | រត់ `sudo kea-dhcp4 -t /etc/kea/kea-dhcp4.conf` ដើម្បីមើលលេខបន្ទាត់ខុសក្នុង JSON |
| `Failed to select subnet / Interface error` | ឈ្មោះ Interface ក្នុង `interfaces-config` មិនត្រូវ ឬ Static IP ក្រៅ Subnet `.100.0/24` | ពិនិត្យ `ip a` ហើយផ្ទៀងផ្ទាត់ Netplan និង `"interfaces": ["ens33"]` |
| UDP Port 67 កំពុងជាប់ប្រើ (`Address already in use`) | មាន `isc-dhcp-server` ឬ `dnsmasq` កំពុងដំណើរការលើ Port 67 រួចហើយ | ពិនិត្យដោយ `sudo ss -ulnp \| grep 67` រួចបិទ Service ចាស់មុន Restart Kea |
| Client 2 មិនទទួលបាន Reserved IP (`.200`) | បញ្ចូល `hw-address` ខុស ឬ Client កំពុងកាន់ Lease ចាស់ក្នុង CSV | ពិនិត្យ MAC ដោយ `ip link` / `getmac` រួច Restart Kea និងរត់ `dhclient -r && dhclient` |

## ៦. លំហាត់អនុវត្តបន្ថែម និងសំណួរត្រួតពិនិត្យ (Lab Tasks & Review Questions)

### ក. កិច្ចការអនុវត្តដែលនិស្សិតត្រូវបំពេញ និងថតអេក្រង់បញ្ជូន (Deliverable Tasks)

- [ ] **កិច្ចការទី ១ (JSON Validation & Service Status)៖** ថតអេក្រង់លទ្ធផល `sudo kea-dhcp4 -t /etc/kea/kea-dhcp4.conf` និង `systemctl status kea-dhcp4-server` ដែលបង្ហាញ `active (running)`។
- [ ] **កិច្ចការទី ២ (Dynamic IP Assignment)៖** បង្ហាញលទ្ធផល `ip addr` (ឬ `ipconfig /all`) នៅលើ Client 1 ដែលទទួលបាន IP ក្នុងចន្លោះ `192.168.100.50–150` ព្រមទាំង Ping ទៅ Server ជោគជ័យ។
- [ ] **កិច្ចការទី ៣ (Kea Host Reservation)៖** រក MAC Address ពិតប្រាកដរបស់ Client 2 ហើយបន្ថែមក្នុងប្លុក `reservations` ដើម្បីឱ្យ Client 2 ទទួលបាន Fixed IP `192.168.100.200` ជានិច្ច។
- [ ] **កិច្ចការទី ៤ (CSV Leases & DORA Logs)៖** ថតអេក្រង់លទ្ធផល `cat /var/lib/kea/kea-leases4.csv` និង `journalctl -u kea-dhcp4-server` ដែលបង្ហាញដំណើរការ DORA។

### ខ. សំណួរត្រួតពិនិត្យការយល់ដឹង (Review Questions)

1. តើ Kea DHCP មានគុណសម្បត្តិអ្វីខ្លះបើធៀបនឹង `isc-dhcp-server` ចាស់ (ទាំងទម្រង់ Configuration និងការគ្រប់គ្រង Leases)?
2. តើដំណើរការ DORA ក្នុងពិធីការ DHCP មាន ៤ ដំណាក់កាលអ្វីខ្លះ? ចូរបញ្ជាក់លេខ UDP Port របស់ Server និង Client។
3. នៅក្នុង `/etc/kea/kea-dhcp4.conf` តើប្លុក `interfaces-config`, `lease-database` និង `option-data` មានតួនាទីអ្វីខ្លះ?
4. ហេតុអ្វីបានជា `renew-timer` (`300s`) និង `rebind-timer` (`525s`) ត្រូវកំណត់តូចជាង `valid-lifetime` (`600s`)?
5. តើពាក្យបញ្ជាអ្វីខ្លះត្រូវប្រើដើម្បីពិនិត្យ JSON Syntax របស់ Kea និងពិនិត្យបញ្ជី IP Leases ដែលបានចែកជូន Client?

### តារាងទី ៣៖ លក្ខណៈវិនិច្ឆ័យវាយតម្លៃពិន្ទុលំហាត់ (Lab Evaluation Rubric)

| ល.រ | ផ្នែកវាយតម្លៃ (Criteria) | ពិន្ទុពេញ | ពិន្ទុទទួលបាន |
| :---: | :--- | :---: | :---: |
| ១ | ការកំណត់ Static IP តាម Netplan និងតំឡើង `kea-dhcp4-server` | 20% | |
| ២ | ការកំណត់ `kea-dhcp4.conf` (JSON, Subnet4, Pool, Options, Timers) | 30% | |
| ៣ | ការកំណត់ Host Reservation តាម MAC Address និងសាកល្បង Client | 30% | |
| ៤ | ការត្រួតពិនិត្យ `kea-leases4.csv` / DORA Logs និងឆ្លើយសំណួរ | 20% | |
| **សរុប** | **ពិន្ទុសរុប (Total Score)** | **100%** | |
