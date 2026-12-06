*This project has been created as part of the 42 curriculum by tireis*

# Born2BeRoot

## Description

Born2BeRoot is a system administration project from the 42 curriculum. The goal is to create and configure a secure virtual machine using strict rules for system security, user management, password policies, SSH access, firewall configuration and system monitoring.

For this project, I chose **Debian 13.6 (Trixie)** as the operating system and **Oracle VirtualBox** as the virtualization software.

The system runs without a graphical user interface. All administration and configuration tasks are performed through the command line.

### Operating System: Debian vs Rocky Linux

I chose Debian because it is stable, lightweight, well documented and has a large software repository. It is also suitable for server environments and provides tools such as AppArmor and UFW.

Rocky Linux is another suitable choice. It is designed to be compatible with Red Hat Enterprise Linux and is commonly used in enterprise environments. It uses SELinux and firewalld by default.

**Debian advantages:**
- Large community and extensive documentation.
- Lightweight installation.
- Simple package management with APT.
- AppArmor and UFW are available.

**Debian disadvantages:**
- Packages can be older than in some other distributions.
- Less directly aligned with the Red Hat ecosystem.

**Rocky Linux advantages:**
- Enterprise-oriented distribution.
- RHEL compatibility.
- SELinux and firewalld integration.

**Rocky Linux disadvantages:**
- Different package management system (DNF).
- Can require more familiarity with the Red Hat ecosystem.

## System Design and Configuration

### Virtualization: VirtualBox vs UTM

I used Oracle VirtualBox to create and run the virtual machine.

VirtualBox is a cross-platform virtualization solution that allows users to create virtual machines with configurable hardware, storage and network settings.

UTM is another virtualization solution, mainly used on macOS. It uses Apple's virtualization framework or QEMU, depending on the configuration.

VirtualBox was chosen because it is cross-platform, easy to configure and provides convenient virtual networking and storage management.

### Partitioning and Encryption

The system uses LUKS encryption combined with Logical Volume Manager (LVM).

The partition structure is:

- `/dev/sda1`: ext4 partition mounted at `/boot`.
- `/dev/sda5`: encrypted LUKS partition.
- Inside the encrypted partition: an LVM physical volume.
- Volume group: `tireis42-vg`.
- Logical volume `root`: mounted at `/`.
- Logical volume `swap_1`: used as swap space.

LUKS protects the data inside the encrypted container. LVM provides flexible management of logical volumes inside the encrypted device.

### AppArmor vs SELinux

AppArmor is a Linux security module that restricts programs according to application-specific security profiles. It controls which files and resources an application can access.

SELinux is another Linux security module. It uses a label-based mandatory access control system to define permissions for processes and resources.

For this project, AppArmor was chosen because it is integrated into Debian and is relatively straightforward to manage.

AppArmor is enabled and configured to start automatically.

### Firewall: UFW vs firewalld

UFW is enabled at system startup, ensuring that the firewall rules remain active after reboot.

firewalld is commonly used on Red Hat-based distributions and provides dynamic firewall management through zones and services.

I chose UFW because it is easy to configure and sufficient for the security requirements of this project.

The firewall is enabled with:
- Default incoming policy: DENY.
- Default outgoing policy: ALLOW.
- Only incoming port 4242 is allowed.

### SSH

OpenSSH is installed and configured to use port `4242` instead of the default port `22`.

The following security settings are applied:

- SSH listens on port 4242.
- Direct root login via SSH is disabled (`PermitRootLogin no`).
- Normal users can connect through SSH.

### Installed Services

The system uses a minimal set of services required for the project:

- OpenSSH for remote administration.
- UFW for firewall management.
- AppArmor for mandatory access control.
- Cron for scheduled execution of the monitoring script.

No graphical user interface or unnecessary server services are installed.

### User and Group Management

The main user is `tireis`.

The user belongs to the `sudo` and `user42` groups and can execute administrative commands using sudo.

The hostname of the virtual machine is `tireis42`.

During peer evaluation, a new user will be created and assigned to a separate group as required.

### Password Policy

The password policy is configured using `libpam-pwquality` and the system password aging configuration.

The rules include:

- Minimum password length of 10 characters.
- At least one uppercase letter.
- At least one lowercase letter.
- At least one digit.
- No more than three consecutive identical characters.
- Passwords cannot contain the username.
- Passwords must differ from the previous password by at least seven characters (except for root, as specified by the project).
- Password expiration after 30 days.
- Minimum of 2 days between password changes.
- Warning 7 days before expiration.

### Sudo Configuration

Sudo is configured with the following security settings:

- Maximum of 3 password attempts.
- Custom message for incorrect passwords.
- Input and output logging enabled.
- Sudo logs stored in `/var/log/sudo/`.
- TTY requirement enabled.
- Restricted `secure_path`.

These settings help improve accountability and control over administrative commands.

## Monitoring

