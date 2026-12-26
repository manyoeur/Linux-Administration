
# ការតំឡើង Web Server (Apache2 + Virtual Hosts + HTTPS) នៅលើ Ubuntu OS

> **Hands-On Lab:** Installing and Configuring Apache2 Web Server with Name-Based Virtual Hosts & SSL/TLS (HTTPS) on Ubuntu Server 22.04 / 24.04 LTS

| ព័ត៌មានលំហាត់ (Lab Info) | ព័ត៌មានលម្អិត (Details) | ព័ត៌មាននិស្សិត (Student Info) | បំពេញព័ត៌មាន (Fill In) |
| :--- | :--- | :--- | :--- |
| **មុខវិជ្ជា (Course)** | Linux System Administration | **ឈ្មោះនិស្សិត / ក្រុម** | `________________________` |
| **ប្រព័ន្ធប្រតិបត្តិការ (OS)** | Ubuntu Server 22.04 / 24.04 LTS | **អត្តលេខ (Student ID)** | `________________________` |
| **សេវាកម្ម / រយៈពេល** | Apache2 + SSL/TLS • ៩០ នាទី | **កាលបរិច្ឆេទ (Date)** | `________________________` |

---

## ១. គោលបំណងនៃលំហាត់ (Lab Objectives)

Apache HTTP Server (`apache2`) គឺជាកម្មវិធី Web Server ប្រភពបើកចំហដ៏ពេញនិយមបំផុតលើប្រព័ន្ធ Linux។ បន្ទាប់ពីបញ្ចប់លំហាត់អនុវត្តនេះ និស្សិតនឹងអាច៖

- កំណត់ Static IP (`192.168.100.30/24`) និងតំឡើង `Apache2` នៅលើ Ubuntu Server 22.04 / 24.04 LTS។
- បង្កើត **Name-Based Virtual Hosts** ចំនួន ២ (`www.lab.local` និង `portal.lab.local`) លើអាសយដ្ឋាន IP តែមួយ ដោយកំណត់ `DocumentRoot` និង File Permissions ត្រឹមត្រូវ។
- បង្កើត **Self-Signed SSL/TLS Certificate** ដោយប្រើ `OpenSSL` (រួមមាន Subject Alternative Name — SAN) ដើម្បីបើកដំណើរការ **HTTPS (TCP Port 443)**។
- កំណត់ **HTTP-to-HTTPS Redirect (301)**, ផ្ទៀងផ្ទាត់ Syntax ដោយ `apache2ctl configtest` និងបើក **UFW Apache Full**។
- សាកល្បងការចូលមើលវេបសាយ ពិនិត្យ Certificate ដោយ `curl` / `openssl s_client` និងវិភាគ **Access / Error Logs**។

## ២. តម្រូវការប្រព័ន្ធ និងបរិស្ថានអនុវត្ត (Prerequisites & Lab Environment)

- **កម្មវិធី Virtualization៖** VMware Workstation Pro / Player ឬ Oracle VirtualBox។
- **ម៉ាស៊ីន Web Server (១ គ្រឿង)៖** Ubuntu Server 22.04 / 24.04 LTS (IP: `192.168.100.30/24`, មានសិទ្ធិ `sudo`)។
- **ម៉ាស៊ីន Client (១ គ្រឿង)៖** Ubuntu Desktop / Windows 10/11 (IP: `192.168.100.50/24`) ក្នុង LAN Segment ដូចគ្នា (`WEB-LAB-NET`)។
- **ការបកប្រែឈ្មោះ Domain៖** ភ្ជាប់ជាមួយ BIND9 DNS Server (`192.168.100.20`) ពីលំហាត់មុន ឬបន្ថែមក្នុងឯកសារ `/etc/hosts` លើម៉ាស៊ីន Client។

> [!IMPORTANT]
> សម្រាប់បរិស្ថាន Lab ផ្ទៃក្នុង (`lab.local`) យើងប្រើ Self-Signed SSL Certificate ដោយប្រើ OpenSSL ដូច្នេះ Browser នឹងបង្ហាញការព្រមានសុវត្ថិភាពជាធម្មតា (ចុច **Advanced → Accept the Risk**)។ សម្រាប់ Domain សាធារណៈពិតប្រាកដលើ Internet អ្នកគ្រប់គ្រងប្រព័ន្ធប្រើ **Let's Encrypt (Certbot)** ដើម្បីទទួលបាន Trusted SSL Certificate ដោយឥតគិតថ្លៃ។

## ៣. ដ្យាក្រាមបណ្តាញ និងតារាង Virtual Hosts (Network Diagram & VHosts Table)

