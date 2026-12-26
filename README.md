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
* **`sudo nginx -t`** — Test `/etc/nginx/nginx.conf` syntax for errors before reloading or restarting the web server.
* **`sudo systemctl reload nginx`** — Apply valid Nginx configuration changes cleanly without dropping active connections.
* **`top`**, **`df -h`**, **`du -sh * | sort -h`**, **`lsblk`**, **`sudo apt update && sudo apt install <package> -y`**

---

## 3. Log Analysis, Text Manipulation & Pipes
* **`cat` / `head` / `tail -n 20`**
* **`echo >` vs. `echo >>`** (overwrite vs. append)
* **`grep "error" app.log`**
* **`grep -i / -n / -v "<pattern>" <file>`** — Search case-insensitively (`-i`), display matching line numbers (`-n`), or invert matches to exclude lines (`-v`).
* **Pipes & Chaining**: `tail -n 20 app.log | grep "error"` vs. `tail -n 20 app.log && grep "error" app.log`
* **`sudo journalctl -u <service>`** — View systemd logs filtered to a specific **U**nit/service (e.g., `nginx` or `ssh`).
* **`sudo journalctl -u <service> -n 15 --no-pager`** — Show the last **N**umber (`15`) of log lines directly in the terminal without opening `less` or truncating long lines.
* **`sudo journalctl -u <service> -f`** — **F**ollow live service logs in real time (`Ctrl+C` to stop).
* **`sudo journalctl -u <service> -p err -n 15`** — Filter by **P**riority (`err`) to show only the last 15 errors for a service.
* **`logger "<message>"`** — Write a custom timestamped audit entry directly into `systemd` journald and `/var/log/syslog` for log pipeline testing and script tracking.
* **`sudo journalctl | grep "<text>"`** — Search systemd journal logs for a specific keyword or test entry (`logger`).
* **`sudo tail -n 20 /var/log/auth.log`** — Inspect recent authentication events, SSH login attempts, and `sudo` command execution trails (`TTY`, `PWD`, `USER`, `COMMAND`).
* **`sudo grep -i "failed" /var/log/auth.log | tail -n 5`** — Case-insensitive search (`-i`) for failed login/privilege events in `/var/log/auth.log`.
* **`sudo grep -i "warning" /var/log/syslog | tail -n 8`** — Case-insensitive search for system-wide warnings in `/var/log/syslog`.
* **`history -c && history -w`** — **C**lear in-memory Bash command history and **w**rite (`~/.bash_history`) to wipe sensitive/mistyped entries permanently.

---

## 4. File Permissions & Ownership
* **`chmod 700 users.txt`** (restrict owner-only access)
* **`sudo chown user:group file`**, **`whoami`**
* **`sudo chown -R user:group <directory>`** — Recursively transfer ownership of a directory and all files inside it to a specific user and group.
* **`id`** — Display full user identity profile (`UID`, primary `GID`, and all group memberships).
* **`groups`** — Print a quick list of all group names the current user belongs to.

---

## 5. Network & Web Server Diagnostics
* **`ip a`**, **`ip route`** (interfaces and routing table)
* **`sudo ss -tulpn`** — Inspect all listening TCP (`-t`) and UDP (`-u`) ports (`-l`) with numeric port numbers (`-n`) and owning process names/PIDs (`-p`).
* **`dig +short amazon.com`** (DNS resolution)
* **`curl -I http://localhost`** / **`curl -I`** / **`curl -IL`** (HTTP headers and redirects)

---

## 6. AWS Cloud & Troubleshooting Labs (Completed)
* **01 — EC2, Security Groups, User Data & Nginx Break/Fix (`ap-southeast-2`):**
  * Launched `t3.micro` (Ubuntu 26.04 LTS), locked `SSH (22)` to `My IP`, opened `HTTP (80)` to `0.0.0.0/0`, and automated `nginx` installation via EC2 User Data.
  * Verified web server availability from the terminal using `curl -I http://localhost` and `curl -I http://<PUBLIC_IP>`.
  * Practiced config break/fix in `/etc/nginx/nginx.conf`, validated syntax with `sudo nginx -t`, reloaded with `sudo systemctl reload nginx`, and verified `$0.00` cleanup (`Terminated` instance + `0` leftover EBS volumes/snapshots).
