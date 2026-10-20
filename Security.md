On this page you can find information on security measures for EspoCRM.

* [Introduction](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Security#introduction)
* [SSH best practices](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Security#ssh-best-practices)
* [User management](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Security#user-management)
* [EspoCRM security measures](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Security#espocrm-security-measures)
* [Server security measures](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Security#server-security-measures)
* [Set up backup schedule for VM](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Security#set-up-backup-schedule-for-vm)
* [Automated security updates to VM](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Security#automated-security-updates)
* [Container image updates (nginx, MariaDB)](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Security#container-image-updates)

# Introduction

The recommendations on this page are a collection of our own learnings and several penetration tests conducted over the years. While it's always a good idea to implement these measures, <ins>**they are strictly mandatory for production instances**</ins>; please review <ins>**every section**</ins> of this page carefully when setting a production instance up.

# SSH best practices

## Logging in
Many configuration and security measures will require you to login into the VM hosting EspoCRM. This is usually done via SSH from terminal or a dedicated client like PuTTY. SSH access constitutes a risk because it might be exploited by bad actors, therefore it must be secured. Under the `Network settings` of the VM, in Azure Portal:
* Make sure that there's no `inbound port rule` allowing any IP to SSH into the VM (`Source`: `Any` and `Protocol`: `TPC`).
* If you need to SSH and the instance is still being developed / not in production, allow-list your IP by adding a dedicated inbound port rule; this is still risky, as a bad actor can impersonate your IP, a.k.a. [IP spoofing](https://www.cloudflare.com/learning/ddos/glossary/ip-spoofing/). Once you're done, delete the port rule.
* If you need to SSH and the instance is already in production,  use **Bastion** to login into the VM (`Connect` > `Bastion`); if it's not setup already, ask your Data Specialist to help you set it up. See also [our internal Bastion docs](https://github.com/rodekruis/dev-internal-documentation/blob/main/shared/azure-bastion.md).

## Usage of sensitive credentials
Avoid entering passwords directly in command-line prompts. Commands executed in the shell are often stored in the bash history (or similar), which may expose sensitive credentials.

Instead, use more secure alternatives such as:
- Environment variables for passing credentials
- Dedicated tools or clients when interacting with services (e.g., MySQL Workbench, DBeaver for databases)

This reduces the risk of unintentionally storing or exposing passwords through shell history logs.

Additionally, it is always recommended to use a password manager (eg. Bitwarden)

# User management

Stolen, weak, or reused user credentials are the most simple and exploited security risk. Proper user management is key to mitigate this risk.
* We always recommend **Single Sign-On (SSO)**, linked to Microsoft Entra ID (see [here how to set it up](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Administration#single-sign-on-active-directory)). This ensures that all organizational security measures (2FA, password changes, etc.) are enforced, and that users who leave the organization cannot login anymore.
* If that is not possible, we recommend to [automatically deactivate users who haven't logged in in a while](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Customization#deactivate-users-who-havent-logged-in).
* We always recommend to use personal accounts, and not generic ones, both for normal users and admins.
* We always recommend to enforce 2-Factor Authentication (2FA) on all users (see below how to).

Often, we (510) have an admin account on EspoCRM instances owned by other NS's. This too constitutes a risk. Our way of working is:
* We don't use generic, 510-wide admin accounts, only personal accounts protected by 2FA.
* We inactivate our personal accounts after the instance is handed over and the project is closed; in practice, since having admin access might be needed to measure some impact indicators, we inactivate the accounts after the project impact evaluation is completed.
* If a NS asks for level 3 support, we ask them to re-activate our personal accounts.

# EspoCRM security measures

For recommendations from EspoCRM itself, please refer [here](https://docs.espocrm.com/administration/config-params/#brute-force-prevention-for-ip-address). Additionally, the following is advised.

### Enforce short session timeout, strong passwords and 2FA

First and foremost: every admin account must have 2-Factor Authentication (2FA) enabled.

In `Administration` > `Authentication` select:
* Auth Token Max Idle Time (hours): 4
* Enable 2FA: yes
* Force regular users to set up 2FA: yes
* Length of generated passwords: 15
* Minimum password length: 15
* Number of letters required in password: 2
* Password must contain letters of both upper and lower case: yes
* Number of digits required in password: 1

### Set up user roles with no right to disable 2FA

When setting up roles, make sure that users are not able to disable mandatory 2FA:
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

# Server security measures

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

> [!WARNING]
> The Maintenance Configuration patches through the Azure Linux patch extension, which never runs
> `apt-get autoremove`. Superseded kernel packages therefore accumulate until the disk fills up, at which point `apt upgrade` itself starts
> failing. Schedule an independent cleanup:
>
> ```bash
> sudo tee /etc/systemd/system/apt-autoremove.service >/dev/null <<'EOF'
> [Unit]
> Description=Purge orphaned packages and obsolete kernels
>
> [Service]
> Type=oneshot
> Environment=DEBIAN_FRONTEND=noninteractive
> ExecStart=/usr/bin/apt-get -y autoremove --purge -o DPkg::Lock::Timeout=600
> EOF
>
> sudo tee /etc/systemd/system/apt-autoremove.timer >/dev/null <<'EOF'
> [Unit]
> Description=Weekly apt autoremove
>
> [Timer]
> OnCalendar=Sun *-*-* 04:00:00
> Persistent=true
> RandomizedDelaySec=30m
>
> [Install]
> WantedBy=timers.target
> EOF
>
> sudo systemctl daemon-reload
> sudo systemctl enable --now apt-autoremove.timer
> ```

# Container image updates

The automated security updates above patch the **VM's own operating system** only. EspoCRM runs in Docker containers, and every container brings its own operating system and packages: Debian in nginx, Ubuntu in MariaDB, Debian in the EspoCRM image. These are **not** touched by the VM's updates. They only change when a newer image is pulled and the container is recreated. Without that, a container can run the same image for years while the VM itself is fully patched.

We found this the hard way in October 2026. A security scan (Orca) flagged High nginx and OpenSSL vulnerabilities on an instance whose VM was fully up to date, because its nginx container still ran an image from October 2024. See **The upgrade also upgrades MariaDB and nginx — pin them first** on the [Administration](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Administration#the-upgrade-also-upgrades-mariadb-and-nginx--pin-them-first) page.

What updates which part:

| Part | Kept up to date by | How often |
|---|---|---|
| VM operating system | [Automated security updates](#automated-security-updates) (Azure) | Weekly |
| nginx, MariaDB and certbot images | `espocrm-image-refresh` timer (this section) | Weekly |
| EspoCRM image and extensions | An EspoCRM upgrade (`/upgrade-espocrm` skill, or the manual steps on the Administration page) | See [Maintenance](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Maintenance) |

## What the refresh does

[`espocrm-image-refresh`](https://github.com/rodekruis/EspoCRM-knowledge-base/tree/main/scripts/image-refresh) is scheduled every Sunday at 05:00 UTC, nominally after the OS updates and autoremove cleanup above. This does **not** guarantee that jobs cannot overlap: long-running work and persistent timers catching up after a reboot can coincide. It:
- pulls **only** the nginx, MariaDB and certbot images. It never touches the EspoCRM image: that image follows the floating `espocrm/espocrm:fpm` tag, so pulling it would be an unattended EspoCRM upgrade;
- recreates a container only when its image actually changed;
- for MariaDB, first takes a database dump and checks it is complete (the last 4 are kept in `/var/backups/espocrm-db/`). After the switch it waits for the automatic `mariadb-upgrade`, then checks every EspoCRM table;
- checks the site afterwards: Settings and I18n return 200, every front-end file of the login page loads, and `app-check` passes;
- **rolls nginx back automatically** if that check fails. MariaDB can't be rolled back automatically (it doesn't support downgrades): if the check fails the run is marked failed and the dump is kept for manual recovery;
- does nothing while maintenance mode is on or cron is disabled, so it never interferes with an upgrade in progress;
- **refuses to run** unless nginx and MariaDB are pinned to release lines and `MARIADB_AUTO_UPGRADE` is set — see the prerequisite below.

The site is unreachable for about 10 seconds when nginx is recreated, and for 20–60 seconds when MariaDB is. That only happens in a week when a new image was published.

## Install

**Memory safety prerequisite:** follow [Memory safety during upgrades and scans](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Administration#memory-safety-during-upgrades-and-scans) before testing or enabling maintenance jobs on another instance. The current refresh script has **no RAM preflight or configured memory limits**, and its lock only prevents another copy of itself, not OS maintenance or manual upgrades. Do not treat enabling the timer as proof of resource safety. Establish and monitor headroom during a supervised representative run before enabling unattended operation; a no-change run does not exercise backup or container-replacement peaks. On OOM or sustained pressure, investigate before retrying.

**Prerequisite:** in `/var/www/espocrm/docker-compose.yml`, pin nginx and MariaDB to a **supported release line**, and let MariaDB upgrade itself:
```yaml
  espocrm-db:
    image: mariadb:11.8          # a supported LTS line, check https://endoflife.date/mariadb
    environment:
      MARIADB_AUTO_UPGRADE: "1"

  espocrm-nginx:
    image: nginx:stable
```
With `mariadb:latest` or plain `nginx`, a weekly pull could jump to a new major version, so the script refuses to run. With an exact version such as `nginx:1.27.2` it has nothing to update. If the MariaDB line you are on is end-of-life, move to an LTS line first, as described under **The upgrade also upgrades MariaDB and nginx — pin them first** on the Administration page.

Then install and enable the timer:
```bash
base=https://raw.githubusercontent.com/rodekruis/EspoCRM-knowledge-base/main/scripts/image-refresh
sudo curl -fsSL -o /usr/local/sbin/espocrm-image-refresh "$base/espocrm-image-refresh"
sudo chmod 755 /usr/local/sbin/espocrm-image-refresh
sudo curl -fsSL -o /etc/systemd/system/espocrm-image-refresh.service "$base/espocrm-image-refresh.service"
sudo curl -fsSL -o /etc/systemd/system/espocrm-image-refresh.timer "$base/espocrm-image-refresh.timer"
sudo systemctl daemon-reload
sudo systemctl enable --now espocrm-image-refresh.timer
```

Run it once by hand to check it works on your instance. It should end with `done: all healthy`:
```bash
sudo systemctl start espocrm-image-refresh.service
sudo journalctl -u espocrm-image-refresh --since -15min --no-pager
```

## Check it is working

```bash
systemctl list-timers espocrm-image-refresh.timer apt-autoremove.timer   # both should show a next run
sudo journalctl -u espocrm-image-refresh --since -14d --no-pager | grep -E 'done:|REFUSING|FAILED'
systemctl --failed                                                        # a failed refresh shows up here
```
If a run reports `FAILED`, the log says what was checked and kept. For nginx the previous image is already back in place. For MariaDB the dump in `/var/backups/espocrm-db/` is your recovery point.

## Once a year

A release line doesn't last forever. MariaDB lines reach end-of-life, and `nginx:stable` moves to the next stable branch every spring (which this timer follows automatically). Once a year, check https://endoflife.date/mariadb and move `espocrm-db` to a supported LTS line if needed — a database engine upgrade, see the Administration page.
