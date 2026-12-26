
# មគ្គុទ្ទេសក៍ពាក្យបញ្ជាមូលដ្ឋាន Linux Command Line (Basic Linux Command Line Reference Guide)

> ឯកសារយោងពាក្យបញ្ជា Linux សំខាន់ៗដែលនិយមប្រើប្រាស់ញឹកញាប់សម្រាប់អ្នកគ្រប់គ្រងប្រព័ន្ធ (System Administrators) និងនិស្សិតលើ Ubuntu / Debian OS ដោយរៀបចំតាមលំដាប់ពីកម្រិតមូលដ្ឋាន ការគ្រប់គ្រង File & Directory រហូតដល់ Networking, Services និង Power Management។

## មាតិកា (Table of Contents)

1. ព័ត៌មានប្រព័ន្ធ និង Hostname (System Information & Hostname)
2. ការរុករក File & Directory (File & Directory Navigation)
3. ការគ្រប់គ្រង និងកែច្នៃ File (File Management & Manipulation)
4. ការមើល កែសម្រួល និងស្វែងរកក្នុង File (Viewing, Editing & Searching Files)
5. សិទ្ធិប្រើប្រាស់ និងម្ចាស់កម្មសិទ្ធិ (File Permissions & Ownership)
6. ការគ្រប់គ្រង User & Group (User & Group Management)
7. ការគ្រប់គ្រងកញ្ចប់កម្មវិធី APT (Package Management — Ubuntu / Debian)
8. ការគ្រប់គ្រង Process, Service និង Logs (Process, Service & Log Management)
9. ការត្រួតពិនិត្យ Disk, Memory និង Storage (Disk, Memory & Storage Monitoring)
10. ការបង្ហាប់ និងពន្លា File (Archiving & Compression)
11. ពាក្យបញ្ជាបណ្តាញ និង Firewall (Networking & Firewall Commands)
12. ការបិទ និងចាប់ផ្តើមប្រព័ន្ធឡើងវិញ (System Power Management — Shutdown & Reboot)
13. ផ្លូវកាត់ Terminal និងពាក្យបញ្ជាជំនួយ (Terminal Shortcuts & Help Commands)

---

## ១. ព័ត៌មានប្រព័ន្ធ និង Hostname (System Information & Hostname)

ពាក្យបញ្ជាសម្រាប់ពិនិត្យព័ត៌មានប្រព័ន្ធប្រតិបត្តិការ (OS), កំណែ Kernel, រយៈពេលដំណើរការប្រព័ន្ធ (Uptime) និងការកំណត់ឈ្មោះម៉ាស៊ីន (`Hostname`)។

| ពាក្យបញ្ជា (Command) | ការពន្យល់លម្អិត (Description) |
| :--- | :--- |
| `uname -a` | បង្ហាញឈ្មោះ Kernel, កំណែ Kernel (Kernel Version) និងស្ថាបត្យកម្មម៉ាស៊ីន (Architecture ដូចជា `x86_64`)។ |
| `lsb_release -a` | បង្ហាញព័ត៌មានលម្អិតនៃកំណែ Ubuntu / Debian Distribution (ឬអាចប្រើ `cat /etc/os-release`)។ |
| `uptime` | បង្ហាញរយៈពេលដែលម៉ាស៊ីនបានបើកដំណើរការ ចំនួន User ដែលកំពុង Login និង Load Average របស់ CPU។ |
| `whoami` | បង្ហាញឈ្មោះគណនី (Username) ដែលកំពុងប្រើប្រាស់ Terminal បច្ចុប្បន្ន។ |
| `id` | បង្ហាញលេខសម្គាល់ User ID (`UID`), Group ID (`GID`) និងបញ្ជី Groups ដែល User ជាសមាជិក។ |
| `hostname` | បង្ហាញឈ្មោះ Hostname បច្ចុប្បន្នរបស់ប្រព័ន្ធ។ |
| `hostnamectl` | បង្ហាញ ឬកំណត់ Hostname និង Metadata របស់ OS តាមរយៈ `systemd`។ |

