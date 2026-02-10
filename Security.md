On this page you can find information on security measures for EspoCRM

## Table of Contents
* [Introduction](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Security#introduction)
* [User management](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Security#user-management)
* [EspoCRM security measures](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Security#espocrm-security-measures)
* [Server security measures](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Security#server-security-measures)
* [Setup Access to VM with Jumpbox](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Security#setup-access-to-vm-with-jumpbox)
* [Set up backup schedule for VM](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Security#setting-up-backup-schedule-for-vm)
* [Automated security updates to VM](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Security#automated-security-updates)

# Introduction

The following recommendations follow two dedicated EspoCRM penetration tests (see [here](https://rodekruis.sharepoint.com/sites/510-Team/_layouts/15/guestaccess.aspx?share=Eeg1Sf1COPREqHhyVOxMOtYBPVHY-WRSW60oUeMhRpXwZg&e=paiyBC) and [here](https://github.com/user-attachments/files/15511591/PRAUDIT_IFRC_Digital_Engagement_Hub_security_test_20240530.xlsx)) and a [server hardening assessment](https://rodekruis.sharepoint.com/sites/510-Team/_layouts/15/guestaccess.aspx?share=EZ6wHkeflb9NhCDzQgRCCb8BfG6pOp5h2f2lIHxNP-ZMrw&e=NEUHrR), see those documents for the rationale and more details.

# User management

# EspoCRM security measures

### Enforce short session timeout, strong passwords and 2FA

In `Administration` > `Authentication` select:
* Auth Token Max Idle Time (hours): 4
* Enable 2-Factor Authentication: yes
* Force regular users to set up 2FA: yes
* Length of generated passwords: 10
* Minimum password length: 10
* Number of letters required in password: 2
* Password must contain letters of both upper and lower case: yes
* Number of digits required in password: 1

### Set up user roles with no right to disable 2 factor authentication

When setting up roles, make sure that users are not able to disable mandatory 2 factor authentication:
* Within the role
* Under `Field Level`
* Go to entity `Users`
* Set `Type` to Read -> no

Extra information: If this is not done, users can disable 2FA from their user page. If `Force regular users to set up 2FA` is set to `yes` (as above), when the user logs out and logs in again, (s)he is enforced to set up 2FA. Still, this means that in the meanwhile 2FA is disabled for that user.

### Disable iframe dashlet to prevent XSS attack

```bash
sudo rm /var/www/espocrm/data/espocrm/application/Espo/Resources/metadata/dashlets/Iframe.json
sudo /var/www/espocrm/command.sh rebuild
```

### Enable security headers

Open the `config-internal.php` file
```bash
sudo nano /var/www/espocrm/data/espocrm/data/config-internal.php
```
and check if the following is already in this file and if not, add the appropriate lines:
```php
'clientSecurityHeadersDisabled' => false,
'clientCspDisabled' => false,
'clientCspScriptSourceList' => [
   0 => 'https://maps.googleapis.com'
 ],
'clientStrictTransportSecurityHeaderDisabled' => false,
'clientXFrameOptionsHeaderDisabled' => false,
```

### Disable SVG upload (stored cross-site scripting)

Open the `image.json` file
```bash
sudo nano /var/www/espocrm/data/espocrm/application/Espo/Resources/metadata/app/image.json
```
and remove `image/svg+xml` from the list of `allowedFileTypeList`
```
{
    "allowedFileTypeList": [
        "image/jpeg",
        "image/png",
        "image/gif",
        "image/webp",
        "image/avif"
    ],
    ...
```

### Server security measures

#### Restrict permissions on server files

```bash
sudo chmod 600 /etc/ssh/sshd_config
sudo chmod 600 /etc/at.deny
sudo chmod 600 /etc/crontab
sudo chmod 600 /var/log/*
sudo chmod 700 /etc/cron.daily
sudo chmod 700 /etc/cron.hourly
sudo chmod 700 /etc/cron.weekly
sudo chmod 700 /etc/cron.monthly
sudo chmod 750 /home/*
```

#### Install auditd

```bash
sudo apt install -y auditd audispd-plugins
sudo systemctl --now enable auditd
```

If the above commands do not work, update apt-get first:
```bash
sudo apt-get update
```

Edit `/etc/default/grub` for automatic startup and logging space:
```bash
sudo nano /etc/default/grub
```

Change the following:
```bash
GRUB_CMDLINE_LINUX="audit=1"
GRUB_CMDLINE_LINUX="audit_backlog_limit=8192"
```

Update grub2 configuration:
```bash
sudo update-grub
```

#### Install Chkrootkit (malware scanner)

```bash
sudo apt-get install -y chkrootkit
```

Run the malware scan:
```bash
sudo chkrootkit
```

#### Restrict SSH config

```bash
sudo nano /etc/ssh/sshd_config
```

Edit the following lines (uncomment by removing #):
```bash
Ciphers chacha20-poly1305@openssh.com,aes256-gcm@openssh.com,aes128-gcm@openssh.com,aes256-ctr,aes192-ctr,aes128-ctr 
MACs hmac-sha2-512-etm@openssh.com,hmac-sha2-256-etm@openssh.com,hmac-sha2-512,hmac-sha2-256
KexAlgorithms curve25519-sha256,curve25519-sha256@libssh.org,diffie-hellman-group14-sha256,diffie-hellman-group16-sha512,diffie-hellman-group18-sha512,ecdh-sha2-nistp521,ecdh-sha2-nistp384,ecdh-sha2-nistp256,diffie-hellman-group-exchange-sha256
X11Forwarding no
LogLevel VERBOSE
AllowTcpForwarding no
Compression no
MaxAuthTries 3
TCPKeepAlive no
AllowAgentForwarding no
LoginGraceTime 2m
MaxStartups 10:30:60
```

#### Restrict umask setting

```bash
sudo nano /etc/login.defs
```

Search for UMASK or USERGROUPS_ENAB with `ctrl + w` and edit:
```bash
UMASK 027
USERGROUPS_ENAB no
```

#### Configure journald

```bash
sudo nano /etc/systemd/journald.conf
```

Add:
```bash
Storage=persistent
```

# Setup Access to VM with Jumpbox

A jumpbox for a Virtual Machine is a secure gateway server that provides controlled access to other VMs within a network, often used for administrative tasks and enhanced security.

**Assumptions:** 
* you are using a Virtual Machine in Azure and have the correct permissions to change settings.
* you already have an existing jumpbox 

**To setup the Jumpbox for the specific VM:**

1. Go to the VM in Azure
2. Go to the Networking tab
3. Select the 'inbound port rule' with name 'SSH'
4. Change the following settings: 
   * Source: IP Addresses
   * Source IP addresses/CIDR ranges: JUMP_IP_ADDRESS
   * Source port ranges: *
   * Destination: Any
   * Service: SSH
   * Action: Allow
   * Priority: 300
   * Description (optional): Jumpbox
5. You can check if the connection is now blocked by trying to login the VM via SSH with the VMs IP address. This should not be possible. 

**Access the VM via Jumpbox:**

1. To access the VM with the jumpbox, go to your preferred SSH-client ([PuTTY](https://www.putty.org/) for example) and login with:
```bash
# Connect to jumpbox
ssh <YOUR_USERNAME>@<JUMP_IP_ADDRESS>
```

2. Go to [https://microsoft.com/devicelogin](https://microsoft.com/devicelogin) and enter `<YOUR_ONE_TIME_CODE>` to authenticate. Follow the verification process and hit 'enter' in the SSH-client when ready.

3. Now you can enter the VM of your choice:
```bash
ssh <USER>@<VM_IP_ADDRESS>
```
(user is usually `espoadmin`) and the relevant password.

---


# Set up backup schedule for VM

- Navigate to the VM in Azure Portal
- In the left menu navigate to "Backup"

![image](https://github.com/rodekruis/EspoCRM-knowledge-base/assets/62642010/fd6f0ef1-770d-4099-af95-1f2dae882861)
- First select a Recovery Services Vault. Note that you do not always have to create a new vault. Look in the dropdown list if
  there is a vault in which you could store the backups. If not, select "Create new"
- If "Create new" give your vault a sensible name and select the Resource Group the VM is also stored in
- Choice a Policy sub type
     - Trusted Azure VM's cannot be backed up using the Standard Policy sub type
-  Decide how often you want to make a backup. If this does not correspond to the described Policy Details (below on page) then create a new policy.
     - Give your new policy a sensible name
     - Define the interval at which backups should be created
     - "Retain instant recovery snapshot(s) for" can be left to 7 days
     - "Retention of daily backup point For" can be left to 30 days
     - The rest can be left blank
-  Review the Policy Details
-  If everything looks okay then finalize with "Enable backup"
-  This will immediately deploy the new resources and start making an initial backup


# Automated security updates

How to configure automated Linux security updates in a VM hosting EspoCRM.

- From the [Azure Portal](https://portal.azure.com/), select your VM > `Operations` > `Updates` > `Update settings`.
- Under `Patch orchestration` select `Customer Managed Schedules` then `Save`.
- From the Maintenance Configuration [`weekly-security-updates`](https://portal.azure.com/#@rodekruis.onmicrosoft.com/resource/subscriptions/b2d243bd-7fab-4a8a-8261-a725ee0e3b47/resourceGroups/510Global/providers/Microsoft.Maintenance/maintenanceConfigurations/weekly-security-updates/overview), select `Settings` > `Resources` > `+ Add` > your VM > `Ok`.
**Critical security updates will be installed each Sunday, at midnight CET (UTC+01:00)**.

If Maintenance Configuration is not already configured, follow these steps first:
1. Go to Azure Marketplace and create a new Maintenance Configuration
2. Give it a sensible name; Maintenance scope: Guest (Azure VM, Arc-enabled VMs/servers); Reboot setting: Reboot if required
3. Add a schedule: for example repeating every sunday night with a maintenance window of 3h55m. 