រចនាសម្ព័ន្ធបណ្តាញនៃលំហាត់ Apache2 Web Server ប្រើប្រាស់ Subnet `192.168.100.0/24`។ ម៉ាស៊ីន Server (`192.168.100.30`) បម្រើវេបសាយចំនួន ២ (`www.lab.local` និង `portal.lab.local`) ដោយបង្វែរសំណើ HTTP (Port 80) ទៅ HTTPS (Port 443) ដោយស្វ័យប្រវត្តិ។

<img width="975" height="556" alt="image" src="https://github.com/user-attachments/assets/b31fc051-4cdf-4ff5-b43b-d00bef41eb0b" />


### តារាងទី ១៖ តារាងអាសយដ្ឋាន IP របស់ឧបករណ៍ក្នុង Lab (IP Addressing Table)

| Hostname (FQDN) | Interface | IP Address / Mask | Gateway / DNS | តួនាទី (Role) |
| :--- | :--- | :--- | :--- | :--- |
| **www.lab.local** | `ens33` | `192.168.100.30/24` | GW `.1` / DNS `.20` | Apache2 Web Server (80/443) |
| **ns1.lab.local** | `ens33` | `192.168.100.20/24` | GW `.1` | BIND9 DNS Server (Optional) |
| **client01.lab.local** | `ens33` | `192.168.100.50/24` | GW `.1` / DNS `.20` | Ubuntu / Windows Client |

### តារាងទី ២៖ ផែនការកំណត់ Virtual Hosts និង SSL/TLS (Virtual Hosts Plan)

| ServerName | DocumentRoot | Config File | Ports & SSL |
| :--- | :--- | :--- | :--- |
| **www.lab.local** | `/var/www/www.lab.local/html` | `www.lab.local.conf` | `80 -> 443` (HTTPS) |
| **portal.lab.local** | `/var/www/portal.lab.local/html` | `portal.lab.local.conf` | `80 -> 443` (HTTPS) |

## ៤. ជំហានអនុវត្តលម្អិត (Step-by-Step Configuration Guide)

### ជំហានទី ១៖ កំណត់ Hostname និង Static IP ដោយប្រើ Netplan

```bash
sudo hostnamectl set-hostname www.lab.local
sudo nano /etc/netplan/00-installer-config.yaml
```

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    ens33:
      dhcp4: no
      addresses: [192.168.100.30/24]
      routes:
        - to: default
          via: 192.168.100.1
      nameservers:
        search: [lab.local]
        addresses: [192.168.100.20, 8.8.8.8]
```

```bash
sudo chmod 600 /etc/netplan/00-installer-config.yaml
sudo netplan apply && ip addr show ens33
```

### ជំហានទី ២៖ ធ្វើបច្ចុប្បន្នភាពប្រព័ន្ធ និងតំឡើង Apache2 Web Server

```bash
sudo apt update
sudo apt install apache2 openssl curl -y
apache2 -v
sudo systemctl enable --now apache2
sudo systemctl status apache2
```

### ជំហានទី ៣៖ បង្កើត DocumentRoot និងទំព័រ HTML សម្រាប់ Virtual Hosts ទាំងពីរ

```bash
# 1. Create DocumentRoot directories
sudo mkdir -p /var/www/www.lab.local/html
sudo mkdir -p /var/www/portal.lab.local/html

# 2. Create sample index.html for www.lab.local
sudo tee /var/www/www.lab.local/html/index.html > /dev/null << 'EOF'
<!DOCTYPE html>
<html><head><title>WWW - Lab Local</title></head>
<body><h1>Welcome to www.lab.local (HTTPS Enabled)</h1></body></html>
EOF

# 3. Create sample index.html for portal.lab.local
sudo tee /var/www/portal.lab.local/html/index.html > /dev/null << 'EOF'
<!DOCTYPE html>
<html><head><title>Student Portal</title></head>
<body><h1>Welcome to Student Portal (portal.lab.local)</h1></body></html>
EOF

# 4. Set ownership and permissions
sudo chown -R www-data:www-data /var/www/www.lab.local /var/www/portal.lab.local
sudo chmod -R 755 /var/www/www.lab.local /var/www/portal.lab.local
```

### ជំហានទី ៤៖ បង្កើត Self-Signed SSL/TLS Certificate ដោយប្រើ OpenSSL

បង្កើត Private Key និង SSL Certificate (សុពលភាព ៣៦៥ ថ្ងៃ) ដោយភ្ជាប់ Subject Alternative Name (SAN) សម្រាប់ទាំង `www.lab.local` និង `portal.lab.local`៖

```bash
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /etc/ssl/private/lab.local.key \
  -out /etc/ssl/certs/lab.local.crt \
  -subj "/C=KH/ST=SiemReap/L=SiemReap/O=LinuxLab/CN=www.lab.local" \
  -addext "subjectAltName=DNS:www.lab.local,DNS:portal.lab.local"