### របៀបប្តូរឈ្មោះ Hostname របស់ប្រព័ន្ធ

**វិធីទំនើប (ណែនាំឱ្យប្រើ — តាមរយៈ `systemd`)៖**

```bash
sudo hostnamectl set-hostname new-hostname
```

**វិធីដោយដៃ (កែសម្រួលឯកសារ `/etc/hostname` ផ្ទាល់)៖**

```bash
sudo nano /etc/hostname
# រក្សាទុកឯកសារ (Ctrl+O, Enter, Ctrl+X) រួច Reboot ដើម្បីឱ្យឈ្មោះថ្មីមានប្រសិទ្ធភាព
sudo reboot
```

---

## ២. ការរុករក File & Directory (File & Directory Navigation)

ពាក្យបញ្ជាស្នូលសម្រាប់ផ្លាស់ទីឆ្លងកាត់ Linux Filesystem និងបង្កើត ឬលុប Directory (ថតឯកសារ)។

### `pwd` — Print Working Directory
បង្ហាញទីតាំងផ្លូវពេញលេញ (Full Absolute Path) នៃ Directory ដែលអ្នកកំពុងស្ថិតនៅបច្ចុប្បន្ន។

```bash
pwd
```

&lt;img width=&quot;802&quot; height=&quot;137&quot; alt=&quot;image&quot; src=&quot;https://github.com/user-attachments/assets/4154d060-7b46-4d36-b5b4-a4f2dec25799&quot; /&gt;

### `ls` — List Directory Contents
បង្ហាញបញ្ជី Files និង Directories ដែលមាននៅក្នុងថតបច្ចុប្បន្ន។

```bash
ls           # បង្ហាញបញ្ជីឈ្មោះ File/Directory ធម្មតា
ls -l        # បង្ហាញលម្អិត (Permissions, Owner, Group, ទំហំ និងកាលបរិច្ឆេទ)
ls -la       # បង្ហាញលម្អិត រួមទាំង Hidden Files (ឯកសារដែលផ្តើមដោយសញ្ញា .)
ls -lh       # បង្ហាញទំហំ File ងាយស្រួលអាន (Human-Readable: KB, MB, GB)
```

&lt;img width=&quot;905&quot; height=&quot;94&quot; alt=&quot;image&quot; src=&quot;https://github.com/user-attachments/assets/be886710-208c-4644-b2d3-45c382aa7a92&quot; /&gt;

### `cd` — Change Directory
ផ្លាស់ប្តូរទីតាំងទៅកាន់ Directory ផ្សេងទៀត។

```bash
cd /var/log  # ចូលទៅកាន់ទីតាំងជាក់លាក់តាម Absolute Path
cd ..        # ថយក្រោយ ១ កម្រិតទៅ Parent Directory
cd ~         # ត្រឡប់ទៅ Home Directory របស់ User បច្ចុប្បន្ន
cd -         # ត្រឡប់ទៅ Directory មុននេះភ្លាមៗ (Previous Directory)
```

&lt;img width=&quot;840&quot; height=&quot;59&quot; alt=&quot;image&quot; src=&quot;https://github.com/user-attachments/assets/dacced5e-b6da-4674-aad6-58a114944dec&quot; /&gt;

### `mkdir` — Make Directory
បង្កើត Directory ថ្មី (ប្រើ option `-p` ដើម្បីបង្កើត Parent Directories ជាច្រើនជាន់ក្នុងពេលតែមួយ)។

```bash
mkdir projects
mkdir -p lab/web/html
```

&lt;img width=&quot;843&quot; height=&quot;107&quot; alt=&quot;image&quot; src=&quot;https://github.com/user-attachments/assets/3b32f7f9-4cc1-47db-9da9-6138a5c2c485&quot; /&gt;

### `rmdir` — Remove Empty Directory
លុប Directory **ទទេ** (ដែលគ្មាន File ឬ Sub-directory នៅខាងក្នុង)។

```bash
rmdir old_folder
```

