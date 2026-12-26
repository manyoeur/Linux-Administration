
# លំហាត់អនុវត្ត៖ ការតំឡើង Web Server (Nginx + Server Blocks + HTTPS) នៅលើ Ubuntu OS

> **Hands-On Lab:** Installing and Configuring Nginx Web Server with Name-Based Server Blocks & SSL/TLS (HTTPS) on Ubuntu Server 22.04 / 24.04 LTS

| ព័ត៌មានលំហាត់ (Lab Info) | ព័ត៌មានលម្អិត (Details) | ព័ត៌មាននិស្សិត (Student Info) | បំពេញព័ត៌មាន (Fill In) |
| :--- | :--- | :--- | :--- |
| **មុខវិជ្ជា (Course)** | Linux System Administration | **ឈ្មោះនិស្សិត / ក្រុម** | `________________________` |
| **ប្រព័ន្ធប្រតិបត្តិការ (OS)** | Ubuntu Server 22.04 / 24.04 LTS | **អត្តលេខ (Student ID)** | `________________________` |
| **សេវាកម្ម / រយៈពេល** | Nginx + SSL/TLS • ៩០ នាទី | **កាលបរិច្ឆេទ (Date)** | `________________________` |

## ១. គោលបំណងនៃលំហាត់ (Lab Objectives)

Nginx (អានថា Engine-X) គឺជាកម្មវិធី Web Server និង Reverse Proxy ដែលមានល្បឿនលឿន ប្រើប្រាស់ធនធានតិច និងផ្អែកលើស្ថាបត្យកម្ម Event-Driven។ បន្ទាប់ពីបញ្ចប់លំហាត់អនុវត្តនេះ និស្សិតនឹងអាច៖

- កំណត់ Static IP (`192.168.100.30/24`) និងតំឡើង `Nginx` នៅលើ Ubuntu Server 22.04 / 24.04 LTS។
- បង្កើត **Name-Based Server Blocks** ចំនួន ២ (`www.lab.local` និង `portal.lab.local`) លើអាសយដ្ឋាន IP តែមួយ ដោយកំណត់ `root` និង File Permissions ត្រឹមត្រូវ។
- បង្កើត **Self-Signed SSL/TLS Certificate** ដោយប្រើ `OpenSSL` (រួមមាន Subject Alternative Name — SAN) ដើម្បីបើកដំណើរការ **HTTPS (TCP Port 443)** ជាមួយ TLS 1.2 / 1.3។
- កំណត់ **HTTP-to-HTTPS Redirect (301)**, បង្កើត Symbolic Links (`ln -s`), ផ្ទៀងផ្ទាត់ Syntax ដោយ `nginx -t` និងបើក **UFW Nginx Full**។
- សាកល្បងការចូលមើលវេបសាយ ពិនិត្យ Certificate ដោយ `curl` / `openssl s_client` និងវិភាគ **Access / Error Logs**។

## ២. តម្រូវការប្រព័ន្ធ និងបរិស្ថានអនុវត្ត (Prerequisites & Lab Environment)

- **កម្មវិធី Virtualization៖** VMware Workstation Pro / Player ឬ Oracle VirtualBox។
- **ម៉ាស៊ីន Web Server (១ គ្រឿង)៖** Ubuntu Server 22.04 / 24.04 LTS (IP: `192.168.100.30/24`, មានសិទ្ធិ `sudo`)។
- **ម៉ាស៊ីន Client (១ គ្រឿង)៖** Ubuntu Desktop / Windows 10/11 (IP: `192.168.100.50/24`) ក្នុង LAN Segment ដូចគ្នា (`WEB-LAB-NET`)។
- **ការបកប្រែឈ្មោះ Domain៖** ភ្ជាប់ជាមួយ BIND9 DNS Server (`192.168.100.20`) ពីលំហាត់មុន ឬបន្ថែមក្នុងឯកសារ `/etc/hosts` លើម៉ាស៊ីន Client។