* **02 — Security Group Firewall Break/Fix & Custom Golden AMI (`ap-southeast-2`):**
  * Simulated an AWS firewall outage by removing inbound `HTTP (80)` from the Security Group and verified `curl --connect-timeout 5 -I` fails with `Connection timed out` (silent packet drop) while `localhost` remains healthy (`200 OK`), then restored `HTTP (80)` for immediate recovery.
  * Baked a custom **Amazon Machine Image (AMI)** (`day2-nginx-golden-ami`) from a configured Nginx instance, launched clone instances with **zero User Data** (including after terminating the original source instance), and verified immediate `HTTP/1.1 200 OK` responses on boot.
  * Executed full `$0.00` cleanup: terminated all EC2 instances, deregistered the custom AMI, and deleted its associated EBS snapshot (`0` volumes, `0` snapshots).
  * **03 — Amazon Linux Web Deployment (`dnf` + `httpd`) & Dynamic IP Security Group Fix:**
  * Diagnosed an SSH connection timeout caused by a dynamic ISP IP change, updated the Security Group inbound SSH (`22`) rule to the new public IP, and established SSH access.
  * Provisioned and enabled Apache HTTP Server on Amazon Linux using `sudo dnf install httpd -y` and `sudo systemctl enable --now httpd`.
  * Deployed a custom HTML webpage at `/var/www/html/index.html`, verified `HTTP/1.1 200 OK` headers via `curl -I`, and confirmed public browser access.


---

## 7. Storage, Block Devices & Filesystem Management
* **`lsblk`** / **`lsblk /dev/<device>`** — List block devices, disk sizes, and `MOUNTPOINTS` to identify newly attached EBS volumes.
* **`sudo mkfs.ext4 /dev/<device>`** — Format a blank block device with an `ext4` filesystem before mounting.
* **`sudo mkdir -p /mnt/ebs-practice`** — Create an empty mount-point directory to attach a filesystem.
* **`sudo mount /dev/<device> /mnt/ebs-practice`** — Mount a formatted block device onto a Linux directory.
* **`df -h /mnt/ebs-practice`** — Inspect total capacity, used space, and available free space on a mounted filesystem.
* **`echo "..." | sudo tee /mnt/ebs-practice/file.txt`** — Safely write files into a `root`-owned mount point without shell redirection permission errors.
* **`sudo umount /mnt/ebs-practice`** — Safely flush data and unmount a filesystem before detaching the volume.
* **`sudo rmdir /mnt/ebs-practice`** — Remove an empty mount-point directory safely (refuses if a drive is still mounted with data inside).

---

## 8: AWS EBS Storage, Snapshots & Cross-AZ Disaster Recovery (`ap-southeast-2`)

- **Core Architecture & Constraints:**
  - **Availability Zone (AZ) Locking:** EBS volumes reside in a single physical AZ (`ap-southeast-2b`) and can only attach to EC2 instances in that exact same AZ.
  - **NVMe Device Mapping:** AWS Nitro instances (`t3.micro`) expose attached secondary EBS volumes (`/dev/sdf`) inside Ubuntu Linux as NVMe block devices (`/dev/nvme1n1`).
  - **Lifecycle Protection:** Root EBS volumes default to `Delete on Termination = Yes`, while secondary data volumes default to `Delete on Termination = No` to prevent accidental data loss.
