# Linux & Networking Hands-On Labs

Documenting real-world Linux administration, troubleshooting, and networking commands practiced hands-on on **Ubuntu Linux** while preparing for **Cloud Computing (AWS)**.

---

## 1. File & Directory Management
Navigating the Linux filesystem, organizing lab directories, and safely managing files.

* **`pwd`** — Print current working directory path (`pwd`).
* **`ls -la`** — List all files, hidden files, sizes, and permissions in a directory.
* **`cd` / `cd ..` / `cd ~`** — Move into a directory, step back one folder, or return to the home directory.
* **`mkdir -p`** — Create nested directories cleanly in a single command (`mkdir -p cloud-portfolio/linux-notes`).
* **`touch`** — Create empty files (`touch users.txt`).
* **`cp` / `mv`** — Copy files or move/rename files and directories (`mv folder iam-practice`).
* **`rm -ri`** — Safely remove directories and files with interactive confirmation prompts.
* **`rmdir`** — Remove empty directories.

---

## 2. System & Disk Space Troubleshooting
Diagnosing storage bottlenecks and monitoring live system resources on Linux servers.

* **`df -h`** — Check overall available and used disk space in human-readable format.
* **`du -sh * | sort -h`** — Calculate folder sizes and sort them smallest-to-largest to find what is filling up disk space.
* **`lsblk`** — Inspect attached storage disks and block devices.
* **`top`** — Monitor live CPU and RAM usage across running processes.
* **`sudo apt update && sudo apt install <package> -y`** — Refresh Ubuntu package repositories and install tools non-interactively.

---

## 3. Log Analysis, Text Manipulation & Pipes
Reading files, writing outputs, and chaining commands together to isolate errors quickly.

* **`cat` / `head` / `tail -n 20`** — Read full files, inspect the top lines, or view the latest 20 lines of a log file.
* **`echo >` vs. `echo >>`** — Overwrite a file (`>`) or append new lines to the bottom of a file (`>>`).
* **`grep "error" app.log`** — Filter lines matching a specific keyword inside a file.
* **Pipes (`|`) vs. Chaining (`&&`)**:
  * `tail -n 20 app.log | grep "error"` — Pass only the last 20 log lines into `grep` to isolate recent errors.
  * `tail -n 20 app.log && grep "error" app.log` — Run both commands sequentially as separate tasks.

---

## 4. File Permissions & Ownership
Securing sensitive files and managing user access on multi-user Linux systems.

* **`chmod 700 users.txt`** (or `chmod u=rwx,g=,o=`) — Restrict file access so only the owner can read, write, and execute.
* **`sudo chown user:group file`** — Transfer file ownership and group control (while accounting for `sudo` resetting `$USER` to `root`).
* **`whoami`** — Verify the currently active Linux username.

---

## 5. Network & Web Server Diagnostics
Verifying IP configuration, routing tables, DNS resolution, and HTTP server responses from the terminal.

* **`ip a`** — Inspect local network interfaces and IP addresses.
* **`ip route`** — Check the system routing table and default gateway.
* **`dig +short amazon.com`** — Query DNS records and TTL values to verify domain-to-IP resolution.
* **`curl -I https://example.com`** — Inspect HTTP response headers and status codes (`200 OK`, `301 Moved Permanently`).
* **`curl -IL https://google.com`** — Follow HTTP redirects (`-L`) to verify the final destination status.

---

## Currently Learning
* **AWS Cloud Fundamentals:** VPC architecture, CIDR subnetting (`/16`, `/24`, `/28`), Public vs. Private subnets, Security Groups vs. NACLs, EC2, and IAM.
