# Born2beRoot

*This activity has been created as part of the 42 curriculum by kkharfan.*

## Description

Born2beRoot is a system administration project that introduces students to virtualization and server configuration. The goal is to set up a secure Debian server in a virtual machine following strict security policies, including encrypted partitions, firewall configuration, SSH setup, and automated system monitoring.

This project teaches fundamental concepts of Unix system administration, including user management, service configuration, security hardening, and bash scripting.

## Instructions

### 1. Virtual Machine Setup

**Install VirtualBox**
- Download from the official VirtualBox website
- Create a new VM with at least 1GB RAM and 8GB disk space

**Install Debian**
- Use the network installer (netinst) ISO
- Choose manual partitioning during installation
- Do NOT install a graphical interface (no X.org or Wayland)

### 2. Disk Partitioning with LVM Encryption

**Create encrypted partitions using LVM:**
- `/boot` - 500MB (unencrypted, primary partition)
- Encrypted volume group containing:
  - `root` (/) - 2-3GB
  - `swap` - 1GB
  - `home` (/home) - remaining space

**Why?** LVM (Logical Volume Manager) provides flexibility for resizing partitions, and encryption protects data at rest.

### 3. Network Configuration

**Fix Network Adapter (if issues occur):**
```bash
# Check available interfaces
ip addr show

# Bring up the network interface (replace ens33 with your interface name)
ip link set ens33 up
ip addr add 10.0.2.15/24 dev ens33
ip route add default via 10.0.2.2 dev ens33

# Set DNS servers
echo "nameserver 8.8.8.8" > /etc/resolv.conf
echo "nameserver 8.8.4.4" >> /etc/resolv.conf
```

**Why?** VirtualBox NAT adapters sometimes don't auto-configure on minimal Debian installations. Manual configuration ensures internet connectivity.

### 4. Hostname Configuration

**Set hostname to your login + 42:**
```bash
# Check current hostname
hostname

# Change hostname
sudo hostnamectl set-hostname khaled_kherfan42

# Edit /etc/hosts
sudo nano /etc/hosts
# Update: 127.0.1.1 khaled_kherfan42
```

**Why?** Proper hostname configuration is essential for network identification and meeting project requirements.

### 5. User and Group Management

**Create user and groups:**
```bash
# Create your user
sudo adduser khaled_kherfan

# Create user42 group
sudo groupadd user42

# Add user to groups
sudo usermod -aG user42,sudo khaled_kherfan

# Verify group membership
groups khaled_kherfan
```

**Why?** Separates privileges and follows the principle of least privilege - users should only have the permissions they need.

### 6. Install and Configure sudo

**Install sudo:**
```bash
su -
apt-get update
apt-get install sudo
```

**Configure sudo (/etc/sudoers.d/sudo_config):**
```bash
# Create configuration file
sudo visudo -f /etc/sudoers.d/sudo_config
```

Add these lines:
```
Defaults        passwd_tries=3
Defaults        badpass_message="Incorrect password. Try again."
Defaults        logfile="/var/log/sudo/sudo.log"
Defaults        log_input,log_output
Defaults        requiretty
Defaults        secure_path="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/snap/bin"
```

**Create log directory:**
```bash
sudo mkdir -p /var/log/sudo
```

**Why?** These settings enhance security by limiting password attempts, logging all sudo commands, and restricting execution paths.

### 7. Password Policy Configuration

**Install password quality checking library:**
```bash
sudo apt-get install libpam-pwquality
```

**Configure password aging in /etc/login.defs:**
```bash
sudo nano /etc/login.defs
```

Set these values:
```
PASS_MAX_DAYS   30
PASS_MIN_DAYS   2
PASS_WARN_AGE   7
```

**Configure password complexity in /etc/pam.d/common-password:**
```bash
sudo nano /etc/pam.d/common-password
```

Find the line with `pam_pwquality.so` and modify it to:
```
password requisite pam_pwquality.so retry=3 minlen=10 ucredit=-1 lcredit=-1 dcredit=-1 maxrepeat=3 usercheck=1 difok=7 enforce_for_root
```

**Change existing passwords:**
```bash
# Change root password
sudo passwd root

# Change user password
sudo passwd khaled_kherfan
```

**Why?** Strong password policies prevent brute-force attacks and ensure passwords are regularly updated.

### 8. SSH Configuration

**Install OpenSSH server:**
```bash
sudo apt-get install openssh-server
```

**Configure SSH (/etc/ssh/sshd_config):**
```bash
sudo nano /etc/ssh/sshd_config
```

Modify/add these lines:
```
Port 4242
PermitRootLogin no
```

**Restart SSH service:**
```bash
sudo systemctl restart ssh
sudo systemctl enable ssh
```

