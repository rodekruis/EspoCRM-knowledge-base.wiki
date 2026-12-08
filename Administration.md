On this page you can find information on:
* [Advanced Pack](#advanced-pack)
* [Setting binary logs expiry policy](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Administration#setting-binary-logs-expiry-policy)
* [Disable binlogs through docker compose file](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Administration#disable-binlogs-through-docker-compose-file)
* [Setting the GET api limit](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Administration#setting-the-get-api-limit)
* [Access logs via SSH (Putty)](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Administration#access-logs-via-ssh-putty)
* [Renew SSL certificate](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Administration#renew-ssl-certificate)
* [Renew SSL database certificate](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Administration#renew-ssl-database-certificate)
* [Single Sign On Active Directory](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Administration#single-sign-on-active-directory)
* [Set up the outbound email configuration](#set-up-outbound-email-configuration)
* [Increase disk size](#increase-disk-size)
* [Performance tweaking](#performance-tweaking)
* [Upgrade EspoCRM version](#upgrade-espocrm-version)
* [Clean the database](#cleaning-mysql-database)
* [Monitoring and alerts](#monitoring-and-alerts)

# Advanced Pack
The Advanced Pack can be installed following these steps:
1. Buy the [Advanced Pack](https://www.espocrm.com/extensions/advanced-pack/) **with [the Red Cross discount](https://github.com/rodekruis/DEH/blob/main/docs/deployment/espo/espo-advanced-pack.md)**.
2. It will be available on the [EspoCRM Portal](https://portal.espocrm.com/)
3. At "Product Releases" on the Home page, Download the desired version of the Advanced Pack
4. In your EspoCRM instance, go to "Administration" > "Extensions"
5. Upload the file that was downloaded from the EspoCRM Portal

NB. For updating the Advanced Pack, follow step 2 to 5.

## Revert back to previous version Advanced Pack
If you tried to upgrade to a newer Avanced Pack, but need to revert back to your older version, do the following:
- Check that at `/var/www/espocrm/data/espocrm` the zip files of the advanced packages are stored
- Enter the container with `docker exec -it espocrm /bin/bash`
- Make sure you're situated in `var/www/html`
- Uninstall newer Advanced Pack version with `php command.php extension -u --file=<advanced-pack-x.x.x.zip> --name="Advanced Pack"`
- Install older Advanced Pack version with `php command.php extension --file=<advanced-pack-x.x.x.zip>`
- Check if your automations (eg. flowcharts) are working correctly

# Setting binary logs expiry policy
The default retention rate of mysql binary logs is 30 days, which can result in large files. Therefore it is good practice to change this value.

Assuming the docker containers are running:

First check the current disk usage by running command
```
df -h
```


To change the binlog file, you will need to get the MySQL root password first from the dockercompose file:
```
cat /var/www/espocrm/docker-compose.yml
```
Then copy the root mysql password to be found as `MYSQL_ROOT_PASSWORD`

Next, go into the docker container of the mysql and execute bash:
```
sudo docker exec -ti espocrm-mysql /bin/bash
```
Then, execute as root:
```
mysql -u root -p
```

Fill in the root mysql password you copied in the first step, then:
```
SET PERSIST binlog_expire_logs_seconds=864000;
```
This will set the expiry date to 10 days: 10 days * 24 hours * 60 minutes * 60 seconds = 864000 seconds


If you want to save more space, and you are running a daily backup of the entire virtual machine (including the SQL) in Azure, then you can set the expiry date to 3 days: 3 days * 24 hours * 60 minutes * 60 seconds = 259200 seconds
```
SET PERSIST binlog_expire_logs_seconds=259200;
```

If you want to free up space you can purge old binlog files, by logging in to the mysql server

```
PURGE BINARY LOGS BEFORE '2023-01-01 00:00:00';
```

Exit the root of MySQL:
```
exit
```

You can always check how much space the bin logs are taking by going to:
```
cd /var/www/espocrm/data/mysql/data/ 
```

Then check the files in the folder and their size by doing:
```
ls -lh
```
## Preallocate disk space
As a contingency measure, it is adviced to preallocate disk space by creating a mock file with a certain size. The goal of this file is to have something you can delete once the drive is full. If not, you might need to manually delete the binlogs before you can restart the mysql container (you cannot start the container if there is not disk space to write to).
You can create this 500MB mock file by executing the following command in your home folder:
```
fallocate -l 500M testfile.img
```
Then, if needed, you can delete this file by
```
rm testfile.img
```

# Disable binlogs through docker compose file.
You can also disable the binary logging for the mysql container all together, please make sure you understand the risks.

If you want to disable binary logging, please change your docker-compose file `/var/www/espocrm/docker-compose.yml` accordingly under the command section like below.

```yml
  espocrm-mysql:
    image: mysql:8
    container_name: espocrm-mysql
    command:
      - '--default-authentication-plugin=mysql_native_password'
      - '--disable-log-bin'
      - '--skip-log-bin'
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: mysqlRootPassword
      MYSQL_DATABASE: espocrm
      MYSQL_USER: espocrm
      MYSQL_PASSWORD: mysqlPassword
    volumes:
      - ./data/mysql/data:/var/lib/mysql
    networks:
      - internal
```

Then recreate the containers by running `sudo docker-compose up -d` in `/var/www/espocrm/`.

Then test if if worked by executing `show variables like 'log_bin';` in the sql server.
Output should look like this:
```
mysql> show variables like 'log_bin';
+---------------+-------+
| Variable_name | Value |
+---------------+-------+
| log_bin       | OFF   |
+---------------+-------+
1 row in set (0.11 sec)
```

# Setting the GET api limit
The default api limit is 200 records, and the api does not support pagination. This is changend in the config.php file.

Go to your home espo folder (for dockerised installations its `/var/www/espocrm/data/espocrm`)

Go to the `data` folder

Then: `sudo nano config.php` (or any other type of editor)

Find `recordListMaxSizeLimit` and change the number to the desired numer

Close and save.

# Access logs via SSH (Putty)

The logs are useful to check for numerous reasons:
* Check errors related to API calls
* more to add..

In one of the newest [versions](https://github.com/espocrm/espocrm/issues/3047) of EspoCRM, you can access the logs via the admin UI, so the below docs are not necessary anymore

If you want to access logs via the VM, these can be accessed via the following steps:
1. Install Putty https://www.putty.org/
2. Open Putty and fill in Host Name (for example dchtest.510.global). Leave Port to 22 and Connection type to SSH.
3. Click on Open and a new window should appear
4. Fill in login credentials. The password will be invisible when you add this. You can paste the password by right-clicking on the password field. 
5. Navigate to /var/www/espocrm/data/espocrm/data/logs via:
First go up 2 directories and navigate to the folder containing the logs:
```
cd ../../var/www/espocrm/data/espocrm/data/logs
```
7. Use `ls` to see the list of available logs
8. Open specific log (for example 'espo-2022-12-15.log') by following command: 
`cat espo-2022-12-15.log`

Protip: you can get more descriptive logs by [enabling the debug mode](https://docs.espocrm.com/administration/troubleshooting/#debug-mode).

# Renew SSL Certificate

## Automatically

If EspoCRM is installed with a [Let's Encrypt SSL certificate](https://letsencrypt.org/), this can be renewed automatically with one command from the VM
```
sudo /var/www/espocrm/command.sh cert-renew
````
To run this command automatically every day, use [`systemd-run`](https://man.archlinux.org/man/systemd-run.1.en)
```
sudo systemd-run --no-ask-password --on-calendar=23:35 --unit=certbot-renew.service sudo /var/www/espocrm/command.sh cert-renew
```

## Manually

If EspoCRM is installed with a custom SSL certificate - e.g. from [DigiCert](https://www.digicert.com/) or another Certificate Authority (CA) - the renewal process needs to be executed manually. This is typically the case when EspoCRM is set up with a domain from the IFRC or a NS. In the following, we will assume that the domain admin is from another organization.

1. Access the virtual machine (VM) via SSH.
2. Generate a Certificate Signing Request (CSR) and Key file by running the following command:
```bash
openssl req -new -newkey rsa:2048 -nodes -keyout yourdomain.com.key -out yourdomain.com.csr
```
3. Copy both the generated CSR (`yourdomain.com.csr`) and Key (`yourdomain.com.key`) files to your local machine for backup.
4. Send the CSR file to the domain admin (e.g. IT manager of IFRC), so that they can generate an actual certificate through the Certificate Authority (CA).
5. Wait for the domain admin to send you (a link to download) the certificate, typically in `.pem` format.
5. [OPTIONAL] When downloading the `.pem` file, if given multiple server options, choose `nginx`.
8. Rename the `.pem` certificate received by the domain admin to `fullchain.pem`.
7. Rename the previously generated Key file (`yourdomain.com.key`) to `privkey.pem`. You will get a warning about changing the file type, ignore it.
9. Navigate to the following directory on the VM `/var/www/espocrm/data/nginx/ssl/cert` (if EspoCRM has been installed elsewhere, change the path accordingly)
10. Place the new `privkey.pem` and `fullchain.pem` in the `/var/www/espocrm/data/nginx/ssl/cert` folder on the VM.
> [!IMPORTANT]
> the certificate file (`fullchain.pem`) is uniquely linked to the CSR and Key files that you generated in step #2. If you repeat that step (e.g. because you loose the Key file), you must re-send the new CSR file to the domain admin, get a new certificate, and add it to EspoCRM together with the new Key file.
11. Run the following command to restart EspoCRM
```bash
sudo /var/www/espocrm/command.sh restart
```
12. Wait a few seconds, then run `sudo docker ps` to check if all docker containers are running. Make sure no container - especially `espocrm-nginx` - is stuck in restart loop.
23. Go to `yourdomain.com`: if EspoCRM is correctly visualized, **delete the CSR and Key file from your local machine**, then celebrate. If it doesn't work, contact your data specialist for support.

# Renew SSL Database Certificate
This chapter is about the Root certificate rotation for Azure Database for MySQL in that happened in September 2025.
See documentation [here](https://learn.microsoft.com/en-us/azure/mysql/flexible-server/concepts-root-certificate-rotation).

Steps to follow:
1. Get the new certificate from [here](https://github.com/rodekruis/EspoCRM-knowledge-base/blob/main/ca.pem)
    - Note, in this file, the 3 certificates from the [Azure documentation](https://learn.microsoft.com/en-us/azure/mysql/flexible-server/concepts-root-certificate-rotation) are already combined - saves you some time doing that :)
2. Replace current SSL Database certificate with new certificate
    - Go to the location of your SSL Database certificate
      - Probably: `/var/www/espocrm/data/espocrm/data`, called `ca.pem`
      - If not, check in your `config-internal.php` file where the database certificate is stored
        - Go to `var/www/espocrm/data/espocrm/data` and `cat config-internal.php` -> Check location of database -> sslCA
    - [Optional] Make backup of SSL Database certificate with `cp ca.pem ca_backup.pem`
    - Open the SSL Database certificate with `nano ca.pem`
    - Copy the text from file mentioned above
    - Paste new text in ca.pem file
    - Save the changes with `Ctrl + O`
    - Press enter to confirm
    - Exit file with `Ctrl + X`    
3. Check and potentially update the permission and ownership for SSL Database certificate
    - Go to the location of ca.pem (see above)
    - Run `ls -l ca.pem` to review the permission and ownership of the ca.pem file
      - It should look like: `-rw-r--r-- root root _somenumber_ _somedate_ ca.pem`
    - Make sure "others" have read permission
      - Run `chmod 644 ca.pem`
    - [Optional] Check file ownership set to root user
      - Run `sudo chown root:root ca.pem`
4. [Optional] Restart docker containers
    - Run `docker compose restart`

## Troubleshooting
- If a command cannot be run because the permission is denied, put `sudo` in front of the command
- By default, the ca.pem file in abovementioned location is mounted to the ca.pem file in the espocrm docker container at location `var/www/html/data`. If you encounter problems, you could check if the ca.pem file in the espocrm docker container is indeed updated correctly
  - `docker exec -it espocrm /bin/bash`
  - `cd data`
  - `cat ca.pem`
  - If the file does not correspond to the new certificate, follow abovementioned steps to replace it

# Single Sign On Active Directory

Based on the following [manual](https://devcrm.it/how-to-configure-microsoft-sso/). More background information on Entra ID can be found [here](https://learn.microsoft.com/en-gb/training/modules/describe-azure-identity-access-security/2-directory-services).

1. Log in to the Azure portal or [Entra Admin Center (for non-Azure, 365 tenants](https://entra.microsoft.com/)
2. Select the “Azure Active Directory” option from the left-hand menu
3. Select the “App registrations” option
4. Click on the “New registration” button
5. Enter a name for the app (e.g. EspoCRM)
7. Click on the “Register” button to create the app and get the “Application (client) ID”.

Now that you have the necessary information from the Azure portal, you can configure EspoCRM for Office 365 integration. To do this, follow these steps:

1. In your EspoCRM instance, go to Administration -> Authentication and change the Authentication Method to “OIDC”.
2. Disable 'Only one auth token per user'
3. Enable 'Disable password recovery'. Passwords have to be recovered through the Active Directory regular process
4. In the Azure Portal, in the App Registration, go to API permissions. Set the following permissions:
 ![image](https://github.com/rodekruis/EspoCRM-knowledge-base/assets/62642010/42efab4d-e577-42a8-a140-7c8d1ce19c61)
5. Scroll down to the “OIDC” section in EspoCRM and enter the “Application (client) ID” that you copied from the Azure Portal into the “Client ID” field.
6. In the Azure Portal, go to the “Certificates & secrets” tab on the left-hand side and click on the “New client secret” button to create a new secret key for your app.
7. Copy the value of the newly created secret key and paste it into the “Client Secret” field in the “OIDC” section of EspoCRM.
8. In the Azure Portal, go to the “Authentication” tab on the left-hand side and paste the “Authorization Redirect URI” that you copied from EspoCRM into the “Web Redirect URIs” section.
9. In the Azure Portal, go to the Overview page, and in the right screen, click Endpoints
  1. In EspoCRM, copy the “OAuth 2.0 authorization endpoint (v2)” value from the “Endpoints” section of your Azure app and paste it into the “Authorization Endpoint” field in the “OIDC” section.
  2. Similarly, copy the “OAuth 2.0 token endpoint (v2)” value and paste it into the “Token Endpoint” field.
  3. Open the “OpenID Connect metadata document endpoint” in your browser, copy the value of the “jwks_uri” parameter, and paste it into the “JSON Web Key Set Endpoint” field in EspoCRM. Also, copy the value of the “end_session_endpoint” parameter and paste it into the “Logout URL” field in EspoCRM.
10. Change content of Username Claim in EspoCRM to email. Thanks to that username will be matched by email address from Microsoft.
11. Ensure all Users in Espocrm have their Email address as username (can be migrated using a report and workflow, or a formula script)
12. Disable checkbox under Create User, unless you want all users in the Active Directory to have access to the CRM by default
13. Enable checkbox under Allow OIDC login for admin users.
14. Enable "Fall back login" (for admin users). Potentially disable for regular users, if SSO should be the only way of logging in. If both SSO and username+password should be possible, enable fallback option for regular users.
15. If you want to configure the Name in EspoCRM interface, make sure to disable checkbox of Sync (this prevents this field be synced with Azure)
16. Finally click on the “Save” button in EspoCRM.

You need to make a change in the EspoCRM config. Login to the terminal through SSH and edit the configuration file
1. Navigate to and open config.php with the following commands: 
```
cd ../../
```
```
cd var/www/espocrm/data/espocrm/data
```
```
sudo nano config.php
```
2. In data/config.php, add 'oidcAuthorizationPrompt' => 'login'.
2. Save the file (Ctrl + X and Y and Enter)

Now open your espocrm instance, and test the login. The login page should look like this:

![image](https://github.com/rodekruis/EspoCRM-knowledge-base/assets/62642010/66999851-98ba-4a3d-92ef-6cd040c98f32)

> [!NOTE]
> When logging in through SSO, EspoCRM built-in 2FA is bypassed. Make sure MFA is enforced through SSO.
> It is possible to enable both SSO and username+password login, this depends on `Allow fallback login for regular users` being ticked or not. If enabled, both is possible, if disabled, only login in through SSO is available. If both options are possible, make sure 2FA is enforced for regular users (`Force regular users to set up 2FA`) and ensure all admin accounts have 2FA set up by themselves.

## Current workaround for adding users to EspoCRM:
This consists of two parts: 1) adding a user in Azure for SSO and 2) adding a user in EspoCRM. They both have to be in place before a user can log in.

### 1) Adding a user in Azure for SSO
1. Make sure the user is already in [Microsoft Entra Admin Center](https://entra.microsoft.com/#view/Microsoft_AAD_UsersAndTenants/UserManagementMenuBlade/~/AllUsers/menuId/),(also called [Azure Active Directory](https://portal.azure.com/#view/Microsoft_AAD_UsersAndTenants/UserManagementMenuBlade/~/AllUsers))
2. if not add/invite this user first
3. Go to Enterprise Applications in Azure
4. Search for EspoCRM and click to enter
5. Go to 'Users and groups'
6. '+ Add user/group'
7. Select the user that should have access to EspoCRM
8. There is no role that needs to be selected here
9. Add the user

### 2) Adding a user in EspoCRM
1. Create a new user in EspoCRM
2. The 'User Name' and the 'Email' both need to be filled in with the email address of the user. This email address should be the same as in Azure.
3.Fill in First Name and Last Name as well
4. Type: Regular (unless you want to add an admin)
5. Roles: add the relevant role of this person (for example, CEA focal point or Branch Manager, etc.)
6. This is enough information. You can save this.
7. Now the user can log in via SSO in EspoCRM and the SSO procedure will recognize that there is already an existing user in EspoCRM, so it connects this 8. SSO login with that user. This is the safest way for users to log in. When a user needs to be removed, you need to remove the user from Azure (removing from EspoCRM too is optional but recommended to keep the list of active users clean).

# Set up outbound email configuration

> [!IMPORTANT]
> **The recommended service to handle emails is SendGrid, see [how to set it up](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Third-party-integration#).**

In general, you need to set up Simple Mail Transfer Protocol. Users can set it up in Preferences as well as in their Personal Email Accounts. An administrator can also allow to use System SMTP (make it shared).
 
You need to check with your IT department what email account you can use for EspoCRM.

To setup SMTP, do the following:
* Go to Administration > Outbound Emails.
* Enter your SMTP Host name; in SMTP security field select TLS for a secure connection. A proper SMTP Port will be set automatically.
* Enter the password.
* Click on Send Test Email to check whether everything was specified correctly. 

If the connection is successful, you will receive test email on the specified email address.

# Increase disk size

Problems with your EspoCRM instance arise when the disk is full, you will probably get an Error 500 and things won't work. _More information on what happens?_

To solve, follow the next steps:
1. [Review the disk usage](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Administration#review-disk-usage) to see if indeed the disk is full
2. If full, [increase the disk size](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Administration#increase-disk-size-1)

## Review disk usage
- Log in to the VM
- Run the following command: `df -h`
- The output will show you the amount of disk space available per file/folder
- Inspect if `/dev/root` is on 100%

## Increase disk size
- In Azure, go to the VM
- Stop the VM
  - Important! The EspoCRM instance will not be accessible, so make sure to inform the correct people and plan well
- Go to Settings > Disks
- Select the disk that needs to be increased in size
- Go to Settings > Size + performance
- Select the new disk size needed
- Click on "Resize"
- Start VM again
  - Review if EspoCRM is live again, update relevant people

Also see: [Resize a managed disk in the Azure portal](https://learn.microsoft.com/en-us/azure/virtual-machines/windows/expand-os-disk)


# Performance Tweaking
## Increase PHP limit
When running large flows, it is possible to run into PHP memory limits. 

These are the steps you can take to increase the PHP memory limit:

1. Go to the espocrm docker container
    - SSH into the VM
    - Make sure docker container is running, by executing `docker ps` (might need to do `sudo docker ps`)
    - Go into the espocrm docker container, by executing `docker exec -it espocrm /bin/bash`
    - _To leave the container, use CTRL+D_
2. Review the current memory limit, by using one of these methods:
    - Execute from anywhere in the docker container
      
      a. `php -r "echo ini_get('memory_limit').PHP_EOL;"`

      b. `php -i | grep "memory_limit"`

    c. Go to the file and inspect
      - Go to the correct folder: `cd usr/local/etc/php/conf.d`
      - Open the espocrm.ini file by executing `cat espocrm.ini`
      - Review the `memory_limit` in the file

3. Update memory limit
    - Execute from conf.d folder `nano espocrm.ini`
      - If nano not installed use: `sudo apt-get update` and then `sudo apt-get install nano`
    - Change the `memory_limit` in the file (e.g. to "512M")
    - Save changes, by using `ctrl+O`
    - Click Enter to confirm you want to save this in espocr.ini
    - Close the editor by using `ctrl+x`

4. Review memory limit again, as explained in step 2, you can also see this under Administration -> System Requirements -> memory_limit

## Adding indexes to database

See [EspoCRM documentation on indexes](https://docs.espocrm.com/development/db-indexes/).

Adding indexes can significantly improve performance of list view loading, reports, search operations etc. when your database grows big. It is recommended to add indexes for fields that are used for the default order of an entity. If a field is used a lot in filtering it might also be worthwhile to add the index. Steps to add index;

1. Go to entityDef file of relevant Entity: `/var/www/espocrm/data/espocrm/custom/Espo/Custom/Resources/metadata/entityDefs/<entity>.json`
2. Edit the file (`nano <entity>.json`)
3. Add the indexes at the bottom of the json file, see [documentation](https://docs.espocrm.com/development/db-indexes/)
4. Rebuild EspoCRM (`docker exec -it espocrm php rebuild.php`)

# Upgrade EspoCRM version

Keeping your software up to date is important because software updates improve existing features, patch security flaws, add new security features and fix bugs. Using outdated software can lead to security vulnerabilities, which cybercriminals and hackers can exploit to gain unauthorized access to your accounts, data and device.
We would recommend upgrading your EspoCRM instance at least once a year. It would be advised to keep an eye on the releases, and if there's any highly important upgrade, do it as soon as possible.

## Before upgrading

1. Review [release notes](https://github.com/espocrm/espocrm/releases) and check if anything changed that could potentially cause issues.
   * Check whether the upgrade crosses a major version boundary (e.g. 9.x → 10.x). If so, read the **Major version upgrades** section below before continuing — extra one-time steps apply.
   * If Advanced Pack is installed and you're upgrading across the 9→10 boundary specifically: we encountered the need to upgrade Advanced Pack to version 3.13.x during this exact jump, so it's strongly recommended to upgrade Advanced Pack to 3.13.x first. This requirement isn't published anywhere by EspoCRM — we only found out via the migration failing partway through — so treat it as a specific lesson from this jump rather than a general rule. If you hit a similar error for a different extension, restore the pre-upgrade backup, update that extension, and retry.
   * Confirmed a second time on a 9.0.6 → 10.0.6 upgrade (August 2026), where 3.13.6 was the version installed to clear it. The migration stops with:
     ```
     Running prepare migrations...
         10.0... FAIL
     Error: EspoCRM 10.0 is not compatible with 'Advanced Pack' extension of versions lower than 3.13.0. You need to upgrade the extension.
     error: Migration failed: customizations may be incompatible with the new version.
     ```
     Useful detail: this fails during *prepare* migrations, i.e. **before** the database schema is touched, so nothing ends up half-migrated. The `espocrm` container will restart-loop on this error until you either install a compatible Advanced Pack or pin the image back to the previous version. To install the extension you need a working admin UI, so pin back first — see **Reverting to a 9.x image after a failed v10 upgrade** under Troubleshooting.
   * Confirmed a **third** time on a 9.3.9 → 10.0.6 upgrade (August 2026), again cleared with 3.13.6. This time it was caught *before* starting, which is much cheaper than recovering from the restart loop — so make this a routine pre-flight step rather than something you discover from a failed migration. Read the installed set straight from the database and check **every** extension, not just Advanced Pack:
     ```sql
     SELECT name, version, is_installed FROM extension WHERE deleted = 0;
     ```
     If you update an extension at this point, re-take any "before" measurements you have already captured — the extension versions you would otherwise compare against are now stale.
   * **Coming from 8.x, you cannot install Advanced Pack 3.13.x first** — it requires EspoCRM 9.0 or later, and the upload fails with `Your EspoCRM version (8.4.2) is not supported. Required version: >=9.0.` At the same time, an old Advanced Pack blocks the 9.0 upgrade itself. On an 8.4.2 → 9.0.8 upgrade (October 2026) with Advanced Pack 3.0.13 installed, the upgrade reverted with:
     ```
     Error: These classes should be fixed before upgrade. They extend classes that are removed in the next version.

       Espo\Modules\Advanced\Repositories\BpmnFlowNode is sub-class of Espo\Core\ORM\Repositories\RDB
       Espo\Modules\Advanced\Repositories\Report is sub-class of Espo\Core\ORM\Repositories\RDB
       ...
     ```
     Nothing was migrated (the app logs `Reverting...` and keeps running 8.x). The sequence that worked:
     1. Get the old Advanced Pack out of the way on 8.x. Its database tables — workflows, flowcharts, reports, processes — stay in the database untouched.
     2. Upgrade to 9.x (see **Coming from 8.x** under Upgrade - manual).
     3. Install Advanced Pack 3.13.x on 9.x.
     4. Upgrade to v10.

     Workflows, BPM and reports don't run while Advanced Pack is uninstalled, so keep maintenance mode on for the whole sequence. In our case the old version ended up uninstalled by a *failed* attempt to install an intermediate Advanced Pack version on 8.4.2 (`Undefined constant Espo\Modules\Advanced\Entities\Workflow::TYPE_SIGNAL` during install), not by a deliberate uninstall. A deliberate uninstall via Administration > Extensions should have the same effect, but that exact step is untested. Either way: *check* the extensions first, but take the backups (steps 4 and 5 below) **before** actually installing, updating or removing an extension, and check the licence in your EspoCRM customer account first (a `Soft-Expired` licence still allowed installing 3.13.6).
2. Review if there is enough disk space for the upgrade
   * SSH into VM
   * Review system information that is shown, or run `df -h`
   * **Check RAM as well as disk before starting any backup, scan or upgrade.** Complete [Memory safety during upgrades and scans](#memory-safety-during-upgrades-and-scans) below; repeat the check before each version step.
   * Budget space **per version step**, not per upgrade: every `command.sh upgrade` writes a full archive to `/var/www/espocrm-backup` (about 350 MB on a small instance), plus any database dump you take yourself (about 500 MB for a 1 GB database). A two-step 8.4 → 9.0 → 10.0 upgrade took a 29 GB disk from 66% to 81% used. Delete old archives and dumps once the upgrade has been stable for a few days.
   * In case of insufficient disk space, increase the memory of the VM used;
      * Stop the VM in Azure
      * Go to settings -> disk
      * Click on the disk
      * Go to settings->size + performance
      * Select a bigger size disk. Click safe
      * Start VM again
3. Enable maintenance mode in EspoCRM: Administration > Settings > Maintenance Mode
4. Make a backup of the VM
   * Go to the VM in Azure > Backup + disaster recovery > Backup > Backup now
5. If an external database is used: make a backup of the database
   * Go to the database in Azure > Settings > Backup and restore > Backup now
6. Review if the current PHP version of the system is compatible with the EspoCRM version you're going to upgrade to
   * In your EspoCRM instance, go to Administration > System requirements > Check your PHP version
   * Compare to PHP version supported by version you want to upgrade to; the PHP version required by the latest EspoCRM release can be found [here](https://docs.espocrm.com/administration/server-configuration/)
   * If necessary, upgrade PHP:
      * SSH into the VM
      * Run `sudo apt-get update && sudo apt-get upgrade`
7. Disable cron in EspoCRM: Administration > Settings > Disable Cron
8. Pin the infrastructure image tags **to a supported release line** (e.g. `nginx:stable`, `mariadb:11.8`), not to the exact version that happens to be running. That way upgrading EspoCRM doesn't also jump your database engine or web server to a new major version, while both still receive security patches — see **The upgrade also upgrades MariaDB and nginx — pin them first** under Major version upgrades. Also note the currently resolved images for every container, so any drift is visible afterwards:
   ```
   for c in espocrm espocrm-db espocrm-nginx espocrm-websocket espocrm-daemon; do
     sudo docker inspect $c --format "$c: {{.Config.Image}} {{.Image}}"
   done
   ```
9. Check custom PHP code for classes that are removed in the versions you will pass through — see **Custom PHP code: classes removed in 9.0 and 10.0** under Major version upgrades. These break at runtime (on save, or when a button is clicked), not during the upgrade, so the upgrade itself looks successful.
10. List everything that talks to EspoCRM from outside, so you can test each one afterwards. Saving a record in the UI does **not** test these:
    * API users and how they log in:
      ```
      sudo docker exec espocrm-db sh -c 'mariadb -u root -p"$MARIADB_ROOT_PASSWORD" espocrm -e "SELECT user_name, auth_method, is_active FROM user WHERE type=\"api\" AND deleted=0;"'
      ```
    * Which clients actually call the API — browsers show up as `Mozilla/...`; integrations as e.g. `axios/...` or `python-requests/...` (beware: scanners also use `python-requests`, so look at which paths they call):
      ```
      sudo awk -F'"' '$2 ~ /\/api\/v1\// {print $6}' /var/www/espocrm/data/nginx/logs/access.log | sort | uniq -c | sort -rn | head
      ```
    * **API Before-Save Scripts** (Entity Manager > Formula). These run **only** for API requests, so a UI save never exercises them. Kobo-connect setups typically use them, e.g. for datetime conversion.
    * Webhooks (Administration > Webhooks).

    If the instance receives Kobo submissions via [kobo-connect](https://github.com/rodekruis/kobo-connect/blob/main/docs/EspoCRM.md), submissions sent while maintenance mode is on will fail — check the REST service log of the Kobo form afterwards and resend the failed ones.

## Memory safety during upgrades and scans

**Treat memory capacity as a go/no-go gate, not just a troubleshooting check.** A VM can run EspoCRM normally but run out of RAM when an editor/agent, image scanner, database backup or upgrade runs alongside it.

### Before heavy work

Capture these read-only checks in the upgrade backup folder, without process command arguments or credentials:

```bash
date -u
free -h
swapon --show
ps -eo pid,comm,rss,%mem --sort=-rss | head -16
sudo docker stats --no-stream --format '{{.Name}} {{.MemUsage}}'
sudo journalctl -k --since '24 hours ago' --no-pager \
  --grep='Out of memory|oom-kill|Killed process' -n 30
sudo journalctl --since '24 hours ago' --no-pager \
  --grep='Under memory pressure' -n 30
```

After a reboot, also check the previous boot with `sudo journalctl -k -b -1 --no-pager --grep='Out of memory|oom-kill|Killed process' -n 30` where retained logs are available. Missing or inaccessible logs do not prove that no OOM occurred.

- Use **available** memory, not just free memory: reclaimable filesystem cache is not the same as exhausted RAM.
- Investigate recent OOM events and sustained memory pressure before proceeding. Agree enough headroom for the planned operation and normal application peaks; a single idle snapshot or a fixed RAM-size rule is not proof of safety. If headroom cannot be established, pause.
- Prefer running VS Code, the agent, image scanning and large report analysis on an approved workstation or maintenance host instead of the production VM. Commands executed over SSH still use the VM's resources. Do not transfer database dumps or sensitive reports without approval.
- Use streaming or bounded reads for dumps and reports. Never read an entire large SQL dump into Python or another analysis tool just to search it.
- Run heavy jobs one at a time and check for scheduled maintenance before starting. Clock separation is not a lock: persistent timers can catch up after a reboot.

### During the operation

Monitor available RAM, process/container usage and new memory-pressure/OOM messages while work runs, and re-check before each version hop or image scan. If a local scanner is necessary, use explicit resource limits for the scanner container and scan one image at a time; limiting only its shell or Docker client does not constrain the container.

**On a new OOM kill, sustained memory pressure or an exit 137, stop starting further heavy work and investigate before retrying.** Exit 137 means SIGKILL and is not by itself proof of OOM; correlate it with logs. Preserve the failed command's exit status and logs, and treat interrupted dumps and scans as failed until their completeness is verified. A retry succeeding does not resolve the capacity problem. Do not interrupt an active database migration blindly.

If capacity is insufficient, agree an off-host approach or ask the user to approve a VM resize or swap configuration. Swap is an emergency buffer, not a substitute for adequate RAM. Do not kill unrelated processes or change memory settings without specific approval.

## Upgrade - manual

First check that the instance is actually upgradeable by the standard path — on a legacy whole-folder mount it is not, and the steps below will do nothing:
```
sudo docker logs espocrm 2>&1 | head -20
```
If you see this, **skip to Major version upgrades and do the mount migration instead** — that migration *is* the upgrade for this instance:
```
warning: LEGACY INSTALLATION METHOD DETECTED.
warning: Do not mount /var/www/html directly. Instead, mount the following directories separately:
warning:   /var/www/html/custom
warning:   /var/www/html/data
warning:   /var/www/html/client/custom
warning: No further EspoCRM upgrades will be available.
```
Exception: if the instance is still on **8.x with Advanced Pack** installed, the jump straight to v10 will stop on the Advanced Pack check, so follow **Coming from 8.x** below first. That route keeps the whole-folder mount on a 9.x image.
The v10 image refuses to run the online upgrader while `/var/www/html` is mounted whole, so `command.sh upgrade` completes without upgrading anything. This is easy to miss because the site keeps working normally. One instance ran **9.1.1 application code under a 10.0.3 image for three weeks** this way (September 2026).

Related trap: with a whole-folder mount the application code comes from the **host**, so the image tag tells you nothing about the running version. Check the version itself — `sudo grep -m1 "'version'" /var/www/espocrm/data/espocrm/data/config.php` before v10, and `sudo docker exec espocrm bin/command version` from v10 onward.

**Coming from 8.x: step through 9.x with explicit image tags.** Don't use the floating `espocrm/espocrm:fpm` tag for a multi-major jump — it resolves to the newest v10 in one go. Instead, set an explicit tag for `espocrm`, `espocrm-daemon` and `espocrm-websocket`, upgrade, verify, and only then move to the next step:
1. `espocrm/espocrm:9.0.8-fpm` (PHP 8.3, which 8.4.x accepts — see **PHP version gate** below; `9.2.7-fpm`, the newest v9 image on PHP 8.3, should work as well but was not used on this route), keeping the whole-folder mount, then `command.sh upgrade`.
2. Verify fully (including saving records), install extension versions that need 9.x (e.g. Advanced Pack 3.13.x).
3. The v10 step: the image tag plus the mount migration in one edit — see **v10: application directory mount migration**.

This route is **required when Advanced Pack is installed** (see Before upgrading). Without Advanced Pack, it is untested whether the v10 image can migrate an 8.x database directly. An 8.4.2 → 9.0.8 → 10.0.10 upgrade (October 2026) went this way. Explicit tags also make rolling back one step a one-line change. Once on v10 you can set the tag back to `espocrm/espocrm:fpm` for future upgrades.

1. SSH into the VM
2. Run `sudo wget -N https://github.com/espocrm/espocrm-installer/releases/latest/download/install.sh && sudo bash install.sh --command`
3. If crossing a major version boundary, complete the relevant one-time migration in **Major version upgrades** below first.
4. Run `sudo /var/www/espocrm/command.sh upgrade`
5. Watch the upgrade complete: `sudo docker logs espocrm --tail 100 -f`. If it doesn't finish and instead shows an error about an extension version, see the extension-update note under Before upgrading.
6. Confirm the upgrade **actually ran** — the command finishing is not proof. The log must show the completion line (`Upgrading is finished. EspoCRM version is ...` on 9.x, `Completed.` after the migration list on v10), and the version check above must show the new version. Watch especially for:
   ```
   info: Start upgrading from version 8.4.2.
   error: Upgrade error, more details:
   Error: SQLSTATE[HY000] [2002] Connection refused
   ```
   `command.sh upgrade` recreates the database container at the same moment as the app. The app's upgrade can start before the database accepts connections; it then gives up and starts the **old** version, and the site keeps working normally, so this is easy to miss. Fix: once the database is up, `sudo docker restart espocrm` and watch the log again.

## Upgrade - with skill

- Allow TCP forwarding on the VM
  - ssh into VM
  - Run: `sudo nano /etc/ssh/sshd_config`
  - Add at the bottom of the file the following:
      ```
      Match User <ssh-username>
          AllowTcpForwarding yes
          AllowStreamLocalForwarding yes
      ```
  - Save with CTRL+O and Enter
  - Run: `sudo sshd -t && sudo systemctl restart ssh`
- SSH in VM in VS code
  - Open VS code
  - Click on "Connect to..." on the homepage (potentially start with new screen - CTRL+N)
  - Click on "Connect to Host..."
  - Type `<ssh-username>@<host>`
  - Push Enter
  - Click on "Linux"
  - Copy paste password
  - Push Enter
- Clone repository to VM
  - Open terminal
  - Run: `cd ~`
  - Run: `git clone https://github.com/rodekruis/EspoCRM-knowledge-base.git`
  - In VS Code, go to Open Folder
  - Select the folder you just cloned: EspoCRM-knowledge-base
  - Copy paste the password again
- Give your user temporary passwordless sudo — the agent needs root (compose file, `data/cache`, `command.sh`) and cannot type your password
  - Run (replace `<ssh-username>`):
      ```
      echo '<ssh-username> ALL=(ALL) NOPASSWD:ALL' | sudo tee /etc/sudoers.d/zz-upgrade-skill >/dev/null && sudo chmod 440 /etc/sudoers.d/zz-upgrade-skill && sudo visudo -cf /etc/sudoers.d/zz-upgrade-skill
      ```
  - It must print `parsed OK`. Then `sudo -k; sudo -n true && echo OK` must print `OK`.
  - Keep the `zz-` prefix. On Azure VMs, `/etc/sudoers.d/waagent` contains `<ssh-username> ALL = (ALL) ALL` (password required). Sudoers files are read in alphabetical order and the last matching rule wins, so a file named e.g. `90-…` is silently overridden by `waagent`.
  - **Remove it when the upgrade is done:** `sudo rm /etc/sudoers.d/zz-upgrade-skill`
- Use the skill
  - Open Copilot in VS Code
  - Type `/upgrade-espocrm`
  - Press enter and let the skill do the magic

## After upgrading

1. Disable maintenance mode in EspoCRM
2. Enable cron in EspoCRM
3. **Straight away**, restart the daemon and websocket containers and reload nginx — don't wait for them to recover on their own (see **Daemon and websocket containers stuck after upgrading**). Until you do, live updates in the browser fail and nginx logs `502` for `/wss`:
   ```
   sudo docker restart espocrm-daemon espocrm-websocket
   sudo docker exec espocrm-nginx nginx -s reload
   ```
4. Review if everything still works as expected. Monitor the logs carefully for any errors that might pop up. It is also recommended to do a general test of running flows and if everything still seems to work as expected. If the site looks blank, broken, or shows a 404, see Troubleshooting below.
5. **Actually create and save a record** on your customised entities — don't rely on the site loading. Browsing, list views and dashboards are all *read* paths and stay green even when every save is failing. Leave optional fields empty while testing, since that is what exposes newly-strict behaviour. If a save fails, check `data/espocrm/data/logs/` and see "Saving a record fails after upgrading to v10" under Troubleshooting. When stepping through several versions, do this after **every** step, not just the last.
6. **Test every integration** from the list you made under Before upgrading, through its real path — one test Kobo submission (check the record, its attachment, and that no `CRITICAL` appears in the log), one inbound message from a messaging backend, and so on. API Before-Save Scripts only run for API requests, so UI tests do not cover them.
7. Check whether the database engine moved during the upgrade, and repair it if it did — `bin/command app-check` reports `Database: OK` even when it has, so this needs checking explicitly. See **The upgrade also upgrades MariaDB and nginx — pin them first**.
8. Check that the upgrade didn't leave the web server or database behind on security:
   * `sudo docker exec espocrm-nginx nginx -v` must be at least the newest fixed version on [nginx.org's security advisories](https://nginx.org/en/security_advisories.html).
   * The MariaDB line must not be end-of-life — check `https://endoflife.date/mariadb`.
   * If you use a vulnerability scanner, compare **CVE IDs per image**, not the number of alerts. Scanners such as Orca tie alerts to the container, so recreating a container during the upgrade can reopen alerts that already existed, and they then look new.
   * Note that Trivy does **not** report nginx's own CVEs in the official nginx image, because nginx is installed from nginx.org's repository rather than Debian's. The version check above covers that gap.
9. Clear your browser's cache/data as a standard step after any upgrade — old cached files can cause buttons or parts of the page to go missing, even though nothing is actually wrong. See **Some users see missing buttons or a partially empty screen** below.

## Major version upgrades

Some major versions need a few extra one-time steps on top of the standard flow above.

### v10: application directory mount migration

From v10 onwards, the app itself is already built into the Docker image, so it no longer needs its own folder shared with the container. Only three folders still need to be shared: `data`, `custom`, and `client/custom`. This means a one-time change is needed in the compose file.

Check what that file is actually called before you start — installs differ, and a command pointed at the wrong spelling silently does nothing useful rather than erroring clearly:
```
ls /var/www/espocrm/docker-compose.y*
```
It may be `docker-compose.yml` **or** `docker-compose.yaml`. The commands below use `.yaml`; substitute whichever your instance has.

For the `espocrm`, `espocrm-daemon` and `espocrm-websocket` containers, replace:
```yaml
volumes:
  - ./data/espocrm:/var/www/html
```
with:
```yaml
volumes:
  - ./data/espocrm/data:/var/www/html/data
  - ./data/espocrm/custom:/var/www/html/custom
  - ./data/espocrm/client/custom:/var/www/html/client/custom
```
Double check the `./data/espocrm/...` part is typed correctly on all three lines. A typo here won't give an error — Docker just quietly creates an empty folder instead, which then looks like a broken install.

**Do not** make this change for `espocrm-nginx`. Unlike the other containers, nginx doesn't have the app built in, so it still needs the whole folder shared with it like before. Leave `espocrm-db` and `espocrm-certbot` as they are too — this change doesn't apply to them.

Also note this mount layout is **only valid with a v10 image**. The three-folder split works because v10 ships the application inside the image; 9.x images do not. If you ever pin the image back to a 9.x tag, you must revert the mounts at the same time — see **Reverting to a 9.x image after a failed v10 upgrade** under Troubleshooting.

Before restarting anything, check the file is still valid:
```
sudo docker compose -f /var/www/espocrm/docker-compose.yaml config
```

Then apply the change — **and mind the order, because it depends on whether the v10 image has been pulled yet.**

If you have *not* pulled it yet (the usual case, and always the case when the image tag is floating like `espocrm/espocrm:fpm`), do **not** run `stop`/`start` here. `start` would bring the containers back up on the **old cached 9.x image with the new v10 mounts**, which empties `/var/www/html` and crash-loops — the exact failure described under **Reverting to a 9.x image after a failed v10 upgrade**. Instead, go straight to the upgrade and let it land both changes at once:
```
sudo /var/www/espocrm/command.sh upgrade
```
`command.sh upgrade` is `docker compose pull` followed by `docker compose up -d`, so it re-reads the compose file: the new image and the new mounts are applied together in a single container recreation. This was used successfully for a 9.3.9 → 10.0.6 upgrade in August 2026.

Only if the target image is already present locally, stop and start everything together instead:
```
sudo /var/www/espocrm/command.sh stop
sudo /var/www/espocrm/command.sh start
```
A plain `docker restart` isn't enough in either case — it doesn't re-read the compose file, so the folder change wouldn't actually take effect.

It is also worth clearing `data/cache` before the new image starts, so v10 never reads a cache built by 9.x (the mirror image of the problem described under **500 error / cannot log in after reverting from v10 to 9.x**):
```
sudo rm -rf /var/www/espocrm/data/espocrm/data/cache/*
```

### Refresh nginx-served front-end (mandatory for v10).

Since the app is now in the image, the host `client`/`public` that nginx serves are not updated by the upgrade and will be stale. Refresh them and verify parity _before_ handing back to users:

```
sudo rm -rf /tmp/client_new && sudo install -d -m 755 /tmp/client_new
sudo docker cp espocrm:/var/www/html/client/. /tmp/client_new/
sudo rsync -a --exclude='custom' /tmp/client_new/ /var/www/espocrm/data/espocrm/client/
sudo docker cp espocrm:/var/www/html/public/. /var/www/espocrm/data/espocrm/public/
sudo chown -R www-data:www-data /var/www/espocrm/data/espocrm/{client,public}
sudo chmod 755 /var/www/espocrm/data/espocrm/client /var/www/espocrm/data/espocrm/public
sudo docker exec espocrm-nginx nginx -s reload
sudo rm -rf /tmp/client_new
```

**Mind the folder permissions.** `rsync -a` copies the permissions of the source folder itself onto `client/`. If `/tmp/client_new` is created with the VM's default permissions — `750` on VMs with umask `027`, as on ours — `client/` becomes unreadable for nginx (which runs as user `nginx`, not `www-data`). Every JS, CSS and font file then returns **403** and the page is blank apart from the `© EspoCRM` footer. That's why the snippet creates the temp folder with `755` and sets `755` on `client/` and `public/` again at the end.

Then verify **over HTTP, through nginx** — comparing files on disk is not enough: on our upgrade the files on disk were byte-identical to the image while nginx returned 403 for every one of them. Request every file the login page loads; every line must start with `200`:
```
D=https://<your-domain>
curl -sk $D/ | grep -oE '(src|href)="client/[^"]+"' | sed -E 's/^(src|href)="//; s/"$//' | while read p; do echo "$(curl -sk -o /dev/null -w '%{http_code}' "$D/$p") $p"; done
```
And confirm the served `espo-main.js` is the one from the image:
```
curl -sk $D/client/lib/espo-main.js | sha256sum
sudo docker exec espocrm sha256sum /var/www/html/client/lib/espo-main.js
```

Neither of these touches `client/custom`, `data`, or `custom` — your own customizations and data stay exactly as they are. We've only confirmed this to be needed for the 9→10 jump specifically — it's untested whether smaller version bumps within v10.x need this too, and untested whether `public/` actually needs refreshing on its own or whether `client/` alone is enough. Worth narrowing down and updating this note if you learn more from a future upgrade.

### Removing obsolete files (optional cleanup)

Once the site has been running fine on v10, the old folders that used to be shared with the app containers before the migration aren't used by anything anymore and can be tidied up. This is optional — nothing breaks if you leave them, since nothing reads them anymore, but it keeps the folder clean.

Rename rather than delete straight away, so it's easy to undo if something unexpected still needed them:
```
cd /var/www/espocrm/data/espocrm
sudo mv application application.old
sudo mv vendor vendor.old
sudo mv bin bin.old
sudo mv html html.old
sudo mv install install.old
sudo mv bootstrap.php bootstrap.php.old
sudo mv clear_cache.php clear_cache.php.old
sudo mv command.php command.php.old
sudo mv cron.php cron.php.old
sudo mv daemon.php daemon.php.old
sudo mv extension.php extension.php.old
sudo mv preload.php preload.php.old
sudo mv rebuild.php rebuild.php.old
sudo mv upgrade.php upgrade.php.old
sudo mv websocket.php websocket.php.old
sudo mv index.php index.php.old
```
This top-level `index.php` is a leftover from before v10 — PHP-FPM executes `public/index.php` from its own image instead, so this file is genuinely unused. Confirmed against this instance's actual nginx config, matching what EspoCRM's own documentation recommends removing.

To be safe, wait a few days after renaming before removing anything for good — just in case something unexpected turns out to still need one of these:
```
cd /var/www/espocrm/data/espocrm
sudo rm -rf application.old vendor.old bin.old html.old install.old *.old
```
Always run `pwd` first to confirm you're in the right folder before an `rm -rf` — a wrong relative path fails silently rather than throwing an error, which can trick you into thinking the cleanup happened when it didn't.

### Custom PHP code: classes removed in 9.0 and 10.0

EspoCRM removes deprecated base classes in major versions. Custom code that still uses them is **not** caught by the upgrade — the upgrade completes, the site loads, and the code only fails when it runs: a hook when a record is saved, a controller action when its button is clicked. Check before **every** version step (the classes disappear in different versions):
```
cd /var/www/espocrm/data/espocrm
sudo grep -rnE 'Core\\Hooks\\Base|Core\\Services\\Base|Core\\ORM\\Repositories\\RDB|getEntityManager\(|getContainer\(|\$[A-Za-z]+->id\b' custom --include=*.php | grep -v '/Modules/'
```
Extension modules (`custom/Espo/Modules/`) are excluded — those need an extension update, not an edit. Check them separately to find extensions that will block the step; on our instance this flagged Advanced Pack 3.0.13 before the 9.0 upgrade:
```
sudo grep -rlE 'Core\\Hooks\\Base|Core\\Services\\Base|Core\\ORM\\Repositories\\RDB' custom/Espo/Modules --include=*.php | cut -d/ -f4 | sort | uniq -c
```
Run against the original 8.4.2 code of our instance, the first command flagged all eight files that later broke.

What we hit on an 8.4.2 → 9.0.8 → 10.0.10 upgrade (October 2026):

| Gone in | What | Symptom | Fix |
|---|---|---|---|
| 9.0 | `Espo\Core\Hooks\Base` (hooks that `extends Base` and call `$this->getEntityManager()`) | Class not found when the hook loads, so every save of that entity fails | Don't extend anything; inject what you need through the constructor (see below) |
| 9.0 | `Espo\Core\Services\Base` | Class not found | Make it a plain class; inject dependencies through the constructor if needed |
| 9.0 | `Espo\Core\ORM\Repositories\RDB` | Blocks the 9.0 upgrade (`They extend classes that are removed in the next version`) | Update the extension — see the Advanced Pack note under Before upgrading |
| 9.0 (seen on 9.0.8) | Reading `$entity->id` directly | `Cannot access protected property ...::$id` on save | `$entity->getId()` |
| 10.0 | `Espo\Core\Controllers\Base`, so `$this->getEntityManager()` / `$this->getContainer()` in controllers | 500 when the custom action is called | See below |

Hook fix — constructor injection, which works from 8.x onwards, so you can apply it **before** upgrading and test it on the old version:
```php
use Espo\ORM\EntityManager;

class UpdateCampaignStatus   // was: extends \Espo\Core\Hooks\Base
{
    public function __construct(private EntityManager $entityManager) {}

    public function afterSave(Entity $entity, array $options)
    {
        $this->entityManager->getEntity(...);   // was: $this->getEntityManager()
    }
}
```

Controller fix for v10 — record controllers no longer have `getEntityManager()`, but do get `$this->injectableFactory`. Add a small class that receives the `EntityManager`, e.g. `custom/Espo/Custom/Classes/EntityManagerProvider.php`:
```php
namespace Espo\Custom\Classes;

use Espo\ORM\EntityManager;

class EntityManagerProvider
{
    public function __construct(private EntityManager $entityManager) {}

    public function get(): EntityManager
    {
        return $this->entityManager;
    }
}
```
and in the controller: `$entityManager = $this->injectableFactory->create(\Espo\Custom\Classes\EntityManagerProvider::class)->get();`. In 9.x `$this->injectableFactory` doesn't exist yet in controllers, so apply this together with the switch to the v10 image, not before.

Two things worth knowing:
- **A syntax check and a loading site prove nothing here — save records.** The `$entity->id` break only showed up when actually saving a DehContact with a phone number. After each version step, save a record on every entity that has a custom hook, leaving optional fields empty.
- **Check whether the files belong to an extension:** `SELECT name, file_list FROM extension WHERE deleted=0`. If they do, fix them in the extension's source as well — otherwise the next reinstall of that extension silently brings the old code back.

### PHP version gate — step through a PHP 8.3 image when upgrading from an older release
The dockerised upgrade runs the online upgrade using the PHP version bundled in the target image, but each downloaded upgrade package is validated against the version you're upgrading from. Older EspoCRM releases refuse to run under a PHP that's newer than they support — so if you jump straight onto an image whose PHP is too new for your current version, the upgrade aborts before doing anything.

We hit this upgrading 8.4.1 → 10.0.3. Pinning the image straight to `9.3.10-fpm` (or `10.0.3-fpm`) failed immediately with:
```
info: Start upgrading from version 8.4.1.
Error: Your PHP version (8.4.22) is not supported. Required version: >=8.1.0 <8.4.0.
error: Upgrade process failed. Starting the actual version.
```

EspoCRM 8.4.x requires PHP <8.4, but the 9.3.x and 10.x images ship PHP 8.4. PHP 8.4 support only landed in 9.3. Nothing migrated, the app just fell back and kept running the old version.

Fix: step through a PHP 8.3 image first. The newest v9 image still on PHP 8.3 is 9.2.7-fpm (PHP 8.3.29). Bringing the stack up on that image lets the online upgrader step 8.4.x → 9.0 → 9.1 → 9.2 under a PHP the older packages accept; from 9.3 onward the PHP 8.4 images are fine.

Rule of thumb: before a major jump, confirm your current version supports the PHP in the target image. If it doesn't, step through the highest release that shares a PHP your current version accepts, then continue.

**This applies to the online upgrader only — not to the v10 mount migration.** The gate above exists because the online upgrader *downloads* an upgrade package and validates it against the version you are coming from. Once you move to the v10 three-folder mounts, the application is supplied by the image and the container runs its bundled *migrations* instead, so no package is downloaded and no PHP check against the old version applies. A 9.1.1 → 10.0.6 upgrade (September 2026) went straight onto the PHP 8.4 image this way and migrated cleanly, with no 9.2.7 hop.

Before adding a stepping-stone hop, check whether the target image actually contains a migration step for your current version — if it does, the hop is unnecessary:
```
sudo docker run --rm --entrypoint sh espocrm/espocrm:fpm -c 'ls application/Espo/Core/Upgrades/Migrations'
```
The 10.0.6 image lists `V7_2` through `V10_0`, so it can migrate a 9.1 instance directly. This only answers the PHP question — an extension can still force a 9.x step: with Advanced Pack on 8.x, go through 9.x anyway (see **Coming from 8.x** under Upgrade - manual).

### The upgrade also upgrades MariaDB and nginx — pin them first

`command.sh upgrade` is `docker compose pull` followed by `docker compose up -d`. That pull re-resolves **every** floating tag in the compose file, not just EspoCRM's. Our default compose uses `mariadb:latest` and `nginx`, so an EspoCRM upgrade quietly carries a **database engine upgrade** with it.

**Treat the pin as routine maintenance, not only an upgrade step.** Any `docker compose pull` re-resolves these tags — including one run for an unrelated reason — so the drift does not wait for an upgrade. On a 9.1.1 → 10.0.6 upgrade (September 2026) the engine had already moved from **11.7.2 to 12.3.2** weeks before anyone started upgrading, with `mariadb-upgrade` never run. Nothing indicated it: the site worked, `docker ps` was healthy, and `app-check` reported `Database: OK`.

What finally surfaced it was a **backup failing**, which is worth recognising because it is the likeliest way you will meet this:
```
mariadb-dump: Couldn't execute 'SHOW FUNCTION STATUS WHERE Db = 'espocrm'':
Column count of mysql.proc is wrong. Expected 22, found 21.
Created with MariaDB 110702, now running 120302.
Please use mariadb-upgrade to fix this error (1558)
```
Note the failure mode: `mariadb-dump` exits non-zero but still writes a large, complete-looking `.sql` file. Always check the exit status and confirm the dump ends with `-- Dump completed`, or you will carry a truncated backup into the upgrade. Run `mariadb-upgrade` (below), then re-take the dump.

This is not hypothetical. During the 9.3.9 → 10.0.6 upgrade (August 2026) MariaDB went from **12.0.2 to 12.3.3** without anyone choosing it. The database container log showed:

```
[Note] [Entrypoint]: MariaDB upgrade (mariadb-upgrade or creating healthcheck users) required, but skipped due to $MARIADB_AUTO_UPGRADE setting
[Note] Starting MariaDB 12.3.3-MariaDB-ubu2404 ...
```

So the engine was running against the *previous* version's system tables, with the vendor-required `mariadb-upgrade` never run. Nothing surfaced this: the site worked, `docker ps` showed healthy, and `bin/command app-check` still reported `Database: OK`. It was only found by inspecting the container directly.

**Prevention** — before upgrading, pin the tiers that should never jump on their own **to a supported release line** — not to the exact build that is currently running — and let the bundled DB self-heal if it ever does change:

```yaml
  espocrm-db:
    image: mariadb:11.8          # was: mariadb:latest. A supported LTS line, never an exact or end-of-life version
    environment:
      MARIADB_AUTO_UPGRADE: "1"  # run the required upgrade instead of skipping it

  espocrm-nginx:
    image: nginx:stable          # was: nginx. Follows nginx's stable branch, including security fixes
```

A line tag such as `mariadb:11.8` or `nginx:stable` stops surprise major-version jumps, but still picks up patch releases and rebuilt images every time `command.sh upgrade` pulls. An exact tag such as `nginx:1.27.2` or `mariadb:11.5.2` never changes again, so every vulnerability found after its build stays forever.

We learned this the hard way. On an 8.4.2 → 10.0.10 upgrade (October 2026) we pinned "to whatever is running": `nginx:1.27.2` (built Oct 2024) and `mariadb:11.5.2`, whose 11.5 line had been end-of-life since November 2024. The pin stopped the upgrade from replacing either one. The next night's Orca scan flagged High alerts for nginx and OpenSSL CVEs on the recreated nginx container. Moving to `nginx:stable` (1.30.6) and `mariadb:11.8` (11.8.9) cut the image-level CRITICAL+HIGH findings from 189 to 64 for nginx and from 69 to 25 for MariaDB (Trivy).

Before choosing a MariaDB line, check `https://endoflife.date/mariadb`. If the running line is already end-of-life, move **up** to an LTS line — MariaDB doesn't support downgrades. That is a database engine upgrade, so treat it like one, ideally inside the maintenance window:
1. Take a verified dump.
2. Stop the database cleanly (`sudo docker stop -t 120 espocrm-db`) and make a cold copy of `data/mariadb/data` for a quick rollback.
3. Change the tag.
4. Run `sudo docker compose -f /var/www/espocrm/docker-compose.yml up -d --no-deps espocrm-db` and watch the log for `Finished mariadb-upgrade`.
5. Run the checks below.

The same applies to nginx; only nginx is affected by that change, so `up -d --no-deps espocrm-nginx` is enough. Before switching nginx, you can dry-run your live config on the new image without touching the running site:
```
B=/var/www/espocrm/data
sudo docker run --rm --network espocrm_espocrm-network -e NGINX_HOST=<your-domain> \
  -v $B/espocrm:/var/www/html:ro -v $B/nginx/espocrm.conf:/etc/nginx/espocrm.conf:ro \
  -v $B/nginx/ssl:/etc/nginx/ssl:ro -v $B/nginx/certbot:/var/www/certbot:ro \
  -v $B/nginx/conf.d:/etc/nginx/templates:ro --tmpfs /var/log/nginx nginx:stable nginx -t
```
It must end with `test is successful`. Warnings about `listen ... http2` being deprecated are harmless.

Leave `espocrm/espocrm:fpm` floating — that tag *is* the upgrade mechanism, and pinning it to the version you are already on stops `command.sh upgrade` from doing anything. The one exception is a multi-step upgrade from 8.x: there you temporarily set an explicit tag per step (changing the tag and running `command.sh upgrade` does move the app), and return to `fpm` at the end — see **Coming from 8.x** under Upgrade - manual. `certbot/certbot` can stay floating too; it runs `--rm` and benefits from being current.

**Detection and repair** — add this to your post-upgrade checks:

```
sudo docker exec espocrm-db sh -c 'mariadb-upgrade --check-if-upgrade-is-needed -u root -p"$MARIADB_ROOT_PASSWORD"'
```

It should say the installation is already upgraded. If instead it reports a version jump and `Check required!`, take a backup and run it for real:

```
sudo /var/www/espocrm/command.sh backup
sudo docker exec espocrm-db sh -c 'mariadb-upgrade -u root -p"$MARIADB_ROOT_PASSWORD"'
```

Every table should report `OK`, ending with `Phase 8/8: Running 'FLUSH PRIVILEGES'`. A missing `mysql_upgrade_info` file in `/var/www/espocrm/data/mariadb/data/` means the upgrade has never run on that data directory.

`MARIADB_AUTO_UPGRADE` only upgrades the **system** tables — its log says `user tables won't be touched` and `Checking and upgrading tables... Skipped`. After any engine change, also check EspoCRM's own tables (read-only); every table should report `OK`:
```
sudo docker exec espocrm-db sh -c 'mariadb-check --check-upgrade --databases espocrm -u root -p"$MARIADB_ROOT_PASSWORD"'
```

## Troubleshooting

To check what's going on inside any container, you can view its logs:
```
sudo docker logs <container-name> --tail 100
```
Replace `<container-name>` with the one you want to check, e.g. `espocrm`, `espocrm-nginx`, `espocrm-daemon`, `espocrm-websocket`, or `espocrm-db`. Add `-f` at the end to keep watching new lines as they come in, instead of just showing the last 100.

### Saving a record fails after upgrading to v10 (`array\at` and other strict formula functions)

After a successful v10 upgrade the site loads, lists and dashboards work, and `app-check` is all `OK` — but **creating or saving a record fails**. The application log (`data/espocrm/data/logs/`) shows:
```
CRITICAL: (0) Before-save formula script failed. Function array\at;
Cannot access array value by non-existing index 1. :: POST /<Entity>
```

Cause: **v10 made `array\at` strict.** Given an index that doesn't exist, 9.x logged `index doesn't exist` and returned `null`; v10 throws a `FunctionRuntimeError`. Because a thrown error aborts the *entire* before-save script, the whole save fails — not just that one line.

This bites any formula that indexes an array without checking its length. The usual pattern is splitting an optional field into parts:
```
$parts = string\split(someOptionalField, ' ');
fieldA = array\at($parts, 0);   // fine
fieldB = array\at($parts, 1);   // throws when the field is empty
```
An empty string splits into **one** element, so index 0 succeeds and index 1 throws. The index named in the log tells you how many parts were actually present. Records created by an integration that always populates the field keep working, which is why this often surfaces first as "I can't create a record by hand".

Fix — guard on the length. `if` blocks are lazily evaluated, so this is safe:
```
$parts = string\split(someOptionalField, ' ');
$count = array\length($parts);
fieldA = null; fieldB = null;
if ($count > 0) { fieldA = array\at($parts, 0); }
if ($count > 1) { fieldB = array\at($parts, 1); }
```
This restores the 9.x result (`null` for missing parts) without relying on the lenient behaviour.

Two things worth knowing while fixing this:

- **Check every entity, not just the one that failed.** Such blocks are typically copy-pasted between entities, so the same latent break usually exists in more than one place.
- **The formula may not be where you expect.** Entity Manager writes to `custom/Espo/Custom/Resources/metadata/formula/<Entity>.json`, but a formula shipped by an extension lives under `custom/Espo/Modules/<Module>/Resources/metadata/formula/<Entity>.json`. Editing the extension copy on disk is lost at the next extension update — fix it in the extension source, or override it via Entity Manager. To find the effective script regardless of source:
  ```
  sudo docker exec espocrm php -r 'require "/var/www/html/bootstrap.php";
  $a = new \Espo\Core\Application();
  echo $a->getContainer()->get("metadata")->get(["formula","<Entity>","beforeSaveCustomScript"]);'
  ```

Unrelated `WARNING: (400) Field validation failure; ... type: required` lines in the same log are normal — that is ordinary validation for a required field left empty, not an upgrade problem.

### Daemon and websocket containers stuck after upgrading

After upgrading, you might see the `espocrm-daemon` and `espocrm-websocket` containers restart-cycling, logging `Waiting for the main container to be ready...`, even though the main `espocrm` container is `Up` and healthy.

This is expected during the upgrade window and is usually not a fault. On startup these containers run `bin/command app-check` and only proceed once it passes all checks (exit 0). During the "Before upgrading" steps you deliberately turned two of those checks red:

- `Not in maintenance mode` → FAIL while maintenance mode is on
- `Cron is enabled` → FAIL while cron is disabled

So the containers keep waiting until both maintenance mode is disabled and cron is re-enabled — i.e. until you complete the "After upgrading" steps. (The earlier guidance blamed maintenance mode alone; cron being disabled keeps them waiting too.)

Normal fix: just finish the "After upgrading" steps — disable maintenance mode and re-enable cron in Administration > Settings. You can confirm the gate is clear by running:
```
sudo docker exec espocrm bin/command app-check
```

All four lines should read `OK` and the command should exit 0. `app-check` only exists from v10 onwards — on 8.x and 9.x it reports `Command 'app-check' does not exist`; check `'maintenanceMode' => false` and `'cronDisabled' => false` in `data/espocrm/data/config.php` instead.

**They may not recover on their own, though — don't wait it out.** Earlier guidance said they would go `Up` "within a restart cycle or two"; in practice they can stay `Restarting` for ten minutes or more after the gate is genuinely clear. The reason is Docker's restart backoff: each failed start increases the delay, up to about a minute, so the container keeps replaying failures from *before* you fixed anything. Once `app-check` exits 0, just reset the backoff explicitly:
```
sudo docker restart espocrm-daemon espocrm-websocket
```
They should come up immediately and stay up. Confirm there is genuinely no new output rather than trusting the accumulated log:
```
sudo docker logs espocrm-daemon --since 2m
```
This should print nothing, and `docker ps` should show the uptimes growing.

A useful sanity check while diagnosing: run `app-check` **inside the stuck container itself** (`sudo docker exec espocrm-daemon bin/command app-check`). If that exits 0 while the container is still cycling, the gate is clear and you are looking at backoff, not a real failure.

Only if they stay stuck after both are cleared **and** a restart hasn't helped: turn maintenance mode off directly in the config file and restart:
```
sudo nano /var/www/espocrm/data/espocrm/data/config.php
```

Find `'maintenanceMode' => true`, and change `true` to `false` (keep the comma and quotes exactly). Also confirm `'cronDisabled' => false`. Then:
```
sudo /var/www/espocrm/command.sh restart
```

### `nginx -s reload` fails with "host not found in upstream"

During the upgrade window a reload can fail like this:
```
nginx: [emerg] host not found in upstream "espocrm-websocket:8080" in /etc/nginx/conf.d/default.conf:60
```

This is a **symptom, not a separate fault**. nginx resolves its upstreams at config-load time, and `espocrm-websocket` is unresolvable while it is restart-cycling on the maintenance-mode/cron gate described above. Clear that gate first (and restart the container if backoff is holding it down), then run the reload again — it will succeed.

Two things worth knowing while it is failing:
- The reload failing does **not** break the site. The old config stays loaded, and refreshed `client/`/`public/` files are served straight from disk, so a front-end refresh still takes effect without the reload.
- Warnings about `the "listen ... http2" directive is deprecated` in the same output are unrelated and harmless; only the `[emerg]` line matters.

### 404 error on the page itself, after a v10 mount migration

This usually means the `docker-compose.yaml` mount change wasn't actually applied yet. Check that `espocrm-nginx` was recreated properly using `sudo docker compose -f /var/www/espocrm/docker-compose.yaml up -d espocrm-nginx` (or a full `command.sh stop` / `start`) rather than a plain `docker restart`, which doesn't pick up mount changes. Confirm what's actually mounted with:
```
sudo docker inspect espocrm-nginx --format '{{json .Mounts}}'
```

### Reverting to a 9.x image after a failed v10 upgrade

If a v10 upgrade fails and you pin the image tag back to a 9.x release (for example to restore service while you sort out a blocking extension), **changing the image tag alone is not enough** — you must revert the mounts in the same step.

The v10 three-folder split relies on the application being built into the image. A 9.x image doesn't contain it, so with the split mounts `/var/www/html` ends up nearly empty and the container crash-loops with:
```
PHP Warning:  require_once(/var/www/html/bootstrap.php): Failed to open stream: No such file or directory
PHP Fatal error:  Uncaught Error: Failed opening required '/var/www/html/bootstrap.php'
```
The site returns **502** because nginx has no working PHP-FPM upstream.

So when reverting to a 9.x image, put the whole-folder mount back for `espocrm`, `espocrm-daemon` and `espocrm-websocket`:
```yaml
volumes:
  - ./data/espocrm:/var/www/html
```
Then recreate the containers with `command.sh stop` / `command.sh start` (not `docker restart`, which won't re-read the compose file). Re-apply the split mounts when you move forward to v10 again.

### 500 error / cannot log in after reverting from v10 to 9.x

After reverting to a 9.x image, the login page may return **500** even though the containers are up and the site root returns 200. The application log shows:
```
CRITICAL: InjectableFactory: Class 'Espo\Core\Authentication\Hook\Hooks\UsernameFailedAttemptsLimit' does not exist. :: GET /Settings
CRITICAL: InjectableFactory: Class 'Espo\Core\Authentication\Hook\Hooks\UsernameFailedAttemptsLimit' does not exist. :: GET /I18n
```

Cause: the v10 container rebuilt `data/cache` before its migration failed. That cache references classes that only exist in v10, and `data` is a shared folder, so it survives the revert. The 9.x code then loads the v10 cache and dies on every authenticated bootstrap call — `GET /Settings` and `GET /I18n` are exactly the two calls the login screen makes, which is why it looks like login is broken specifically.

Fix — clear the cache and rebuild:
```
sudo rm -rf /var/www/espocrm/data/espocrm/data/cache/*
sudo docker exec --user www-data espocrm php command.php rebuild
```
The rebuild should print `Rebuild has been done.` and exit 0. Verify with the endpoints rather than just the homepage — `/api/v1/Settings` and `/api/v1/I18n` should both return 200:
```
curl -sk -o /dev/null -w '%{http_code}\n' https://<your-domain>/api/v1/Settings
```

The same reasoning applies in reverse: clear the cache before moving the image forward to v10 again, so the new code never reads a cache built by the old one.

### Blank page, or missing buttons/styling, for everyone (not just one browser or user)

First check what nginx returns for the page's own files (browser dev tools > Network, or the `curl` loop under **Refresh nginx-served front-end**):
- **403** on JS/CSS/fonts, with `open() "/var/www/html/client/..." failed (13: Permission denied)` in `/var/www/espocrm/data/nginx/logs/error.log`: a folder on the path is not readable for nginx — typically `client/` itself after a front-end refresh (see **Mind the folder permissions** there). Fix and re-check:
  ```
  sudo chmod 755 /var/www/espocrm/data/espocrm/client /var/www/espocrm/data/espocrm/public
  sudo find /var/www/espocrm/data/espocrm/client /var/www/espocrm/data/espocrm/public -type d ! -perm -o+x
  ```
  The `find` should print nothing.
- **200**, but the page is still broken: nginx is most likely still serving old front-end files after a major version upgrade — since v10, these no longer get refreshed automatically as part of the upgrade process the way they used to. Run the full snippet under "Refresh nginx-served front-end (mandatory for v10)" above, including its permission steps.

We've only confirmed that nginx serves `client/` directly as static files; whether `public/` needs refreshing on its own is untested (see the refresh section).

Note: the top-level `index.php` (outside `public/`) does not need copying — it's not read by nginx or PHP-FPM in this setup at all, PHP-FPM always executes `public/index.php` from its own image. See the cleanup step under Major version upgrades above for removing the unused one.

### Some users see missing buttons or a partially empty screen

If this only happens for certain people, and only in their normal browser (not in an incognito window), it's a browser cache issue on their end, not a real problem with EspoCRM — different from the previous entry, which affects everyone. Clearing cookies alone is often not enough — clearing all browsing data (not just cookies) usually fixes it. This can be necessary whenever the page doesn't render right or things seem to be missing after an upgrade, so it's actually a good habit to just do this by default any time you upgrade.

## Rollback
If the application cannot be restored to a healthy state, confirm a pre-upgrade backup exists. Make sure to always make a back-up before starting any upgrade — a rollback is only possible if backups were taken.
```
sudo /var/www/espocrm/command.sh restore "/var/www/espocrm-backup/<archive-name>.tar.gz"
```
For an external database, make sure to restore the database separately. Above command does not touch an external database. You must restore the external DB as well, to the same pre-upgrade backup:

- Azure Database for MySQL → portal *Backup and restore* (point-in-time / the pre-upgrade backup).
- Self-managed → re-import the dump, e.g. `sudo /var/www/espocrm/command.sh import-sql "/path/to/espo_pre_upgrade.sql"`, or `mysql -u <user> -p <db> < espo_pre_upgrade.sql`.

Restore files and DB from the same point in time.

# Cleaning MySQL database

In several cases, we’ve seen database size increases rapidly, particularly when running many Flowcharts. When no external database is used, this can lead to the risk of the disk becoming full.

It’s good practice to regularly monitor the size of your database, delete old or unused records, and ensure that deleted records are permanently removed.

Below are some recommendations to help manage database size:

## Remove unused/old records in EspoCRM

By default, EspoCRM generates many records that don’t necessarily need to be stored long-term. For example, each time a Flowchart runs, it creates a Process record in the database, which must be deleted manually.

It’s recommended to set up Workflows that automatically delete older or unused records that are not required for audit purposes (see [best practices](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Best-practices#flowcharts-and-workflows)). Sticking with the example of the Process records, a Workflow could be setup that runs every night and deletes Process records older then 7 days 

- Setup a Workflow with target entity Process (or any entity name you would like to use)
- Select trigger type 'Scheduled'
- Set scheduling to 00 01 * * * (run every night at 01:00)
- Create a report on entity Process with filter "Created At" older than 7 days and set as target report in Workflow
- Add an "Update target record" action and enter "deleted = 1;" under formula
- Save

All process older then 7 days will now be soft deleted. This means the records are still available in the database for an x amount of days/months as defined by the "cleanupDeletedRecordsPeriod" parameter in config.php. Deleted records are cleaned by the scheduled job Clean-up (Administration -> Scheduled Jobs -> Clean-up). Scheduling for the Clean-up job can be set in the UI.

## Manually clean-up the database

In some cases, the number of deleted records in the database can become very high, causing the Clean-up job to run into a [php memory error](https://forum.espocrm.com/forum/general/120147-php-fatal-error-allowed-memory-size-exhausted). 

A structural solution is to increase the PHP memory limit for your instance; see "[Increase php limit](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Administration#increase-php-limit)" above. 

However, if the number of records is extremely large, it may be necessary to manually clean the database, permanently deleting records with deleted = 1, at least once, until the Clean-up job can run without encountering memory errors. 

### Using DELETE FROM

It is recommended to use a database client like DBeaver or MySQL Workbench. Instructions below assume using a database client and might need adjustments to be run in cli!

* To find the biggest tables (based on number of rows) in the database you can run;

```
SELECT
    CONCAT(table_schema, '.', table_name) AS table_name,
    table_rows AS estimated_rows
FROM information_schema.tables
WHERE table_schema = '<database-name>' AND table_type = 'BASE TABLE'
ORDER BY table_rows DESC;
```
* Before deleting records, it’s important to check for foreign key constraints to understand how the deletion might affect related data in other tables. Foreign key constraints ensure that data in related tables stays consistent. If you delete a record that other tables depend on, those constraints prevent broken references and protect the integrity of your database. Ignoring them can lead to orphaned records, errors, or unexpected data loss. To check for foreign key constraints on the table you would like to remove records from, you can run:

```
SELECT 
    kcu.TABLE_SCHEMA AS referencing_schema,
    kcu.TABLE_NAME AS referencing_table,
    kcu.COLUMN_NAME AS referencing_column,
    kcu.CONSTRAINT_NAME AS fk_constraint_name,
    kcu.REFERENCED_TABLE_NAME AS referenced_table,
    kcu.REFERENCED_COLUMN_NAME AS referenced_column
FROM INFORMATION_SCHEMA.KEY_COLUMN_USAGE AS kcu
WHERE kcu.REFERENCED_TABLE_NAME = '<table-name>'
  AND kcu.TABLE_SCHEMA = '<database-name>'
ORDER BY referencing_table, referencing_column;

```

* To simply delete deleted record from a table, you can use below query. Note that there probably is no index set on the "deleted" column, this can be quite a heavy operation and possibly runs into a connection/timeout error.

`DELETE FROM <database-name>.<table-name> WHERE deleted = 1`

  To make the operation smaller, you could add an extra condition on "createdAt" column;

`DELETE FROM <database-name>.<table-name> WHERE deleted = 1 and createdAt < '<yyyy-mm-dd>'`

  When there is no index on 'deleted' and 'createdAt' this can still be a heavy operation, so consider 
[adding](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Administration#adding-indexes-to-database) indexes before deleting. Alternatively, you can use below query to delete records in batches of 10.000;

```
SET @batch_size = 10000;
REPEAT
  DELETE FROM <database-name>.<table-name>
  WHERE deleted = 1
  ORDER BY createdAt
  LIMIT @batch_size;
  DO SLEEP(0.1);
UNTIL ROW_COUNT() = 0 END REPEAT;
```

* You can monitor running process by running:
`SHOW FULL PROCESSLIST;`

### Using TRUNCATE

Using the TRUNCATE function is much faster than the DELETE FROM operation. PAY ATTENTION! TRUNCATE cleans up the entire table and removes all records. Below method temporarily removes all records, which will also be visible in the UI. You need to first copy records you want to remain with to another temporary table, after which you can truncate all records and copy back the ones you want to keep. ANOTHER WARNING: If the table has auto-increment columns this method may not work because of the moving of records giving a different increment number to a record then before. It should be tested if this actually has an impact on your system.

1. First create a temporary table:
`CREATE TABLE <table-name>-temp LIKE <table-name>;`

2. Then write all records you want to keep to the temporary table
`INSERT INTO <table-name>-temp SELECT * FROM <table-name> WHERE <column-name> <operator> <condition>;`

3. Then delete all records from the table you like to clean up:
`TRUNCATE TABLE <table-name>`

4. Finally, write back the records you would like to keep:
``INSERT INTO <table-name> SELECT * FROM <table-name>-temp`

The TRUNCATE operation is significantly more efficient then DELETE FROM, above steps will probably run much faster. If you want to keep hold of a big amount of records it might not be worthwhile, since copying these record back and forth with a temp table might take a long time.

## Cron job to clean-up the database
Preferably you do not have to manually clean your database repeatedly. The scheduled job Clean-up should take care of this and keep your system clean. Optionally you could create an Event directly on the database that deletes records in the table(s) to your liking on scheduled times. This way, you could for example setup an Event deleting records older then 7 days, making similar Workflows in EspoCRM obsolete. To setup such an Event:

1. Enable the use of Events via the Azure portal; <database resource> > settings > server parameters > Modified > event_scheduler (set value to ON). In the database client you can confirm the event scheduler is on by running `SHOW VARIABLES LIKE 'event_scheduler';`
2. Make sure the database user has permission to create an Event; `SHOW GRANTS FOR '<database-user'@'<database-host>';`. To grant permission run `GRANT EVENT ON '<database-name>'.* TO '<database-user>'@'<database-host>';`
3. Create a table which will be used to capture run logs of the Event
```
CREATE TABLE `event_debug_log` (
  `id` int NOT NULL AUTO_INCREMENT,
  `event_name` varchar(100) DEFAULT NULL,
  `status` varchar(50) CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci DEFAULT 'SUCCESS',
  `message` text,
  `error_message` text,
  `errno` int DEFAULT NULL,
  `sqlstate` varchar(5) DEFAULT NULL,
  `start_time` datetime DEFAULT NULL,
  `end_time` datetime DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=27 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
```
4. Create the Event.
```
DROP EVENT <event-name>; -- you might want to drop an older version of the event

CREATE EVENT <event-name>
ON SCHEDULE EVERY 1 DAY
STARTS '<start-date> 12:00:00.000'
ON COMPLETION NOT PRESERVE
ENABLE
DO BEGIN
    DECLARE v_error_message TEXT;
    DECLARE v_errno INT;
    DECLARE v_sqlstate CHAR(5);
    DECLARE v_deleted_job INT DEFAULT 0;
    DECLARE v_deleted_scheduled_job_log_record INT DEFAULT 0;
    DECLARE v_deleted_workflow_log_record INT DEFAULT 0;
    DECLARE v_deleted_bpmn_process INT DEFAULT 0;
    DECLARE v_deleted_bpmn_flow_node INT DEFAULT 0;
    DECLARE v_start_time DATETIME;
    DECLARE v_end_time DATETIME;
    DECLARE v_total_deleted INT DEFAULT 0;
 
    -- Error handler: EXIT stops further execution after it runs
  DECLARE EXIT HANDLER FOR SQLEXCEPTION
  BEGIN
    -- First, capture the actual error info
    GET DIAGNOSTICS CONDITION 1
      v_error_message = MESSAGE_TEXT,
      v_errno = MYSQL_ERRNO,
      v_sqlstate = RETURNED_SQLSTATE;
 
    -- Then capture end time
    SET v_end_time = NOW();
 
    INSERT INTO event_debug_log (
      event_name, status, message, error_message, errno, `sqlstate`, start_time, end_time
    )
    VALUES (
      '<event-name>',
      'ERROR',
      'Error during cleanup',
      v_error_message, v_errno, v_sqlstate,
      v_start_time, v_end_time
    );
  END;
 
  -- Main procedure logic
  SET v_start_time = NOW();
 
  -- Cleanup logic 
  -- Add below two lines for every table you would like to clean
  DELETE FROM <table-name1> where created_at < NOW() - INTERVAL 7 DAY;
  SET v_deleted_<table_name1> = ROW_COUNT();

  DELETE FROM <table-name2> where created_at < NOW() - INTERVAL 7 DAY;
  SET v_deleted_<table_name2> = ROW_COUNT();
 
  -- Wrap up
  SET v_end_time = NOW();
  SET v_total_deleted = v_deleted_<table-name1>
      + v_deleted_<table-name2>
 
  -- Log success
  INSERT INTO event_debug_log (
      event_name, status, message, start_time, end_time
  )
  VALUES (
      '<event-name>',
      'SUCCESS',
      CONCAT(
          'Deleted ', v_total_deleted, ' total rows (',
          '<table-name1>=', v_deleted_<table-name1>,
          ', <table-name2>=', v_deleted_<table-name2>,').'
        ),
        v_start_time,
        v_end_time
    );
END
```

If you get a syntax error trying to execute above query change the delimiter by running `DELIMITER $$` and change back the setting afterwards by running `DELIMITER ;`

5. For debugging purposes it might be easier to create a Stored Procedure which can be run manually in your database client (DBeaver, MySQL Workbench). You can use the Stored Procedure to test your query. If everything seems to work you can publish the query as an Event. To do so run the above query but replace 
```
CREATE EVENT <event-name>
ON SCHEDULE EVERY 1 DAY
STARTS '<start-date> 12:00:00.000'
ON COMPLETION NOT PRESERVE
ENABLE
DO BEGIN
```
  with
```
DROP PROCEDURE <event-name>_proc; -- You might want to drop an old stored procedure if you updated your query
CREATE PROCEDURE <event-name>_proc()
BEGIN
```
  Also make sure you use `<event-name>_proc` in your logs instead of `<event-name>` so that you can easily distinguish your test runs and event runs in the logs table. You can now call the Stored Procedure by running `call <event-name>-proc();`. Results of your run can be read from the logs table `SELECT * FROM event_debug_log;`.

# Monitoring and alerts

Monitoring helps you immediately detect problems, so that you can solve them as soon as possible.
Most common problems that we've encountered and that you should monitor:

- Database/disk being full
- SSL certificate expired
- Formula scripts/flowcharts failing, typically because of missing or malformed data
- Third-party apps (e.g. SendGrid, Outlook) failing, because of changed permissions or credentials expired, resulting in e.g. emails not being sent
- People do multiple attempts at password recovery but still fail in the end

With EspoCRM, monitoring comprises the server on which it runs, i.e. the virtual machine, the application itself, and optionally the external database (mySQL). In the following, we will refer to a few Azure concepts:

- **metric**: the thing that you want to measure, and how, e.g. available memory
- **alert**: what is created when the metric is above/below threshold
- **action**: whatever you want to do when an alert is created, e.g. send an email

and a few Azure resources that implement these concepts:

- **Metric alert rule**: the rule that defines when a certain metric is above/below threshold
- **Log search alert rule**: the same, but for things that are not available as a ready-made metric and have to be queried from stored logs instead
- **Data collection rule** (DCR): what tells the agent running on the VM which measurements to collect, what to do to them on the way, and where to send them
- **Log Analytics workspace**: where logs and log-based measurements are stored, and where you query them with KQL
- **Action group**: a set of actions that are taken following one or more alerts

## Shared resources

First we set up shard resources: an **Action group** and a **Log Analytics workspace**.

Create the action group:
- from the Azure Portal > `Monitor` > `Alerts` > `+ Create` > `Action group`  and select
  - Resource group: the same one as the VM, so that everything stays together
  - Action group name: `espocrm-action-group`
  - Display name: `espocrm` (or application-specific)
  - under `Notifications`: Notification type: `Email/SMS message/Push/Voice`, Name: `email-510`, then tick `Email` and fill in the address of whoever maintains this instance
- click `Review + create` > `Create`

Prefer a shared mailbox or a distribution list rather than a personal address, so that alerts survive people leaving the team.

Then, create the log analytics workspace:
- from the Azure Portal > Resource group > `+ Create` > `Log Analytics workspace`

## Data collection

Azure offers an out-of-the-box solution called [Azure Monitor](https://learn.microsoft.com/en-us/azure/azure-monitor/vm/monitor-vm) that measures the most common indicators of server health.

Anything the agent collects (the disk counters, and the EspoCRM log files) is governed by a **Data Collection Rule**. A DCR is configuration that lives in Azure, not on the machine: the agent reads it and does what it says.

> [!NOTE]
> A DCR takes effect from the moment it is associated, and never backfills. Whatever was already on disk or already measured stays where it is.

### Run the script

The Azure Monitor agent, the custom log tables, both DCRs and their associations are created in one run by [`new-dcr-and-table.sh`](https://github.com/rodekruis/EspoCRM-knowledge-base/blob/main/scripts/new-dcr-and-table.sh). Do not do this from the Azure Portal, that creates unnecessary junk.

Before running it, check that the log files are readable by the agent's unprivileged user, on the VM:

```bash
sudo find /var/www/espocrm -type d -path '*/data/logs'
namei -l <that directory>/espo-$(date +%F).log
```

Every directory in the path needs `o+x`, the log directory itself `o+rx` (the agent lists it to resolve the wildcard), and the files `o+r`. If not, nothing is ever ingested and Azure does not tell you why.

Then run the script, either in Azure Cloud Shell as-is or anywhere with [az cli](https://learn.microsoft.com/en-us/cli/azure/?view=azure-cli-latest) installed:

```bash
bash new-dcr-and-table.sh \
     --subscription <subscription-id> \
     --resource-group <resource-group> \
     --workspace <log-analytics-workspace-name> \
     --vm <vm-name>
```

The workspace and the VM must both be in `--resource-group`: the associations are deployed at resource-group scope, so a VM elsewhere fails only *after* the rules have been created. Three options are optional: `--table-name` (default `espocrmlogs`), `--auth-table-name` (default `espocrmauthlogs`) and `--retention-days` (default `30`).

What it creates:

| Resource | Name | What it does |
| --- | --- | --- |
| VM extension | `AzureMonitorLinuxAgent` | the agent both rules depend on; set to upgrade itself automatically |
| Managed identity | system-assigned, on the VM | what the agent authenticates with; added only if the VM has none |
| Custom table | `espocrmlogs_CL` | destination for the application logs; named after `--table-name`, so change that and the queries below change too |
| Custom table | `espocrmauthlogs_CL` | destination for the authentication and password-recovery lines; named after `--auth-table-name` |
| DCR | `espocrm-applogs-dcr` | tails `espo-*.log` and forks it into the two tables, see below |
| DCR | `espocrm-disk-dcr` | collects `Logical Disk(*)\% Used Space` and `Logical Disk(*)\Free Megabytes` into the built-in `Perf` table |
| Associations | `<rule>-association` | attaches each rule to the VM |

The DCR reads the log files once and has two data flows, each with its own transformation and its own destination table:

- into `espocrmlogs_CL`: every line, split into `TimeStamp`, `Severity`, `ErrorCode` and `Message`, with the whole line kept in `RawData`
- into `espocrmauthlogs_CL`: only the lines starting with `Auth:` or `Password recovery:`, split into `EventType`, `Subject` and `Reason`

Re-running the script is safe and is how you change things.

> [!NOTE]
> We deliberately do **not** enable VM insights, i.e. the charts under `VM > Monitor`. Nothing on this page needs it: the host metric alerts run on platform metrics that Azure collects for free without an agent, and disk usage comes from `espocrm-disk-dcr`. Enabling it creates unnecessary junk.

### Check that the data is arriving

It takes about 15 minutes from the moment the rules are created. Do not build alert rules before both of these return something, or you will end up with rules that look fine and never fire.

From the Azure Portal > Log Analytics workspace > `Logs`, for the disk counters:

```kusto
Perf
| where ObjectName == "Logical Disk" and CounterName == "% Used Space"
| summarize arg_max(TimeGenerated, CounterValue) by InstanceName
```

You should get one row per mount point (`/`, `/boot`, etc.).

And for the application logs:

```kusto
espocrmlogs_CL
| project TimeGenerated, TimeStamp, Severity, ErrorCode, Message
| order by TimeGenerated desc
| take 20
```

You should get recent log lines with `Severity` filled in. Remember that only lines written *after* the rule was associated are collected, so trigger something that logs (a failed login will do) rather than waiting for yesterday's errors to appear.

And for the authentication logs:

```kusto
espocrmauthlogs_CL
| project TimeGenerated, EventType, Subject, Reason, Message
| order by TimeGenerated desc
| take 20
```

The quickest way to produce a row is to ask for a password reset from the login page with an email address that does not belong to any user: that writes `Password recovery: User <address> not found.` at `WARNING`.

> [!IMPORTANT]
> EspoCRM logs password recovery failures at `WARNING`, so they are captured with the default `logger.level` of `NOTICE`. It logs **login** failures at `INFO`, which the default level throws away and thus are not stored in Log Analytics.

If rows arrive but `Severity` and `Message` are empty while `RawData` is full, the transformation is not matching the log format; compare a real line against the regexes in `espocrm-monitoring.json`. If nothing arrives at all, re-check the file pattern (in particular the `data/espocrm/data` doubling in the path), re-run the `namei` permission check above, confirm the associations exist under VM > `Monitoring` > `Data Collection Rules`, and read the agent's own log on the VM: `sudo tail -100 /var/opt/microsoft/azuremonitoragent/log/mdsd.err`.

## VM alerts

This is how you set up the alert rules for the VM.

### Availability, CPU and RAM

- from the Azure Portal > Virtual machine resource go to `Monitoring` > `Alerts` > `+ Create` > `Alert rule`; the scope is already the VM
- under `Condition` click `See all signals`, pick the signal from the table below and set the threshold
- under `Actions` select `espocrm-action-group`
- under `Details` set the severity and the name from the table, then `Review + create`

| Signal | Operator | Threshold | Aggregation | Granularity | Severity | Alert rule name |
| --- | --- | --- | --- | --- | --- | --- |
| `VM Availability` | Less than | `1` | Average | 5 minutes | `1 - Error` | `espocrm-vm-unavailable` |
| `Percentage CPU` | Greater than | `80` | Average | 15 minutes | `3 - Informational` | `espocrm-vm-cpu` |
| `Available Memory Bytes` | Less than | `1000000000` (1 GB) | Average | 15 minutes | `2 - Warning` | `espocrm-vm-memory` |

Under `Advanced options` set `Automatically resolve alerts` on, so that you also get notified when the problem is over.

### Disk

This is the problem we hit most often, and the one host metrics **cannot** see: Azure measures disk I/O, not how full the filesystem is. `espocrm-disk-dcr` reports it from inside the machine into `Perf`, and we query it with KQL.

- from the Azure Portal > Log Analytics workspace go to `Monitoring` > `Alerts` > `+ Create` > `Alert rule` and select
  - `Signal name`: `Custom log search`
  - `Search query`:

    ```kusto
    Perf
    | where ObjectName == "Logical Disk" and CounterName == "% Used Space"
    | where InstanceName == "/"
    | summarize AggregatedValue = avg(CounterValue) by Computer, bin(TimeGenerated, 15m)
    ```

  - `Measure`: `AggregatedValue`
  - `Aggregation type`: `Average`
  - `Aggregation granularity`: `15 minutes`
  - `Alert logic` > `Operator`: `Greater than`, `Threshold value`: `85`, `Frequency of evaluation`: `15 minutes`
- click `Next: Actions >` then select `espocrm-action-group`
- click `Next: Details >` then select
  - `Severity`: `1 - Error`
  - `Alert rule name`: `espocrm-vm-disk-full`

## EspoCRM alerts

EspoCRM already stores logs, and since v8.3 [can make them visible from the UI](https://docs.espocrm.com/administration/log/#admin-ui). Still, it can't measure specific metrics nor take actions. For this, we will use again alert rules.

### Error logs

The number of error logs captures all problems related to formula scripts/flowcharts, third-party apps being unavailable, and failed CRUD operations on records. `espocrm-applogs-dcr` is already streaming them into `espocrmlogs_CL`; all that is left is the alert rule.

- from the Azure Portal > Log Analytics workspace go to `Monitoring` > `Alerts` > `+ Create` > `Alert rule` and select
  - `Signal name`: `Custom log search`
  - `Search query`:

    ```kusto
    espocrmlogs_CL
    | where Severity in ("ERROR", "CRITICAL", "ALERT", "EMERGENCY")
    | summarize Errors = count() by Computer
    ```

  - `Measure`: `Errors`
  - `Aggregation type`: `Total`
  - `Aggregation granularity`: `15 minutes`
  - `Alert logic` > `Operator`: `Greater than`, `Threshold value`: `0`, `Frequency of evaluation`: `10 minutes`
- click `Next: Actions >` then select `Use action groups` > `espocrm-action-group`
- click `Next: Details >` then select
  - `Severity`: `2 - Warning`
  - `Alert rule name`: `espocrm-applog-alert`
  - `Advanced options` > `Mute actions`: on, `Mute actions for`: `1 hour`

To test the whole chain end to end, put a deliberately failing before-save formula on a low-stakes entity (`Administration` > `Entity Manager` > entity > `Formula` > `Before Save Custom Script`)

```
1 / 0;
```
and save one record.

### Failed password recovery

Someone who cannot get back into their account will usually not open a ticket, they will just stop trying, so we must measure that. The second data flow of `espocrm-applogs-dcr` gives you the relevant logs: every failed password recovery is one row in `espocrmauthlogs_CL` with `EventType == "PasswordRecovery"`, a `Subject` and a `Reason`.

The reasons EspoCRM distinguishes, and what each actually means:

| `Reason` | Log line | What it means |
| --- | --- | --- |
| `UserNotFound` | `User <address> not found.` | the username and the email address do not match any user; usually the person is typing the wrong one of the two |
| `AlreadySent` | `Denied for <userId>, already sent.` | a recovery email **was** sent and is still valid. Repeats here mean the mail is not arriving, or is going to spam |
| `InactiveUser` | `User <userId> is not active.` | the account was deactivated |
| `NotAllowed` | `User <userId> is not allowed, ...` | blocked by configuration: API/system user, or recovery disabled for admins or internal users |
| `OtherPortal` | `User <userId> is from another portal.` | right person, wrong portal URL |

Note that `Subject` is the **email address** the person typed for `UserNotFound`, and the **user id** for everything else, because that is what EspoCRM puts in the message. A successful recovery is not logged at all, which is why the rule below infers "still failed" from the person having given up: several failures, then nothing for 15 minutes.

- from the Azure Portal > Log Analytics workspace go to `Monitoring` > `Alerts` > `+ Create` > `Alert rule` and select
  - `Signal name`: `Custom log search`
  - `Search query`:

    ```kusto
    espocrmauthlogs_CL
    | where EventType == "PasswordRecovery"
    | summarize Attempts = count(), LastAttempt = max(TimeGenerated) by Computer, Subject
    | where LastAttempt < ago(15m)
    | project Computer, Subject, Attempts
    ```

  - `Measure`: `Attempts`
  - `Aggregation type`: `Maximum`
  - `Split by dimensions`: `Subject` and `Computer`, so that two people failing at the same time give you two alerts and you can see who
  - `Aggregation granularity`: `3 hours`
  - `Alert logic` > `Operator`: `Greater than`, `Threshold value`: `2`, `Frequency of evaluation`: `15 minutes`
- click `Next: Actions >` then select `Use action groups` > `espocrm-action-group`
- click `Next: Details >` then select
  - `Severity`: `2 - Warning`
  - `Alert rule name`: `espocrm-password-recovery-failed`
  - `Advanced options` > `Mute actions`: on, `Mute actions for`: `6 hours`

To test it, ask for a password reset three times from the login page with an address that belongs to nobody, wait 15 minutes for the give-up gap and then one evaluation cycle.

### Application availability

Availability measures whether EspoCRM is working and accessible or is down or inaccessible. It is measured as number of successful HTTP(S) requests to the application, from an external probe. It captures issues such as SSL certificate expired, database is down, too many concurrent jobs / RAM is full, etc.

EspoCRM has no health check endpoint, so we use `/api/v1/Settings`: it is one of the few routes needing no authentication, and since EspoCRM loads the system user from the database before answering it, a `200` proves the whole stack is alive.

How to set it up:

- create an **Application Insights** resource in Azure, workspace-based, linked to the Log Analytics workspace you already have. It is needed only for this test, the logs above do not go through it.
- from the Azure Portal > App Insights resource go to `Investigate` > `Availability` > `+ Add Standard test` and select
  - `Name`: `availability-test`
  - `URL`: `http(s)://<your-espo-url-or-ip>/api/v1/Settings`
  - `Parse dependent requests`: off
  - `Enable retries for availability test failures`: on
  - [if using SSL] `Enable SSL certificate validity`: on
  - `Test frequency`: `5 min`
  - `Test locations`: `5`
  - `Success criteria` > `Test Timeout`: `120 seconds`, `HTTP Response`: on, `Response code equals`: `200`, `Content match`: `applicationName`
  - `Alerts`: `Enabled`
- The results of this test will be stored in Applications Insights under the table `AppAvailabilityResults`.
- Go to `Monitoring` > `Alerts` > `Alert rules` and select the newly created alert rule `availability-test-<app-insights-name>`.
- Under `Alert rule configuration` > `Actions` select `espocrm-action-group`.


## MySQL alerts

This applies **only** if EspoCRM uses an external [Azure Database for MySQL flexible server](https://learn.microsoft.com/en-us/azure/mysql/flexible-server/overview). If the database runs in the `espocrm-db` container on the VM itself, it shares the VM's filesystem and is already covered by `espocrm-vm-disk-full` above, there is nothing extra to set up.

Two things are worth alerting on. Both make EspoCRM fail in ways that are easy to mistake for an application bug:

- **storage filling up**: when the database reaches its storage limit the server switches to read-only. EspoCRM keeps loading and showing records, but every save silently fails or throws an error, which looks like a permissions or workflow problem rather than a full disk.
- **connections running out**: EspoCRM cannot reach the database at all, and you get Error 500 on every page. The application log shows connection errors, not something recognisably about the database being at its limit.

The rules are created on the database resource rather than on the VM, but they use the same action group as everything else:

- from the Azure Portal > Azure Database for MySQL flexible server resource go to `Monitoring` > `Alerts` > `+ Create` > `Alert rule`; the scope is already the database
- under `Condition` click `See all signals`, pick the signal from the table below and set the threshold
- under `Actions` select `espocrm-action-group`
- under `Details` set the severity and the name from the table, then `Review + create`

| Signal               | Operator     | Threshold                           | Aggregation | Lookback period | Check every | Severity      | Alert rule name           |
| -------------------- | ------------ | ----------------------------------- | ----------- | --------------- | ----------- | ------------- | ------------------------- |
| `Storage percent`    | Greater than | `85`                                | Average     | 15 minutes      | 5 minutes   | `1 - Error`   | `espocrm-db-storage`      |
| `Active connections` | Greater than | 80% of `max_connections`, see below | Average     | 5 minutes       | 1 minute    | `2 - Warning` | `espocrm-db-connections`  |

Under `Advanced options` set `Automatically resolve alerts` on, so that you also get notified when the problem is over, same as for the VM rules.

Notes:

- When `espocrm-db-storage` fires, clean up before scaling up: see [Cleaning MySQL database](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Administration#cleaning-mysql-database) and [Setting binary logs expiry policy](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Administration#setting-binary-logs-expiry-policy). In our experience most of the growth is deleted records that were never purged and logs kept for the default 30 days, both of which are recoverable for free. Resizing is non-reversible.
- For `espocrm-db-connections`, there is no percentage metric here, so you have to know your own limit before you can set a threshold. `max_connections` depends on the SKU and changes when you scale the server, so look it up rather than assuming: Portal > database resource > `Settings` > `Server parameters`, search for `max_connections`.
- Both rules are metric alerts, which means they only fire while the database is running and reporting metrics. We don't need a separate availability metric because if the database is down then the [availability test](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Administration#application-availability) will fire.


