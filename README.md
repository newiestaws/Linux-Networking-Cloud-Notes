# Linux & Networking Hands-On Labs

Documenting real-world Linux administration, troubleshooting, and networking commands practiced on **Ubuntu Linux** for **Cloud Computing (AWS)** preparation.

---

## 1. File & Directory Management
* **`pwd`**, **`ls -la`**, **`cd` / `cd ..` / `cd ~`**
* **`mkdir -p`** (nested directories), **`touch`** (empty files)
* **`cp` / `mv`**, **`rm -ri`** (interactive delete), **`rmdir`**
* **`sudo find / -name <filename>`** — Search the entire filesystem with admin privileges so restricted folders are included.
* **`find / -name <filename> 2> /dev/null`** — Search as a standard user while hiding `Permission denied` errors (`stderr` redirected to `/dev/null`).

---

## 2. System Inspection & Resource Troubleshooting
* **`hostnamectl`** — Inspect system hostname, OS, and kernel details.
* **`uname -r`** — Display the active Linux kernel release version.
* **`lscpu`** — View CPU architecture and core count.
* **`free -h`** — Check total/used RAM and swap memory in human-readable format.
* **`uptime`** — Check system runtime and current load averages.
* **`systemctl status <service>`** — Verify whether a service (e.g., `nginx`) is `active (running)`, `enabled` at boot, and inspect recent log lines.
* **`top`**, **`df -h`**, **`du -sh * | sort -h`**, **`lsblk`**, **`sudo apt update && sudo apt install <package> -y`**

---

## 3. Log Analysis, Text Manipulation & Pipes
* **`cat` / `head` / `tail -n 20`**
* **`echo >` vs. `echo >>`** (overwrite vs. append)
* **`grep "error" app.log`**
* **Pipes & Chaining**: `tail -n 20 app.log | grep "error"` vs. `tail -n 20 app.log && grep "error" app.log`
* **`sudo journalctl -u <service>`** — View systemd logs filtered to a specific **U**nit/service (e.g., `nginx` or `ssh`).
* **`sudo journalctl -u <service> -n 15`** — Show the last **N**umber (`15`) of log lines for a specific service.
* **`sudo journalctl -u <service> -f`** — **F**ollow live service logs in real time (`Ctrl+C` to stop).
* **`sudo journalctl -u <service> -p err -n 15`** — Filter by **P**riority (`err`) to show only the last 15 errors for a service.
* **`sudo journalctl | grep "<text>"`** — Search systemd journal logs for a specific keyword or test entry (`logger`).
* **`history -c && history -w`** — **C**lear in-memory Bash command history and **w**rite (`~/.bash_history`) to wipe sensitive/mistyped entries permanently.

---

## 4. File Permissions & Ownership
* **`chmod 700 users.txt`** (restrict owner-only access)
* **`sudo chown user:group file`**, **`whoami`**
* **`id`** — Display full user identity profile (`UID`, primary `GID`, and all group memberships).
* **`groups`** — Print a quick list of all group names the current user belongs to.

---

## 5. Network & Web Server Diagnostics
* **`ip a`**, **`ip route`** (interfaces and routing table)
* **`dig +short amazon.com`** (DNS resolution)
* **`curl -I http://localhost`** / **`curl -I`** / **`curl -IL`** (HTTP headers and redirects)

---

## Currently Learning
* **Core AWS Infrastructure:** EC2 & User Data, EBS Linux volume mounting, S3 bucket policies & versioning, IAM Least Privilege roles, and custom VPC networking (Subnets, IGW, Route Tables, Security Groups vs. NACLs).