**Verify SSH is running:**
```bash
sudo systemctl status ssh
```

**Why?** Using a non-standard port reduces automated attacks, and disabling root login prevents direct administrative access.

### 9. Firewall Configuration (UFW)

**Install and configure UFW:**
```bash
# Install UFW
sudo apt-get install ufw

# Enable UFW
sudo ufw enable

# Allow SSH on port 4242
sudo ufw allow 4242

# Check status
sudo ufw status numbered
```

**Enable UFW on startup:**
```bash
sudo systemctl enable ufw
```

**Why?** A firewall creates a barrier between your server and potential threats, allowing only necessary traffic.

### 11. Monitoring Script (monitoring.sh)

**Create the monitoring script:**
```bash
sudo nano /usr/local/bin/monitoring.sh
```

**Script content:**
```bash
#!/bin/bash

# System architecture and kernel
ARCH=$(uname -a)

# Physical processors
PCPU=$(lscpu | grep "Socket(s):" | awk '{print $2}')

# Virtual processors
VCPU=$(nproc)

# Memory usage
MEM_USED=$(free -m | awk 'NR==2{print $3}')
MEM_TOTAL=$(free -m | awk 'NR==2{print $2}')
MEM_PERC=$(free -m | awk 'NR==2{printf "%.2f", $3/$2*100}')

# Disk usage
DISK_USED=$(df -h --total | grep total | awk '{print $3}')
DISK_TOTAL=$(df -h --total | grep total | awk '{print $2}')
DISK_PERC=$(df -h --total | grep total | awk '{print $5}')

# CPU load
CPU_LOAD=$(top -bn1 | grep "Cpu(s)" | awk '{print $2}' | cut -d'%' -f1)

# Last boot
LAST_BOOT=$(who -b | awk '{print $3, $4}')

# LVM check
LVM_USE=$(if [ $(lsblk | grep "lvm" | wc -l) -gt 0 ]; then echo "yes"; else echo "no"; fi)

# TCP connections
TCP_CONN=$(ss -t | grep ESTAB | wc -l)

# User log
USER_LOG=$(who | wc -l)

# Network - IP and MAC
IP=$(hostname -I | awk '{print $1}')
MAC=$(ip link show | grep "link/ether" | awk '{print $2}' | head -n1)

# Sudo commands
SUDO_CMD=$(journalctl _COMM=sudo | grep COMMAND | wc -l)

wall "
	#Architecture: $ARCH
	#CPU physical: $PCPU
	#vCPU: $VCPU
	#Memory Usage: $MEM_USED/${MEM_TOTAL}MB ($MEM_PERC%)
	#Disk Usage: $DISK_USED/$DISK_TOTAL ($DISK_PERC)
	#CPU load: $CPU_LOAD%
	#Last boot: $LAST_BOOT
	#LVM use: $LVM_USE
	#Connections TCP: $TCP_CONN ESTABLISHED
	#User log: $USER_LOG
	#Network: IP $IP ($MAC)
	#Sudo: $SUDO_CMD cmd
"
```

**Make script executable:**
```bash
sudo chmod +x /usr/local/bin/monitoring.sh
```

**Configure cron job:**
```bash
sudo crontab -e
```

Add this line:
```
*/10 * * * * /usr/local/bin/monitoring.sh
```

**Why?** Automated monitoring provides real-time system information and helps detect anomalies or security issues.

### 12. SSH Access from Host Machine

**Configure Port Forwarding in VirtualBox:**
1. Shut down the VM
2. Go to Settings → Network → Adapter 1 (NAT)
3. Click "Port Forwarding"
4. Add new rule:
   - Name: SSH
   - Protocol: TCP
   - Host Port: 4242
   - Guest IP: 10.0.2.15
   - Guest Port: 4242
5. Click OK and start the VM

**Connect from host:**
```bash
# Windows PowerShell or Linux/Mac Terminal
ssh khaled_kherfan@127.0.0.1 -p 4242
```

**Why?** Port forwarding allows SSH access to the VM from the host machine without requiring a Host-Only adapter.

**Why?** The signature proves the VM hasn't been modified after submission.

## Resources

