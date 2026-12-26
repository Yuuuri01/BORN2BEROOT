*This project has been created as part of the 42 curriculum by hamossai.*

# Born2beRoot

## Description

Born2beRoot is a system administration project. The goal is to create a virtual machine and configure a secure server with no graphical interface. It covers virtualization, partitioning, encryption, users and groups, `sudo`, SSH, a firewall and task scheduling.

## Instructions

1. Open VirtualBox and start the `NO_ESCAPE` virtual machine.
2. Enter the disk encryption passphrase.
3. Log in as `hamossai`.
4. To connect over SSH from the host (VirtualBox NAT forwards host port 2222 to guest port 4242):

```bash
ssh hamossai@localhost -p 2222
```

The repository contains `signature.txt`, the SHA-1 signature of the virtual disk. The disk itself is not in the repository. To compare the signature:

```bash
sha1sum NO_ESCAPE.vdi
```

Useful checks inside the VM:

```bash
lsblk                                # partitions
sudo ufw status                      # firewall rules
sudo systemctl status ssh            # SSH service
sudo aa-status                       # AppArmor
sudo chage -l hamossai               # password expiry
sudo crontab -u root -l              # scheduled tasks
```

## Project description

### Operating system: Debian

| | Pros | Cons |
|---|---|---|
| **Debian** | Stable, community-driven, large package base, easy for beginners | Packages are often older |
| **Rocky Linux** | Compatible with RHEL, long support, common in enterprises | Harder to set up, smaller community |

I chose Debian because it is stable, well documented and recommended for a first system administration project.

### Design choices

**Partitioning:** `/boot` is left unencrypted so the system can start. The other volumes are LVM logical volumes inside a LUKS encrypted partition.

```mermaid
flowchart TD
    D[Virtual disk] --> B["/boot"]
    D --> L[LUKS encrypted partition]
    L --> V[LVM volume group]
    V --> R["/"]
    V --> S[swap]
    V --> H["/home"]
```

**Security policies**

- Passwords expire every 30 days, with 2 days minimum between changes and a warning 7 days before.
- Passwords need at least 10 characters, with an uppercase letter, a lowercase letter and a number. No more than 3 identical consecutive characters, and no username.
- A new password needs at least 7 characters that were not in the old one (this rule does not apply to root).
- `sudo` allows 3 attempts, shows a custom error message, requires a TTY, restricts `secure_path` and logs input and output in `/var/log/sudo/`.
- AppArmor is enabled at startup.

**User management:** root, plus the user `hamossai`, who belongs to the `sudo` and `user42` groups. The hostname is `hamossai42`.