# Secure the private key file permissions
sudo chmod 600 /etc/ssl/private/lab.local.key
ls -l /etc/ssl/certs/lab.local.crt /etc/ssl/private/lab.local.key
```

### ជំហានទី ៥៖ កំណត់រចនាសម្ព័ន្ធ Virtual Hosts (HTTP -> HTTPS Redirect & SSL)

បង្កើត `/etc/apache2/sites-available/www.lab.local.conf`៖

```apache
<VirtualHost *:80>
    ServerName www.lab.local
    Redirect permanent / https://www.lab.local/
</VirtualHost>

<VirtualHost *:443>
    ServerName www.lab.local
    DocumentRoot /var/www/www.lab.local/html
    SSLEngine on
    SSLCertificateFile /etc/ssl/certs/lab.local.crt
    SSLCertificateKeyFile /etc/ssl/private/lab.local.key
    ErrorLog ${APACHE_LOG_DIR}/www.lab.local_error.log
    CustomLog ${APACHE_LOG_DIR}/www.lab.local_access.log combined
</VirtualHost>
```

បង្កើត `/etc/apache2/sites-available/portal.lab.local.conf`៖

```apache
<VirtualHost *:80>
    ServerName portal.lab.local
    Redirect permanent / https://portal.lab.local/
</VirtualHost>

<VirtualHost *:443>
    ServerName portal.lab.local
    DocumentRoot /var/www/portal.lab.local/html
    SSLEngine on
    SSLCertificateFile /etc/ssl/certs/lab.local.crt
    SSLCertificateKeyFile /etc/ssl/private/lab.local.key
    ErrorLog ${APACHE_LOG_DIR}/portal.lab.local_error.log
    CustomLog ${APACHE_LOG_DIR}/portal.lab.local_access.log combined
</VirtualHost>
```

### ជំហានទី ៦៖ បើក SSL Module, ដំណើរការ Virtual Hosts, ពិនិត្យ Syntax និងបើក Firewall

```bash
# 1. Enable SSL/rewrite modules and both virtual hosts
sudo a2enmod ssl rewrite headers
sudo a2ensite www.lab.local.conf portal.lab.local.conf
sudo a2dissite 000-default.conf

# 2. Validate Apache syntax (must output 'Syntax OK') and reload
sudo apache2ctl configtest
sudo systemctl reload apache2

# 3. Allow HTTP (80) & HTTPS (443) in UFW and verify listening ports
sudo ufw allow "Apache Full"
sudo ufw status
sudo ss -tulnp | grep -E ':80|:443'
```

### ជំហានទី ៧៖ សាកល្បង HTTP Redirect, HTTPS និងពិនិត្យ Logs នៅលើ Client & Server

> ប្រសិនបើមិនប្រើ BIND9 DNS Server ទេ សូមបន្ថែម `192.168.100.30 www.lab.local portal.lab.local` ក្នុង `/etc/hosts` (Linux) ឬ `C:\Windows\System32\drivers\etc\hosts` (Windows)។

```bash
# 1. Test HTTP -> HTTPS 301 Permanent Redirect from Client
curl -I http://www.lab.local

# 2. Test HTTPS content on both Virtual Hosts (-k allows self-signed cert)
curl -k https://www.lab.local
curl -k https://portal.lab.local

# 3. Inspect TLS handshake & SAN certificate details
echo | openssl s_client -connect 192.168.100.30:443 -servername www.lab.local 2>/dev/null | openssl x509 -noout -subject -dates