> [!IMPORTANT]
> ប្រសិនបើម៉ាស៊ីន Ubuntu នេះធ្លាប់បានតំឡើង Apache2 រួចហើយ សូមបិទវាជាមុនសិន (`sudo systemctl disable --now apache2`) ដើម្បីកុំឱ្យជាន់ Port 80/443។ សម្រាប់បរិស្ថាន Lab ផ្ទៃក្នុង (`lab.local`) យើងប្រើ Self-Signed SSL Certificate ដោយ OpenSSL (ចុច **Advanced → Accept the Risk** លើ Browser) រីឯ Domain សាធារណៈពិតប្រាកដប្រើ **Let's Encrypt (`certbot --nginx`)**។

## ៣. ដ្យាក្រាមបណ្តាញ និងតារាង Server Blocks (Network Diagram & Server Blocks)

រចនាសម្ព័ន្ធបណ្តាញនៃលំហាត់ Nginx Web Server ប្រើប្រាស់ Subnet `192.168.100.0/24`។ ម៉ាស៊ីន Server (`192.168.100.30`) បម្រើវេបសាយចំនួន ២ (`www.lab.local` និង `portal.lab.local`) តាមរយៈ Nginx Server Blocks ដោយបង្វែរសំណើ HTTP (Port 80) ទៅ HTTPS (Port 443) ដោយស្វ័យប្រវត្តិ។

<img width="975" height="556" alt="image" src="https://github.com/user-attachments/assets/69880983-0942-4913-ab46-04cca63cc6ca" />


### តារាងទី ១៖ តារាងអាសយដ្ឋាន IP របស់ឧបករណ៍ក្នុង Lab (IP Addressing Table)

| Hostname (FQDN) | Interface | IP Address / Mask | Gateway / DNS | តួនាទី (Role) |
| :--- | :--- | :--- | :--- | :--- |
| **www.lab.local** | `ens33` | `192.168.100.30/24` | GW `.1` / DNS `.20` | Nginx Web Server (80/443) |
| **ns1.lab.local** | `ens33` | `192.168.100.20/24` | GW `.1` | BIND9 DNS Server (Optional) |
| **client01.lab.local** | `ens33` | `192.168.100.50/24` | GW `.1` / DNS `.20` | Ubuntu / Windows Client |

### តារាងទី ២៖ ផែនការកំណត់ Nginx Server Blocks និង SSL/TLS (Server Blocks Plan)

| `server_name` | Web Root (`root`) | Config File (`sites-available`) | Ports & SSL |
| :--- | :--- | :--- | :--- |
| **www.lab.local** | `/var/www/www.lab.local/html` | `www.lab.local` | `80 -> 443` (HTTPS) |
| **portal.lab.local** | `/var/www/portal.lab.local/html` | `portal.lab.local` | `80 -> 443` (HTTPS) |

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

### ជំហានទី ២៖ ធ្វើបច្ចុប្បន្នភាពប្រព័ន្ធ និងតំឡើង Nginx Web Server

```bash
sudo apt update
sudo apt install nginx openssl curl -y
nginx -v
sudo systemctl enable --now nginx
sudo systemctl status nginx
```

### ជំហានទី ៣៖ បង្កើត Web Root និងទំព័រ HTML សម្រាប់ Server Blocks ទាំងពីរ