&lt;img width=&quot;816&quot; height=&quot;79&quot; alt=&quot;image&quot; src=&quot;https://github.com/user-attachments/assets/de0e6675-56a2-47e5-8edf-d4d64a4fde55&quot; /&gt;

---

## ៣. ការគ្រប់គ្រង និងកែច្នៃ File (File Management & Manipulation)

ពាក្យបញ្ជាសម្រាប់បង្កើត ចម្លង ផ្លាស់ទី ប្តូរឈ្មោះ បង្កើត Symbolic Link និងលុប Files ឬ Directories។

```bash
# បង្កើត File ទទេថ្មី (ឬធ្វើបច្ចុប្បន្នភាព Timestamp ប្រសិនបើ File មានរួចហើយ)
touch notes.txt

# ចម្លង (Copy) File ឬចម្លង Directory ទាំងមូលដោយប្រើ -r (Recursive)
cp source.txt destination.txt
cp -r folder1/ folder2/

# ប្តូរឈ្មោះ (Rename) ឬផ្លាស់ទី (Move) File/Directory
mv oldname.txt newname.txt
mv report.txt /tmp/

# លុប File ឬលុប Directory ដែលមានទិន្នន័យ (-r = recursive, -f = force មិនសួរបញ្ជាក់)
rm notes.txt
rm -rf old_project/

# បង្កើត Symbolic Link (Shortcut) ភ្ជាប់ទៅ File ឬ Directory ដើម
sudo ln -s /etc/nginx/sites-available/site.conf /etc/nginx/sites-enabled/
```

> [!CAUTION]
> សូមផ្ទៀងផ្ទាត់ Path ឱ្យបានច្បាស់លាស់មុនពេលប្រើ `rm -rf` ពីព្រោះការលុបតាម Linux CLI នឹងលុបចេញជាអចិន្ត្រៃយ៍ដោយ **មិន** ឆ្លងកាត់ Trash / Recycle Bin ឡើយ។

---

## ៤. ការមើល កែសម្រួល និងស្វែងរកក្នុង File (Viewing, Editing & Searching Files)

ពាក្យបញ្ជាសម្រាប់អានខ្លឹមសារឯកសារ តាមដាន Log ផ្ទាល់ (Real-time) កែសម្រួលឯកសារ Configuration និងស្វែងរកពាក្យ ឬឯកសារក្នុងប្រព័ន្ធ។

| ពាក្យបញ្ជា (Command) | ឧទាហរណ៍ (Example) | ការពន្យល់លម្អិត (Description) |
| :--- | :--- | :--- |
| `cat` | `cat /etc/hosts` | បង្ហាញខ្លឹមសារទាំងស្រុងនៃ File ខ្នាតតូចលើអេក្រង់ Terminal។ |
| `less` | `less /var/log/syslog` | អាន File ទំហំធំម្តងមួយទំព័រ (ចុច `q` ដើម្បីចេញ, ចុច `/` ដើម្បីស្វែងរកពាក្យ)។ |
| `head` | `head -n 20 file.txt` | បង្ហាញ ២០ បន្ទាត់ដំបូងនៃ File។ |
| `tail` | `tail -f /var/log/syslog` | បង្ហាញបន្ទាត់ចុងក្រោយ និងតាមដានការបន្ថែម Log ថ្មីៗផ្ទាល់ (`-f` = follow)។ |
| `nano` | `sudo nano /etc/hosts` | កម្មវិធីកែសម្រួលអត្ថបទងាយប្រើក្នុង Terminal (`Ctrl+O` រក្សាទុក, `Ctrl+X` ចាកចេញ)។ |
| `grep` | `grep -i "error" app.log` | ស្វែងរកពាក្យ ឬ Pattern ក្នុង File (`-i` មិនប្រកាន់អក្សរធំ/តូច, `-r` រកក្នុងគ្រប់ Folder)។ |
| `find` | `find /etc -name "*.conf"` | ស្វែងរក File ឬ Directory តាមឈ្មោះ ទំហំ ឬប្រភេទឯកសារ។ |
| `wc` | `wc -l /etc/passwd` | រាប់ចំនួនបន្ទាត់ (`-l`), ចំនួនពាក្យ (`-w`), ឬចំនួនតួអក្សរ (`-c`) ក្នុង File។ |