**Services installed:** SSH on port 4242 (root login disabled), UFW (port 4242 open, plus port 80 for the bonus web server), sudo and cron. The bonus services are described in [BONUS PART](#bonus-part).

**Monitoring:** `monitoring.sh` shows system information with `wall` at startup and every 10 minutes: architecture, CPUs, RAM, disk, CPU load, last boot, LVM, TCP connections, users, IP and MAC addresses, and the number of `sudo` commands.

```mermaid
flowchart LR
    A[cron daemon] --> B[monitoring.sh] --> C[wall] --> D[All terminals]
```

### Comparisons

| Debian | Rocky Linux |
|---|---|
| Community project | Community rebuild of RHEL |
| `apt`, `.deb` packages | `dnf`, `.rpm` packages |
| AppArmor by default | SELinux by default |

| AppArmor | SELinux |
|---|---|
| Rules based on file paths | Rules based on security labels |
| Easier to learn and configure | More fine-grained, more complex |

| UFW | firewalld |
|---|---|
| Simple commands for allowing and denying | Uses zones and services |
| Common on Debian and Ubuntu | Common on RHEL and Rocky |

| VirtualBox | UTM |
|---|---|
| Windows, Linux and macOS | macOS and iOS, based on QEMU |
| Widely used on x86 hosts | Good choice for Apple Silicon Macs |

## Key concepts

### Mount points

A mount point is a directory where the content of a device or partition becomes accessible.

![Mount point example](https://github.com/Yuuuri01/BORN2BEROOT/blob/main/mount_point.png)

### User IDs

A process has a **real** user ID (who started it), an **effective** user ID (used for permission checks) and a **saved set-user-ID** (lets it switch back). This is how programs such as `sudo` and `passwd` get extra privileges.

![How the user IDs change](https://github.com/Yuuuri01/BORN2BEROOT/blob/main/user_ids.png)

### Daemon

A daemon is a background process that is not attached to a terminal, such as `sshd` or `cron`.

## Resources

**Virtualization and storage**
- [Virtualization (Red Hat)](https://www.redhat.com/fr/topics/virtualization)
- [How LVM works](https://www.linuxteck.com/how-lvm-works-in-linux/)
- [LUKS](https://en.wikipedia.org/wiki/Linux_Unified_Key_Setup)
- [Filesystem Hierarchy Standard](https://refspecs.linuxfoundation.org/fhs.shtml)

**System and services**
- [What is a daemon](https://superops.com/tech-hub/what-is-a-daemon)
- [The Debian Administrator's Handbook](https://debian-handbook.info/)
- [cron(8)](https://manpages.debian.org/cron) and [crontab(5)](https://manpages.debian.org/crontab.5)
- [wall(1)](https://manpages.debian.org/wall)

**Security**
- [sudo documentation](https://www.sudo.ws/docs/)
- [sshd_config(5)](https://manpages.debian.org/sshd_config)
- [UFW (Debian Wiki)](https://wiki.debian.org/Uncomplicated%20Firewall%20%28ufw%29)
- [AppArmor (Debian Wiki)](https://wiki.debian.org/AppArmor)
- [setuid(2)](https://man7.org/linux/man-pages/man2/setuid.2.html)

### Use of AI

AI (Claude) was used to:
- understand the difference between `journalctl` and `sudo.log` when counting `sudo` commands;
- understand cron scheduling, `@reboot` and `wall` in the monitoring part;
- draft and structure this README, including its comparisons, diagrams and bonus documentation.

# BONUS PART

> Commands marked *(reference)* are the standard Debian way to do a step. They are not a record of the exact commands run on this VM. Items marked **[verify]** must be checked on the VM.

## Bonus Architecture Overview

```mermaid
flowchart LR
    U[Browser on host] -->|"host:8080"| N[VirtualBox NAT]
    N -->|"guest:80"| L[Lighttpd]
    L -->|FastCGI| P[PHP-FPM 8.4]
    P --> W[WordPress PHP code]
    W -->|SQL queries| M[(MariaDB)]
    A[SSH client on host] -->|"host:2222 to guest:4242"| S[sshd]
    S -->|log messages| J[journald]
    J --> F[Fail2ban]
    F -->|bans IP| FW[Firewall rules]
```

## 1. WordPress

**Overview:** WordPress is a content management system written in PHP.

**Purpose:** It lets you create and manage a website from a browser.

**Architecture**

1. The browser opens `http://localhost:8080` on the host.
2. VirtualBox forwards host port 8080 to guest port 80.
3. Lighttpd receives the HTTP request. It serves static files (images, CSS, JavaScript) itself.
4. PHP requests are passed to PHP-FPM using FastCGI.
5. PHP-FPM runs the WordPress code.
6. WordPress queries MariaDB through PHP's MySQL extension, using the database name, user, password and host set in `wp-config.php`.
7. The generated HTML goes back through Lighttpd to the browser.

MariaDB stores posts, pages, users, comments and settings in tables (prefix `wp_` by default). Uploaded files are stored on disk in `wp-content/uploads`; the database keeps their references.

**Configuration**

| Setting | Value |
|---|---|
| Web server | Lighttpd (not NGINX or Apache2) |
| PHP | PHP-FPM 8.4 |
| Database | MariaDB |
| Port forwarding | Host 8080 → Guest 80 |
| `upload_max_filesize` | 16M |
| `post_max_size` | 20M |

`post_max_size` is larger than `upload_max_filesize` because the whole POST request contains the file plus other form data.

**[verify]** WordPress directory, Lighttpd document root, database name and database user.

**Installation** *(reference)*

```bash
sudo apt update
sudo apt install lighttpd mariadb-server php8.4-fpm php8.4-mysql wget tar
sudo mariadb-secure-installation
sudo mariadb
```

```sql
CREATE DATABASE <db_name>;
CREATE USER '<db_user>'@'localhost' IDENTIFIED BY '<password>';
GRANT ALL PRIVILEGES ON <db_name>.* TO '<db_user>'@'localhost';
FLUSH PRIVILEGES;
```

Then download WordPress from [wordpress.org](https://wordpress.org/download/), extract it into the document root, fill in `wp-config.php`, enable FastCGI in Lighttpd and finish the setup in the browser. Never commit real passwords to Git.

**Verification**

```bash
curl -I http://localhost                      # inside the VM
sudo lighttpd -tt -f /etc/lighttpd/lighttpd.conf
ls /etc/lighttpd/conf-enabled/
sudo mariadb -e "SHOW DATABASES;"
sudo ss -tlnp | grep -E ':80|:3306'
```

**Service management**

```bash
sudo systemctl status lighttpd mariadb
sudo systemctl start lighttpd mariadb
sudo systemctl stop lighttpd mariadb
sudo systemctl restart lighttpd mariadb
sudo systemctl enable lighttpd mariadb
```

**Defense:** "Lighttpd receives the request, PHP-FPM runs WordPress, and MariaDB stores the data. VirtualBox maps port 8080 of my host to port 80 of the VM."

## 2. PHP-FPM

**Overview:** PHP-FPM (FastCGI Process Manager) keeps a pool of worker processes that execute PHP.

**Purpose:** WordPress is written in PHP, and Lighttpd cannot execute PHP by itself.

**Architecture:** Lighttpd sends each PHP request over FastCGI, through a Unix socket or a TCP port. A free worker runs the script and returns the result. Reusing workers avoids starting a new PHP process for every request.

**Configuration:** version 8.4, `upload_max_filesize = 16M`, `post_max_size = 20M`.

PHP-FPM listens on the Unix socket `/run/php/php8.4-fpm.sock`. Lighttpd must point to the same socket. **[verify]** the Lighttpd side:

```bash
grep -E '^listen *=' /etc/php/8.4/fpm/pool.d/www.conf
grep -r 'socket' /etc/lighttpd/conf-enabled/
```

**Installation** *(reference)*

```bash
sudo apt install php8.4-fpm php8.4-mysql
sudo lighttpd-enable-mod fastcgi fastcgi-php-fpm
sudo systemctl restart lighttpd
```

**Verification**

```bash
php-fpm8.4 -v
sudo php-fpm8.4 -t
ls -l /run/php/
grep -E '^(upload_max_filesize|post_max_size)' /etc/php/8.4/fpm/php.ini
```

**Service management**

```bash
sudo systemctl status php8.4-fpm
sudo systemctl start php8.4-fpm
sudo systemctl stop php8.4-fpm
sudo systemctl restart php8.4-fpm     # needed after editing php.ini
sudo systemctl enable php8.4-fpm
```

**Defense:** "PHP-FPM is a separate service that runs PHP for the web server, and they talk using FastCGI."

## 3. Fail2ban

**Overview:** Fail2ban watches logs and bans IP addresses that fail authentication repeatedly.

**Purpose:** I chose it to protect SSH against brute-force attacks.

**Architecture:** `sshd` logs failed logins to journald. With the `systemd` backend, Fail2ban reads them from the journal, using `python3-systemd`. A filter matches the failures and extracts the IP address. After 3 failures within 10 minutes, a firewall rule bans that IP for 10 minutes.

**Configuration**

`/etc/fail2ban/jail.local`:

```ini
[DEFAULT]
bantime = 10m
findtime = 10m
maxretry = 3
bantime.factor = 2
bantime.maxtime = 1y

[sshd]
enabled = true
backend = systemd
```

The jail reads journal entries matching `_SYSTEMD_UNIT=ssh.service` or `_COMM=sshd`. `bantime.factor` and `bantime.maxtime` only take effect if `bantime.increment` is enabled, which this file does not do.

**[verify]** The file sets no `port` for the jail, so unless another file sets it, the default is `ssh` (22) while SSH listens on 4242. Check the ban action and port in the firewall rules.

**Installation** *(reference)*

```bash
sudo apt install fail2ban python3-systemd
sudo systemctl enable --now fail2ban
```

**Verification**

```bash
sudo fail2ban-client ping
sudo fail2ban-client status
sudo fail2ban-client status sshd        # failures and banned IPs
sudo fail2ban-client get sshd maxretry
sudo fail2ban-client get sshd findtime  # in seconds: 600
sudo fail2ban-client get sshd bantime   # in seconds: 600
sudo journalctl -u ssh --since "10 minutes ago"
sudo tail /var/log/fail2ban.log
sudo fail2ban-client set sshd unbanip <IP>
```

With VirtualBox NAT, connections from the host appear with the NAT gateway address (often `10.0.2.2`), so a test can ban all connections coming from the host. Keep the VM console open.

**Service management**

```bash
sudo systemctl status fail2ban
sudo systemctl start fail2ban
sudo systemctl stop fail2ban
sudo systemctl restart fail2ban
sudo systemctl enable fail2ban
```

**Defense:** "Fail2ban reads SSH failures from journald and temporarily bans an IP after 3 failures in 10 minutes. It limits brute force but does not replace strong passwords."

## 4. System Monitoring

> Monitoring belongs to the mandatory part of Born2beRoot. It is detailed here to document the whole implementation.

### 4.1 Monitoring Script

**Overview and purpose:** `/usr/local/bin/monitoring.sh` is a shell script that summarizes the state of the server.

| Metric | How it is collected | Why it matters |
|---|---|---|
| Architecture and kernel | `uname -a` | Identifies the system and kernel |
| Physical CPUs | `lscpu` (sockets) | Shows physical processors |
| vCPUs | `nproc` | Shows available processing units |
| RAM usage | `free -m`, percentage with `bc` | Detects memory pressure |
| Disk usage | `df --total` (used / total, percentage) | Warns before storage is full |
| CPU load | 100 minus idle from `mpstat 1 1` | Shows how busy the CPU is |
| Last boot | `who -b` | Reveals unexpected reboots |
| LVM status | `lsblk -no TYPE` | Confirms LVM is in use |
| TCP connections | `ss -t`, counting `ESTAB` | Shows established connections |
| Logged-in users | `who` (counts sessions) | Shows use of the server |
| IP and MAC address | `hostname -I`, `ip link` | Identifies the machine |
| Sudo command count | `COMMAND` lines in `/var/log/sudo/sudo.log` | Tracks administrator actions |

**Configuration and installation** *(reference)*: the script uses Bash, must be executable, and needs `bc` and `mpstat` (package `sysstat`).

```bash
sudo apt install bc sysstat
sudo chmod +x /usr/local/bin/monitoring.sh
```

**Verification:** `sudo /usr/local/bin/monitoring.sh`

**Service management:** it is not a service; cron runs it.

**Defense:** be ready to explain each command in the script line by line.

### 4.2 Cron

**Overview and purpose:** cron is a daemon that runs commands on a schedule, so monitoring is automatic.

**Architecture and configuration:** root's crontab runs the script at startup and every 10 minutes.

```bash
@reboot /usr/local/bin/monitoring.sh | wall
*/10 * * * * /usr/local/bin/monitoring.sh | wall
```

**Installation** *(reference)*: `sudo apt install cron`, then `sudo crontab -u root -e`.

**Verification**

```bash
sudo crontab -u root -l
sudo journalctl -u cron --since "30 minutes ago"
```

**Service management**

```bash
sudo systemctl status cron
sudo systemctl start cron
sudo systemctl stop cron
sudo systemctl restart cron
sudo systemctl enable cron      # start at boot
sudo systemctl disable cron     # do not start at boot
```

**Defense:** "`*/10` means every minute divisible by 10. To stop monitoring without editing the script, I stop cron."

### 4.3 Wall Broadcasting

**Overview and purpose:** `wall` writes a message to the terminals of logged-in users, so they see the report.

**Architecture and configuration:** the script output is piped into `wall`.

**Installation:** `wall` is usually already present on Debian.

**Verification**

```bash
echo "test" | sudo wall
sudo /usr/local/bin/monitoring.sh | sudo wall
```

**Service management:** none, `wall` is a command and not a daemon. A user can check or change message reception with `mesg`.

## Defense Preparation

**Why Lighttpd?** It is lightweight, supports FastCGI, and the subject excludes NGINX and Apache2.

**What is the difference between Lighttpd and PHP-FPM?** Lighttpd handles HTTP; PHP-FPM executes PHP.

**What happens if MariaDB stops?** WordPress pages that need data fail with a database connection error.

**What happens if PHP-FPM stops?** Static files are still served, but PHP pages fail, typically with a 503 error.

**Why is the URL on port 8080 if Lighttpd listens on 80?** VirtualBox forwards host port 8080 to guest port 80.

**What is the difference between `start` and `enable`?** `start` runs a service now; `enable` starts it at boot.

**What is a jail?** A set of rules combining a filter, limits and a ban action.

**What is the difference between `findtime` and `bantime`?** `findtime` is the window for counting failures; `bantime` is how long the ban lasts.

## Final Checklist

```bash
sudo systemctl is-active lighttpd php8.4-fpm mariadb fail2ban cron
sudo systemctl is-enabled lighttpd php8.4-fpm mariadb fail2ban cron
curl -I http://localhost
sudo php-fpm8.4 -t
sudo mariadb -e "SHOW DATABASES;"
sudo fail2ban-client status sshd
sudo crontab -u root -l
sudo /usr/local/bin/monitoring.sh
sudo ufw status
```

On the host, open `http://localhost:8080`.