### Tutorials
- [How to Set Up SSH Keys on Debian](https://www.digitalocean.com/community/tutorials/how-to-set-up-ssh-keys-on-debian-11)
- [Understanding sudo and sudoers](https://www.sudo.ws/docs/man/sudoers.man/)
- [Cron Job Tutorial](https://www.cyberciti.biz/faq/how-do-i-add-jobs-to-cron-under-linux-or-unix-oses/)

### AI Usage
AI was used for:
- **Explaining security concepts**: Clarified the purpose of AppArmor, UFW, and password policies
- **Documentation review**: Verified that all project requirements were met

## Project Design Choices

### Operating System: Debian vs Rocky Linux

**Choice: Debian**

**Pros of Debian:**
- More beginner-friendly with extensive documentation
- Larger community support
- APT package manager is straightforward and well-documented
- AppArmor is simpler to configure than SELinux
- Recommended for newcomers to system administration

**Cons of Debian:**
- Less commonly used in enterprise environments compared to RHEL-based systems
- May lack some cutting-edge features found in other distributions

**Pros of Rocky Linux:**
- Enterprise-grade, RHEL-compatible (common in corporate environments)
- SELinux provides more granular security controls
- Better for those planning to work with enterprise Linux systems

**Cons of Rocky Linux:**
- Steeper learning curve, especially for beginners
- SELinux configuration is more complex
- Less straightforward package management with DNF/YUM

### Security: AppArmor vs SELinux

**AppArmor (Debian):**
- Path-based access control (easier to understand)
- Simpler configuration with profile-based approach
- Lower learning curve
- Sufficient for most standard security needs

**SELinux (Rocky):**
- Label-based access control (more comprehensive)
- More granular security policies
- Steeper learning curve but more powerful
- Industry standard in enterprise environments

### Firewall: UFW vs firewalld

**UFW (Uncomplicated Firewall - Debian):**
- Simplified interface for iptables
- Very user-friendly syntax
- Perfect for straightforward firewall rules
- Command: `sudo ufw allow 4242`

**firewalld (Rocky):**
- More feature-rich with zone-based management
- Dynamic firewall management (no restart required)
- Better for complex network configurations
- Command: `sudo firewall-cmd --add-port=4242/tcp --permanent`

### Virtualization: VirtualBox vs UTM

**VirtualBox:**
- Cross-platform (Windows, Linux, macOS Intel)
- Mature and stable
- Extensive documentation and community support
- Free and open-source

**UTM (Mac M1/M2):**
- Designed for Apple Silicon architecture
- Required for ARM-based Macs
- Uses QEMU backend
- Growing but smaller community compared to VirtualBox

**Choice: VirtualBox** (standard choice unless using Apple Silicon)

### Partitioning Strategy

**Chosen Layout:**
```
/boot - 500MB (unencrypted)
LVM encrypted volume:
  / (root) - 2.5GB
  swap - 1GB  
  /home - remaining space
```

**Rationale:**
- `/boot` must be unencrypted for the bootloader to access kernel files
- Root partition sized for system files and packages
- Swap for memory management
- Separate `/home` allows easy backup and system reinstall without losing user data
- Encryption protects sensitive data if the disk is physically compromised

### User Management Strategy

**Approach:**
- Dedicated user account (not root) for daily operations
- User belongs to both `user42` and `sudo` groups
- Root login disabled via SSH
- Strong password policy enforced for all accounts

**Why:**
- Follows principle of least privilege
- Reduces risk of accidental system damage
- Provides accountability through user-specific logs
- Meets security best practices

### Services Configuration

**Installed Services:**
1. **SSH (OpenSSH)**: Remote administration on port 4242
2. **UFW**: Host-based firewall
3. **AppArmor**: Mandatory access control
4. **sudo**: Privilege escalation with logging

**Why these services:**
- Minimal installation reduces attack surface
- Each service serves a specific security or administrative purpose
- No unnecessary services running (no web server, database, etc.)

## Common Issues and Solutions

### Issue 1: Network Not Working After Reboot
**Solution:** Network configuration is not persistent. Either configure networking through `/etc/network/interfaces` or create a startup script.

### Issue 2: SSH Connection Timeout
**Solution:** Use port forwarding in VirtualBox NAT settings instead of Host-Only adapter.

### Issue 3: "Command not found" for sudo
**Solution:** You're not logged in as root or sudo user. Use `su -` to switch to root first.

### Issue 4: Monitoring script not running every 10 minutes
**Solution:** Check cron syntax and ensure script has execute permissions (`chmod +x`).

## Verification Commands

**Check hostname:**
```bash
hostname
```

**Check users and groups:**
```bash
getent passwd khaled_kherfan
groups khaled_kherfan
```

**Check password policy:**
```bash
sudo chage -l khaled_kherfan
```

**Check SSH configuration:**
```bash
sudo grep "Port\|PermitRootLogin" /etc/ssh/sshd_config
```

**Check UFW status:**
```bash
sudo ufw status verbose
```

**Check AppArmor:**
```bash
sudo aa-status
```

**Check sudo configuration:**
```bash
sudo cat /etc/sudoers.d/sudo_config
```

**Check LVM:**
```bash
lsblk
sudo lvdisplay
```