# 4. Inspect Apache2 Access & Error Logs on Server
sudo tail -n 15 /var/log/apache2/www.lab.local_access.log
sudo tail -n 15 /var/log/apache2/www.lab.local_error.log
```

## ៥. ការដោះស្រាយបញ្ហាទូទៅ (Common Troubleshooting Guide)

| រោគសញ្ញា / កំហុស (Error / Symptom) | មូលហេតុ (Possible Cause) | វិធីដោះស្រាយ (Resolution) |
| :--- | :--- | :--- |
| `Invalid command 'SSLEngine'` | មិនទាន់បានបើក `mod_ssl` ក្នុង Apache2 | រត់ `sudo a2enmod ssl` រួច `sudo systemctl restart apache2` |
| `403 Forbidden` | Permission របស់ `DocumentRoot` ខុស ឬគ្មានឯកសារ `index.html` | ពិនិត្យ `chown -R www-data:www-data` និង `chmod -R 755 /var/www/...` |
| ចូល `portal.lab.local` តែបង្ហាញទំព័រ `www` | មិនទាន់បាន Enable `portal.lab.local.conf` ឬខុស `ServerName` | រត់ `sudo a2ensite portal.lab.local.conf` និង `apache2ctl -S` ដើម្បីពិនិត្យ VHosts |
| Client មិនអាចភ្ជាប់ Port 80 / 443 បាន | UFW បិទ Port 443 (បើកតែ Apache ធម្មតា) ឬ DNS មិនបកប្រែឈ្មោះ | រត់ `sudo ufw allow "Apache Full"` និងពិនិត្យ `/etc/hosts` ឬ DNS |

## ៦. លំហាត់អនុវត្តបន្ថែម និងសំណួរត្រួតពិនិត្យ (Lab Tasks & Review Questions)

### ក. កិច្ចការអនុវត្តដែលនិស្សិតត្រូវបំពេញ និងថតអេក្រង់បញ្ជូន (Deliverable Tasks)

- [ ] **កិច្ចការទី ១ (Syntax & VHosts Check)៖** ថតអេក្រង់លទ្ធផល `sudo apache2ctl configtest` (`Syntax OK`) និង `sudo apache2ctl -S`។
- [ ] **កិច្ចការទី ២ (HTTP -> HTTPS Redirect)៖** បង្ហាញលទ្ធផល `curl -I http://www.lab.local` ដែលបញ្ជាក់ `301 Moved Permanently` ទៅកាន់ `https://`។
- [ ] **កិច្ចការទី ៣ (Dual Virtual Hosts in Browser)៖** ថតអេក្រង់ Browser បើក `https://www.lab.local` និង `https://portal.lab.local` បង្ហាញខ្លឹមសារខុសគ្នា និងព័ត៌មាន SSL Certificate។
- [ ] **កិច្ចការទី ៤ (Custom VHost Challenge)៖** បន្ថែម Virtual Host ទី ៣ ឈ្មោះ `docs.lab.local` ដោយបង្កើតទំព័រ HTML ផ្ទាល់ខ្លួន និងថតអេក្រង់ Access Log របស់វា។

### ខ. សំណួរត្រួតពិនិត្យការយល់ដឹង (Review Questions)

1. តើថតឯកសារ `/etc/apache2/sites-available/` និង `/etc/apache2/sites-enabled/` មានតួនាទីខុសគ្នាដូចម្តេច?
2. តើ Name-Based Virtual Hosting អនុញ្ញាតឱ្យ Web Server ធ្វើអ្វីបាន? តើ HTTP Header មួយណាដែល Apache ប្រើដើម្បីបែងចែក Virtual Host?
3. ហេតុអ្វីបានជាការបង្កើត Self-Signed SSL Certificate គួរបញ្ចូល Subject Alternative Name (SAN)?
4. តើពាក្យបញ្ជា `sudo ufw allow "Apache Full"` បើក TCP Ports លេខប៉ុន្មានខ្លះ?
5. តើភាពខុសគ្នារវាង Self-Signed SSL Certificate និង Certificate ចេញដោយ CA (ដូចជា Let's Encrypt) គឺជាអ្វី?

### តារាងទី ៣៖ លក្ខណៈវិនិច្ឆ័យវាយតម្លៃពិន្ទុលំហាត់ (Lab Evaluation Rubric)

| ល.រ | ផ្នែកវាយតម្លៃ (Criteria) | ពិន្ទុពេញ | ពិន្ទុទទួលបាន |
| :---: | :--- | :---: | :---: |
| ១ | ការកំណត់ Static IP តាម Netplan, តំឡើង Apache2 និងបង្កើត `DocumentRoot` | 20% | |
| ២ | ការបង្កើត SSL Certificate (OpenSSL + SAN) និង Virtual Hosts ទាំងពីរ | 35% | |
| ៣ | ការកំណត់ HTTP -> HTTPS 301 Redirect, UFW Firewall និងសាកល្បង Client | 25% | |
| ៤ | ការបង្កើត Virtual Host ទី ៣ (`docs.lab.local`), Logs និងឆ្លើយសំណួរ | 20% | |
| **សរុប** | **ពិន្ទុសរុប (Total Score)** | **100%** | |