---

## ៥. សិទ្ធិប្រើប្រាស់ និងម្ចាស់កម្មសិទ្ធិ (File Permissions & Ownership)

Linux គ្រប់គ្រងសិទ្ធិចូលប្រើដោយប្រើ **Read (`r = 4`)**, **Write (`w = 2`)** និង **Execute (`x = 1`)** សម្រាប់ក្រុម ៣ គឺ **User/Owner (`u`)**, **Group (`g`)** និង **Others (`o`)**។

```bash
# កំណត់ Permissions តាមទម្រង់លេខ (Octal / Numeric Mode)
chmod 755 script.sh          # rwxr-xr-x (ម្ចាស់មានសិទ្ធិពេញ, Group/Others អាន និងដំណើរការបាន)
chmod 644 index.html         # rw-r--r-- (ម្ចាស់អាន/កែបាន, Group/Others អានបានតែប៉ុណ្ណោះ)
chmod 600 private.key        # rw------- (មានតែម្ចាស់ម្នាក់គត់អាន/កែបាន — ចាំបាច់សម្រាប់ SSH/SSL Keys)

# កំណត់ Permissions តាមទម្រង់និមិត្តសញ្ញា (Symbolic Mode)
chmod +x deploy.sh           # បន្ថែមសិទ្ធិ Execute ដើម្បីអាចដំណើរការ Script បាន

# ប្តូរម្ចាស់កម្មសិទ្ធិ (Owner) និង Group (-R អនុវត្តលើគ្រប់ File/Sub-folder ខាងក្នុង)
sudo chown www-data:www-data /var/www/html/index.html
sudo chown -R www-data:www-data /var/www/html/
```

---

## ៦. ការគ្រប់គ្រង User & Group (User & Group Management)

ពាក្យបញ្ជាសម្រាប់បង្កើតគណនីអ្នកប្រើប្រាស់ ប្តូរពាក្យសម្ងាត់ (Password) បន្ថែមសិទ្ធិ `sudo` និងគ្រប់គ្រង Groups។

```bash
# បង្កើត User ថ្មីជាទម្រង់សួរឆ្លើយងាយស្រួល (ណែនាំលើ Ubuntu/Debian)
sudo adduser student01

# កំណត់ ឬប្តូរពាក្យសម្ងាត់ (Password) របស់ User
sudo passwd student01

# បន្ថែម User ទៅក្នុង Group បន្ថែម ដោយមិនលុប Group ចាស់ចោល (-aG = append Group)
sudo usermod -aG sudo student01

# ប្តូរទៅប្រើប្រាស់គណនី User ផ្សេង ឬចូលជា Root Shell
su - student01
sudo -i                      # បើក Interactive Root Shell

# លុប User រួមទាំង Home Directory របស់គាត់
sudo deluser --remove-home student01

# ពិនិត្យមើល Groups ទាំងអស់ដែល User ជាសមាជិក
groups student01
```

---

## ៧. ការគ្រប់គ្រងកញ្ចប់កម្មវិធី APT (Package Management — Ubuntu / Debian)

ពាក្យបញ្ជាសម្រាប់ធ្វើបច្ចុប្បន្នភាពប្រព័ន្ធ ស្វែងរក តំឡើង និងលុបកញ្ចប់កម្មវិធី (Packages) ពី Repository។

```bash
# ធ្វើបច្ចុប្បន្នភាពបញ្ជី Package (Repository Index) និងដំឡើងកំណែកម្មវិធីទាំងអស់
sudo apt update && sudo apt upgrade -y

# ស្វែងរកកញ្ចប់កម្មវិធីក្នុង Repository
apt search nginx

# តំឡើងកញ្ចប់កម្មវិធីមួយ ឬច្រើនក្នុងពេលតែមួយ
sudo apt install curl vim htop -y

# លុបកម្មវិធី (remove រក្សាទុក Config Files, ចំណែក purge លុបទាំង Config Files ចោល)
sudo apt remove apache2
sudo apt purge apache2

# សម្អាតកញ្ចប់ Dependencies ដែលលែងប្រើប្រាស់ដើម្បីសន្សំទំហំ Disk
sudo apt autoremove -y
```