- **Live Cross-AZ Disaster Recovery Lab Executed:**
  1. Provisioned a `2 GiB` `gp3` EBS volume (`Day3-Data-Volume`) in `ap-southeast-2b` and attached it to `Day3-EBS-Lab`.
  2. Formatted the raw block device (`sudo mkfs.ext4 /dev/nvme1n1`), mounted it (`sudo mount /dev/nvme1n1 /mnt/ebs-data`), verified capacity (`df -h`), and persisted test data (`1.txt`).
  3. Captured an incremental, region-level **EBS Snapshot** (`Day3-EBS-Snapshot`) backed by Amazon S3.
  4. Simulated a single-AZ failure by terminating the `2b` instance and deleting the `2b` volume.
  5. Restored `Day3-EBS-Snapshot` into a separate Availability Zone (`ap-southeast-2a`), attached it to a recovery EC2 instance (`Day3-Recovery-2a`), mounted it **without re-formatting**, and verified `1.txt` survived intact.
- **Production Boot Safety (`/etc/fstab`):**
  - Always mount persistent EBS volumes by `UUID` (`sudo blkid`) with the `nofail` flag (`defaults,nofail 0 2`) so a detached data drive never blocks an EC2 instance from booting.
- **Cost Hygiene:** Executed clean Linux `umount` and verified `0` active instances, `0` EBS volumes, `0` snapshots, and `0` AMIs (`$0.00` spend).

 ---
 
## 9: Amazon S3 Security, Versioning, Pre-Signed URLs, Lifecycle & CloudFront OAC
- **Private S3 + CloudFront Origin Access Control (OAC):**
  - Created a private S3 origin in `ap-southeast-2` (`Block all public access = ON`, `ACLs disabled`, `SSE-S3 + Bucket Key`).
  - Configured a CloudFront distribution with OAC (`Sign requests`) and locked down the S3 Bucket Policy using `Principal: cloudfront.amazonaws.com` + `AWS:SourceArn`.
  - Verified direct S3 Object URL fails with `403 Forbidden` while CloudFront HTTPS serves `HTTP/2 200` (and debugged edge-cached `403` error responses using cache-busting `?v=2`).
- **S3 Versioning & Delete-Marker Recovery:**
  - Enabled Bucket Versioning, simulated an accidental deletion, toggled **Show versions** ON, deleted the **Delete marker**, and restored the original object intact.
- **S3 Pre-Signed URLs (Temporary Cryptographic Access):**
  - Generated a time-limited SigV4 Pre-Signed URL (`120s`), verified `GET` (`curl -i` -> `200 OK`) vs. `HEAD` (`curl -I` -> `403 Forbidden`), and confirmed automatic expiration (`Request has expired`).
- **S3 Lifecycle Rules:**
  - Created rule `cleanup-old-versions-30d` to permanently delete noncurrent versions after `30` days and clean up incomplete multipart uploads after `7` days.

---

## 10: IAM Least-Privilege JSON Policies & EC2 Instance Roles
- **Zero Hardcoded Access Keys:**
  - Created IAM Role `EC2-S3-ReadOnly-Lab-Role` (`AWS service -> EC2`) with an inline least-privilege JSON policy granting only `s3:ListBucket` (`arn:aws:s3:::iam-role-lab-ak-2026`) and `s3:GetObject` (`arn:aws:s3:::iam-role-lab-ak-2026/*`).
  - Launched a `t3.micro` Ubuntu EC2 instance with the IAM Instance Profile attached, verified temporary STS credentials via `aws sts get-caller-identity`, proved `aws s3 ls` and `aws s3 cp` (download) succeed without `aws configure`, and verified `aws s3 cp` (upload) is blocked with `AccessDenied` (`s3:PutObject`).
- **Cost Discipline:** Terminated EC2 and emptied/deleted all S3 buckets and CloudFront distributions (`0` active billable resources).


---

## Currently Learning
* **Core AWS Infrastructure:** EC2 & User Data, Custom AMIs & EBS snapshots, S3 bucket policies & versioning, IAM Least Privilege roles, and custom VPC networking (Subnets, IGW, Route Tables, Security Groups vs. NACLs).