A Bash script named `monitoring.sh` is located at:

`/usr/local/bin/monitoring.sh`

It displays system information using `wall`.

The script reports:

- Operating system architecture and kernel version.
- Number of physical CPUs.
- Number of virtual CPUs.
- Available RAM and memory usage percentage.
- Available disk space and disk usage percentage.
- CPU utilization.
- Last system reboot.
- LVM status.
- Active connections.
- Logged-in users.
- IPv4 address and MAC address.
- Number of sudo commands.

Cron is used to execute the script automatically:

- `@reboot`: executes the script when the system starts.
- `*/10 * * * *`: executes the script every 10 minutes.

## Instructions


### Useful Commands
**1. System**
* **Check the Firewall (UFW):** `sudo ufw status`.
* **Check the SSH Service:** `sudo systemctl status ssh`.
* **Verify SSH Port:** `sudo ss -tunlp | grep ssh`.
* **Verify AppArmor:** `sudo aa-status | grep apparmor`.
* **Verify Operating system:** `cat /etc/os-release`
* **Audit Sudo Logs:** `sudo ls -la /var/log/sudo/` or `sudo cat /var/log/sudo/sudo.log`.
* **Check Password Aging Policy:** `sudo chage -l tireis`.
* **Check LVM Status:** `lsblk`.
* **Check PVs, VGs, LVs:** `sudo pvs ; sudo vgs ; sudo lvs `
* **Check Password Requires:** `sudo vim /etc/pam.d/common-password` or `/etc/login.defs` or `sudo vim /etc/security/pwquality.conf`
* **Sudo Configuration:** `sudo visudo -f /etc/sudoers.d/sudo_config`.
* **Check using SSH as root:** `sudo vim /etc/ssh/sshd_config`.
* **Check port:** `sudo grep -i "^Port" /etc/ssh/sshd_config`

**2. User and Group Management**
* **Create a new user:** `sudo adduser <new_username>`.
* **Create a new group:** `sudo addgroup <group_name>`.
* **Change password:** for root user: `sudo passwd`, your user password `passwd`, change password for other user `sudo passwd <username>`.
* **Check your user's groups:** `groups tireis` or `getent group sudo user42`.
* **Assign the new user to the group:** `sudo usermod -aG <group_name> <new_username>`.
* **Verify group assignment:** `groups <new_username>`.
* **Change to root:** `su -`

**3. Hostname Management**
* **Check current hostname:** `hostnamectl`.
* **Change the hostname:** `sudo hostnamectl set-hostname <new_hostname>`.
  *(also edit `/etc/hosts` using `sudo vim /etc/hosts` to update).*
* **Reboot system to verify changes:** `sudo reboot`.

**4. UFW (Firewall) Management**
* **List active rules:** `sudo ufw status numbered`.
* **Add rule for port:** `sudo ufw allow <port_number>`.
* **Delete rule for port:** `sudo ufw delete allow <port_number>` or `sudo ufw delete <rule_number>`.

**5. Cron & Script Management**
* **Access the scheduled tasks:** `sudo crontab -e`.
* **Script:** `sudo cat /usr/local/bin/monitoring.sh`or execute `sudo bash /usr/local/bin/monitoring.sh`

### Connecting to the Virtual Machine

The virtual machine uses VirtualBox NAT port forwarding:

- Host port: `2222`
- Guest port: `4242`

To connect from the host machine:

```bash
ssh tireis@localhost -p 2222
```

### Checking the Firewall

```bash
sudo ufw status
```

### Checking SSH

```bash
sudo systemctl status ssh
```

### Checking AppArmor

```bash
sudo aa-status
```

### Checking Cron

```bash
sudo crontab -l
sudo systemctl status cron
```

### Running the Monitoring Script

```bash
sudo /usr/local/bin/monitoring.sh
```

## Resources

The following resources were used to understand and configure the system:

- Debian documentation: https://www.debian.org/doc/
- Debian Administrator's Handbook: https://debian-handbook.info/
- VirtualBox documentation: https://www.virtualbox.org/manual/
- OpenSSH manual: https://man.openbsd.org/sshd_config
- UFW documentation: https://manpages.debian.org/ufw
- AppArmor documentation: https://apparmor.net/
- LUKS documentation: https://gitlab.com/cryptsetup/cryptsetup
- Linux manual pages: https://man7.org/linux/man-pages/

## Use of Artificial Intelligence

Artificial intelligence tools, including ChatGPT, were used as learning and support tools during this project.

They helped with:
- Understanding Linux commands and system administration concepts.
- Troubleshooting configuration problems.
- Understanding password policies, PAM, sudo, SSH, UFW and AppArmor.
- Developing and understanding the monitoring script.
- Reviewing configurations and preparing for the evaluation.

AI-generated suggestions were reviewed, tested and adapted in the virtual machine. The purpose was to understand the configuration and be able to explain the decisions and commands during the evaluation.