---

## ៨. ការគ្រប់គ្រង Process, Service និង Logs (Process, Service & Log Management)

ពាក្យបញ្ជាសម្រាប់តាមដានកម្មវិធីដែលកំពុងដំណើរការ (Processes), បញ្ជាសេវាកម្ម `systemd` និងពិនិត្យ System Logs។

### ការគ្រប់គ្រង Processes

```bash
ps aux                       # បង្ហាញបញ្ជី Processes ទាំងអស់ដែលកំពុងដំណើរការក្នុងប្រព័ន្ធ
ps aux | grep nginx          # ស្វែងរក Process ជាក់លាក់តាមឈ្មោះ (ឧ. nginx)
top                          # តាមដាន CPU/RAM និង Processes ផ្ទាល់ (ចុច q ដើម្បីចេញ)
htop                         # កម្មវិធីតាមដាន Process មានពណ៌ និងងាយប្រើជាង top (តំឡើងតាម apt)
kill 1234                    # បញ្ឈប់ Process ដែលមាន PID 1234 ដោយសន្តិវិធី (SIGTERM)
kill -9 1234                 # បង្ខំបិទ Process ដែលគាំងភ្លាមៗ (SIGKILL)
```

### ការគ្រប់គ្រង Services (`systemd`) និង Logs (`journalctl`)

```bash
sudo systemctl status nginx          # ពិនិត្យស្ថានភាព Service (Active / Inactive / Failed)
sudo systemctl start nginx           # ចាប់ផ្តើមដំណើរការ Service
sudo systemctl stop nginx            # បញ្ឈប់ដំណើរការ Service
sudo systemctl restart nginx         # បិទ និងបើក Service ឡើងវិញទាំងស្រុង
sudo systemctl reload nginx          # ផ្ទុក Configuration ថ្មីដោយមិនកាត់ផ្តាច់ការតភ្ជាប់
sudo systemctl enable --now nginx    # បើកដំណើរការភ្លាមៗ និងកំណត់ឱ្យរត់ស្វ័យប្រវត្តិពេល Boot
sudo systemctl disable --now nginx   # បិទភ្លាមៗ និងផ្តាច់ការរត់ស្វ័យប្រវត្តិពេល Boot

# ពិនិត្យ Logs របស់ Service តាមរយៈ journalctl
sudo journalctl -u nginx -n 30       # បង្ហាញ Log ៣០ បន្ទាត់ចុងក្រោយរបស់ nginx
sudo journalctl -u nginx -f          # តាមដាន Log របស់ nginx ផ្ទាល់ (Real-time)
```

---

## ៩. ការត្រួតពិនិត្យ Disk, Memory និង Storage (Disk, Memory & Storage Monitoring)

ពាក្យបញ្ជាសម្រាប់ពិនិត្យទំហំ Disk ទំនេរ ទំហំ Directory ការប្រើប្រាស់ RAM/Swap និងបញ្ជី Hard Disk / Partitions។

```bash
df -h                        # ពិនិត្យទំហំ Disk ប្រើប្រាស់ និងទំនេររបស់ Filesystems ទាំងអស់ (-h ងាយអាន)
du -sh /var/log/*            # សង្ខេបទំហំនៃ File/Directory នីមួយៗក្នុង /var/log
free -h                      # ពិនិត្យការប្រើប្រាស់ RAM និង Swap Memory
lsblk                        # បង្ហាញបញ្ជី Block Devices (Disks, Partitions និង Mount Points)
```

---

## ១០. ការបង្ហាប់ និងពន្លា File (Archiving & Compression)

ពាក្យបញ្ជាសម្រាប់វេចខ្ចប់ (Archive), បង្ហាប់ (Compress) និងពន្លា (Extract) ឯកសារ `.tar.gz` និង `.zip`។

