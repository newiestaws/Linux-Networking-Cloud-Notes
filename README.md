# Linux & Networking Hands-On Labs

Documenting real-world Linux administration, troubleshooting, and networking commands practiced on **Ubuntu Linux** for **Cloud Computing (AWS)** preparation.

---

## 1. File & Directory Management
* **`pwd`**, **`ls -la`**, **`cd` / `cd ..` / `cd ~`**
* **`mkdir -p`** (nested directories), **`touch`** (empty files)
* **`cp` / `mv`**, **`rm -ri`** (interactive delete), **`rmdir`**

---

## 2. System Inspection & Resource Troubleshooting
* **`hostnamectl`** — Inspect system hostname, OS, and kernel details.
* **`uname -r`** — Display the active Linux kernel release version.
* **`lscpu`** — View CPU architecture and core count.
* **`free -h`** — Check total/used RAM and swap memory in human-readable format.
* **`uptime`** — Check system runtime and current load averages.
* **`top`**, **`df -h`**, **`du -sh * | sort -h`**, **`lsblk`**, **`sudo apt update && sudo apt install <package> -y`**

---

## 3. Log Analysis, Text Manipulation & Pipes
* **`cat` / `head` / `tail -n 20`**
* **`echo >` vs. `echo >>`** (overwrite vs. append)
* **`grep "error" app.log`**
* **Pipes & Chaining**: `tail -n 20 app.log | grep "error"` vs. `tail -n 20 app.log && grep "error" app.log`

---

## 4. File Permissions & Ownership
* **`chmod 700 users.txt`** (restrict owner-only access)
* **`sudo chown user:group file`**, **`whoami`**

---

## 5. Network & Web Server Diagnostics
* **`ip a`**, **`ip route`** (interfaces and routing table)
* **`dig +short amazon.com`** (DNS resolution)
* **`curl -I`** / **`curl -IL`** (HTTP headers and redirects)

---

## Currently Learning
* **AWS Cloud Fundamentals:** VPC architecture, CIDR subnetting, subnets, Security Groups vs. NACLs, EC2, and IAM.