```bash
# 1. Create Web Root directories
sudo mkdir -p /var/www/www.lab.local/html
sudo mkdir -p /var/www/portal.lab.local/html

# 2. Create sample index.html for www.lab.local
sudo tee /var/www/www.lab.local/html/index.html > /dev/null << 'EOF'
<!DOCTYPE html>
<html><head><title>WWW - Nginx Lab</title></head>
<body><h1>Welcome to www.lab.local (Nginx + HTTPS)</h1></body></html>
EOF

# 3. Create sample index.html for portal.lab.local
sudo tee /var/www/portal.lab.local/html/index.html > /dev/null << 'EOF'
<!DOCTYPE html>
<html><head><title>Student Portal - Nginx</title></head>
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

### ជំហានទី ៥៖ កំណត់រចនាសម្ព័ន្ធ Nginx Server Blocks (HTTP -> HTTPS Redirect & SSL)

បង្កើត `/etc/nginx/sites-available/www.lab.local`៖

```nginx
server {
    listen 80;
    server_name www.lab.local;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    server_name www.lab.local;
    root /var/www/www.lab.local/html;
    index index.html;

    ssl_certificate     /etc/ssl/certs/lab.local.crt;
    ssl_certificate_key /etc/ssl/private/lab.local.key;
    ssl_protocols       TLSv1.2 TLSv1.3;

    access_log /var/log/nginx/www.lab.local_access.log;
    error_log  /var/log/nginx/www.lab.local_error.log;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

បង្កើត `/etc/nginx/sites-available/portal.lab.local`៖

```nginx
server {
    listen 80;
    server_name portal.lab.local;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    server_name portal.lab.local;
    root /var/www/portal.lab.local/html;
    index index.html;

    ssl_certificate     /etc/ssl/certs/lab.local.crt;
    ssl_certificate_key /etc/ssl/private/lab.local.key;
    ssl_protocols       TLSv1.2 TLSv1.3;

    access_log /var/log/nginx/portal.lab.local_access.log;
    error_log  /var/log/nginx/portal.lab.local_error.log;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

### ជំហានទី ៦៖ ដំណើរការ Server Blocks (Symlink), ពិនិត្យ Syntax និងបើក Firewall

```bash
# 1. Enable both Server Blocks via symbolic links and disable default site
sudo ln -s /etc/nginx/sites-available/www.lab.local /etc/nginx/sites-enabled/
sudo ln -s /etc/nginx/sites-available/portal.lab.local /etc/nginx/sites-enabled/
sudo rm -f /etc/nginx/sites-enabled/default

# 2. Validate Nginx syntax (must output 'syntax is ok' & 'test is successful')
sudo nginx -t
sudo systemctl reload nginx

# 3. Allow HTTP (80) & HTTPS (443) in UFW and verify listening ports
sudo ufw allow "Nginx Full"
sudo ufw status
sudo ss -tulnp | grep -E ':80|:443'
```

### ជំហានទី ៧៖ សាកល្បង HTTP Redirect, HTTPS និងពិនិត្យ Logs នៅលើ Client & Server

> ប្រសិនបើមិនប្រើ BIND9 DNS Server ទេ សូមបន្ថែម `192.168.100.30 www.lab.local portal.lab.local` ក្នុង `/etc/hosts` (Linux) ឬ `C:\Windows\System32\drivers\etc\hosts` (Windows)។

```bash
# 1. Test HTTP -> HTTPS 301 Permanent Redirect & Server header from Client
curl -I http://www.lab.local

# 2. Test HTTPS content on both Server Blocks (-k allows self-signed cert)
curl -k https://www.lab.local
curl -k https://portal.lab.local

# 3. Inspect TLS handshake & SAN certificate details
echo | openssl s_client -connect 192.168.100.30:443 -servername www.lab.local 2>/dev/null | openssl x509 -noout -subject -dates

# 4. Inspect Nginx Access & Error Logs on Server
sudo tail -n 15 /var/log/nginx/www.lab.local_access.log
sudo tail -n 15 /var/log/nginx/www.lab.local_error.log
```

## ៥. ការដោះស្រាយបញ្ហាទូទៅ (Common Troubleshooting Guide)

| រោគសញ្ញា / កំហុស (Error / Symptom) | មូលហេតុ (Possible Cause) | វិធីដោះស្រាយ (Resolution) |
| :--- | :--- | :--- |
| `bind() to 0.0.0.0:80 failed` | មានសេវាកម្មផ្សេង (ដូចជា Apache2) កំពុងប្រើ Port 80 | ពិនិត្យ `sudo ss -tulnp \| grep :80` រួចបិទ `sudo systemctl disable --now apache2` |
| `cannot load certificate` | ខុសទីតាំងឯកសារ `.crt` / `.key` ឬខុស Permission | រត់ `sudo nginx -t` ដើម្បីមើលបន្ទាត់ខុស និងពិនិត្យ `/etc/ssl/` |
| `403 Forbidden` / `404 Not Found` | ខុសទីតាំង `root` ឬ Permission របស់ `/var/www/...` ឬគ្មាន `index.html` | ពិនិត្យ `chown -R www-data:www-data` និង `chmod -R 755 /var/www/...` |
| ចូល `portal.lab.local` តែបង្ហាញទំព័រ `www` | ភ្លេចបង្កើត Symlink ក្នុង `sites-enabled` ឬខុស `server_name` | ពិនិត្យ `ls -la /etc/nginx/sites-enabled/` និង `sudo nginx -T \| grep server_name` |
| Client មិនអាចភ្ជាប់ Port 80 / 443 បាន | UFW បិទ Port 443 (បើកតែ Nginx HTTP) ឬ DNS មិនបកប្រែឈ្មោះ | រត់ `sudo ufw allow "Nginx Full"` និងពិនិត្យ `/etc/hosts` ឬ DNS |

## ៦. លំហាត់អនុវត្តបន្ថែម និងសំណួរត្រួតពិនិត្យ (Lab Tasks & Review Questions)

### ក. កិច្ចការអនុវត្តដែលនិស្សិតត្រូវបំពេញ និងថតអេក្រង់បញ្ជូន (Deliverable Tasks)

- [ ] **កិច្ចការទី ១ (Syntax & Symlinks Check)៖** ថតអេក្រង់លទ្ធផល `sudo nginx -t` (`syntax is ok`) និង `ls -la /etc/nginx/sites-enabled/`។
- [ ] **កិច្ចការទី ២ (HTTP -> HTTPS Redirect)៖** បង្ហាញលទ្ធផល `curl -I http://www.lab.local` ដែលបញ្ជាក់ `301 Moved Permanently` និង Header `Server: nginx`។
- [ ] **កិច្ចការទី ៣ (Dual Server Blocks in Browser)៖** ថតអេក្រង់ Browser បើក `https://www.lab.local` និង `https://portal.lab.local` បង្ហាញខ្លឹមសារខុសគ្នា និងព័ត៌មាន SSL Certificate។
- [ ] **កិច្ចការទី ៤ (Custom Server Block Challenge)៖** បន្ថែម Server Block ទី ៣ ឈ្មោះ `docs.lab.local` ដោយបង្កើតទំព័រ HTML ផ្ទាល់ខ្លួន និងថតអេក្រង់ Access Log របស់វា។

### ខ. សំណួរត្រួតពិនិត្យការយល់ដឹង (Review Questions)

1. តើការបើកដំណើរការ Server Block ក្នុង Nginx (`ln -s`) ខុសពីការបើក Virtual Host ក្នុង Apache2 (`a2ensite`) ដូចម្តេច?
2. តើ Directives `server_name`, `root` និង `return 301 https://$host$request_uri;` ក្នុង Nginx មានតួនាទីអ្វីខ្លះ?
3. ហេតុអ្វីបានជាអ្នកគ្រប់គ្រងប្រព័ន្ធគួររត់ពាក្យបញ្ជា `sudo nginx -t` មុនពេលប្រើ `sudo systemctl reload nginx`?
4. តើពាក្យបញ្ជា `sudo ufw allow "Nginx Full"` បើក TCP Ports លេខប៉ុន្មានខ្លះ?
5. តើ Nginx មានចំណុចខ្លាំងអ្វីខ្លះបើធៀបនឹង Apache2 (ឧ. Event-Driven Architecture, Reverse Proxy, ការប្រើ RAM)?

### តារាងទី ៣៖ លក្ខណៈវិនិច្ឆ័យវាយតម្លៃពិន្ទុលំហាត់ (Lab Evaluation Rubric)

| ល.រ | ផ្នែកវាយតម្លៃ (Criteria) | ពិន្ទុពេញ | ពិន្ទុទទួលបាន |
| :---: | :--- | :---: | :---: |
| ១ | ការកំណត់ Static IP តាម Netplan, តំឡើង Nginx និងបង្កើត Web Root | 20% | |
| ២ | ការបង្កើត SSL Certificate (OpenSSL + SAN) និង Server Blocks ទាំងពីរ | 35% | |
| ៣ | ការកំណត់ HTTP -> HTTPS 301 Redirect, Symlinks, UFW និងសាកល្បង Client | 25% | |
| ៤ | ការបង្កើត Server Block ទី ៣ (`docs.lab.local`), Logs និងឆ្លើយសំណួរ | 20% | |
| **សរុប** | **ពិន្ទុសរុប (Total Score)** | **100%** | |