```bash
# បង្កើតឯកសារបង្ហាប់ .tar.gz (-c បង្កើត, -z ប្រើ gzip, -v បង្ហាញដំណើរការ, -f ឈ្មោះឯកសារ)
tar -czvf backup.tar.gz /var/www/html/

# ពន្លាឯកសារ .tar.gz (-x ពន្លា)
tar -xzvf backup.tar.gz

# បង្ហាប់ និងពន្លាឯកសារ .zip (តំឡើង zip/unzip តាម apt ប្រសិនបើមិនទាន់មាន)
zip -r project.zip project_folder/
unzip project.zip
```

---

## ១១. ពាក្យបញ្ជាបណ្តាញ និង Firewall (Networking & Firewall Commands)

ពាក្យបញ្ជាសម្រាប់កំណត់ Network Interfaces, ពិនិត្យ IP Address និង Routing Table, ធ្វើតេស្តការតភ្ជាប់ និងគ្រប់គ្រង Firewall។

### IP Addresses, Interfaces និង Routing (`iproute2` — ស្តង់ដារទំនើប)

| ពាក្យបញ្ជា (Command) | ការពន្យល់លម្អិត (Description) |
| :--- | :--- |
| `ip addr show` (ឬ `ip a`) | បង្ហាញ Network Interfaces ទាំងអស់ រួមមាន IP Address, Subnet Mask និង MAC Address។ |
| `sudo ip addr add 192.168.100.50/24 dev ens33` | កំណត់ IP Address បណ្តោះអាសន្នឱ្យ Interface ជាក់លាក់ (ឧ. `ens33`)។ |
| `sudo ip link set ens33 up` / `down` | បើក (`up`) ឬបិទ (`down`) Network Interface។ |
| `ip route show` (ឬ `ip r`) | បង្ហាញ IP Routing Table របស់ Kernel និង Default Gateway។ |
| `nmcli` | ឧបករណ៍ CLI របស់ NetworkManager សម្រាប់ពិនិត្យ និងគ្រប់គ្រង Network Connections។ |

### ពាក្យបញ្ជាបណ្តាញជំនាន់ចាស់ (Legacy Commands — `net-tools`)

- `ifconfig`៖ ពាក្យបញ្ជាជំនាន់ចាស់ (Interface Configuration) សម្រាប់បង្ហាញ និងកំណត់ IP Address ឬបើក/បិទ Interface។
- `route -n`៖ ពាក្យបញ្ជាជំនាន់ចាស់សម្រាប់មើល ឬកែប្រែ IP Routing Table។
- `iwconfig`៖ ប្រើជាពិសេសសម្រាប់ Wireless Network Interfaces (ពិនិត្យ SSID, Frequency និង Signal Strength)។

### ការធ្វើតេស្តបណ្តាញ, Remote Access និង Firewall (UFW)

```bash
# តេស្តការតភ្ជាប់ទៅកាន់ Host ឬ IP (ផ្ញើ ៤ កញ្ចប់ ICMP Packets)
ping -c 4 8.8.8.8

# ពិនិត្យ TCP/UDP Ports ដែលកំពុងបើកស្តាប់ (Listening) និង Process ដែលកំពុងប្រើវា
sudo ss -tulnp

# តេស្តការបកប្រែឈ្មោះ Domain (DNS Lookup)
dig google.com +short
nslookup google.com

# តេស្ត HTTP/HTTPS Header ឬទាញយក File ពី Internet
curl -I https://example.com
wget https://example.com/file.tar.gz

# ភ្ជាប់ចូលគ្រប់គ្រង Linux Server ពីចម្ងាយតាម SSH ឬផ្ទេរ File ដោយសុវត្ថិភាពតាម SCP
ssh user@192.168.100.30
scp localfile.txt user@192.168.100.30:/home/user/

# គ្រប់គ្រង Ubuntu Firewall (UFW — Uncomplicated Firewall)
sudo ufw status
sudo ufw allow 22/tcp
sudo ufw allow "Nginx Full"
sudo ufw enable
```

---

## ១២. ការបិទ និងចាប់ផ្តើមប្រព័ន្ធឡើងវិញ (System Power Management — Shutdown & Reboot)

ពាក្យបញ្ជាសម្រាប់បិទម៉ាស៊ីនភ្លាមៗ កំណត់ម៉ោងបិទម៉ាស៊ីនសម្រាប់ការថែទាំ (Maintenance) និងចាប់ផ្តើមប្រព័ន្ធឡើងវិញ។

### ការបិទប្រព័ន្ធ (Shutdown & Power Off)

```bash
# បិទប្រព័ន្ធភ្លាមៗ
sudo shutdown now
sudo poweroff
sudo systemctl poweroff      # វិធីទំនើបតាមរយៈ systemd

# បញ្ឈប់ដំណើរការ CPU (Halt — អាចមិនកាត់ផ្តាច់ភ្លើងលើ Hardware ខ្លះ)
sudo halt

# វិធីជំនាន់ចាស់ (Legacy SysV init)
sudo init 0
```

### ការកំណត់កាលវិភាគបិទប្រព័ន្ធ (Scheduled Shutdown)

```bash
# បិទប្រព័ន្ធបន្ទាប់ពី ១ នាទី ឬ ១០ នាទីទៀត
sudo shutdown +1
sudo shutdown +10

# បិទប្រព័ន្ធក្នុង ១០ នាទីទៀត ដោយផ្ញើសារជូនដំណឹង (Broadcast Warning) ទៅ Users ទាំងអស់
sudo shutdown +10 "System going down for maintenance in 10 minutes."

# បិទប្រព័ន្ធតាមម៉ោងជាក់លាក់ (ទម្រង់ ២៤ ម៉ោង ឧ. 10:30 PM ឬ 11:30 PM)
sudo shutdown 22:30
sudo shutdown 23:30

# បោះបង់ (Cancel) កាលវិភាគ Shutdown ឬ Reboot ដែលបានកំណត់ទុក
sudo shutdown -c
```

### ការចាប់ផ្តើមប្រព័ន្ធឡើងវិញ (Reboot System)

```bash
# ចាប់ផ្តើមប្រព័ន្ធឡើងវិញភ្លាមៗ
sudo reboot
sudo systemctl reboot        # វិធីទំនើបតាមរយៈ systemd
sudo shutdown -r now
sudo init 6                  # វិធីជំនាន់ចាស់ (Legacy SysV init)

# កំណត់កាលវិភាគ Reboot (ឧ. ៥ នាទីទៀត)
sudo shutdown -r +5

# បោះបង់កាលវិភាគ Reboot
sudo shutdown -c
```

---

## ១៣. ផ្លូវកាត់ Terminal និងពាក្យបញ្ជាជំនួយ (Terminal Shortcuts & Help Commands)

| ផ្លូវកាត់ / ពាក្យបញ្ជា (Shortcut / Command) | មុខងារ (Function) |
| :--- | :--- |
| `Tab` | បំពេញឈ្មោះពាក្យបញ្ជា File ឬ Directory ដោយស្វ័យប្រវត្តិ (Auto-complete)។ |
| `Ctrl + C` | បញ្ឈប់ ឬបោះបង់ពាក្យបញ្ជាដែលកំពុងដំណើរការភ្លាមៗ។ |
| `Ctrl + L` (ឬ `clear`) | សម្អាតអេក្រង់ Terminal ឱ្យស្រឡះ។ |
| `Ctrl + R` | ស្វែងរកពាក្យបញ្ជាដែលធ្លាប់វាយពីមុនក្នុង History (Reverse Search)។ |
| `history` | បង្ហាញបញ្ជីពាក្យបញ្ជាទាំងអស់ដែលបានវាយប្រើកន្លងមក។ |
| `man <command>` | បើកសៀវភៅណែនាំផ្លូវការ (Manual Page ឧ. `man ip`, ចុច `q` ដើម្បីចេញ)។ |
| `<command> --help` | បង្ហាញការណែនាំសង្ខេប និង Options ទាំងអស់នៃពាក្យបញ្ជានោះ។ |
