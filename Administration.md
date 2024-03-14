On this page you can find here information on how to:
* [Setting binary logs expiry policy](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Administration#setting-binary-logs-expiry-policy)
* [Disable binlogs through docker compose file](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Administration#disable-binlogs-through-docker-compose-file)
* [Setting the GET api limit](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Administration#setting-the-get-api-limit)
* [Access logs via SSH (Putty)](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Administration#access-logs-via-ssh-putty)
* [Setting up backup schedule for VM](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Administration#setting-up-backup-schedule-for-vm)
* [Automated security updates](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Administration#automated-security-updates)
* [Renew SSL Certificate with Docker containers configuration](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Administration#renew-ssl-certificate-with-docker-containers-configuration)
* [Single Sign On Active Directory](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Administration#single-sign-on-active-directory)
* [Set up the outbound email configuration](#set-up-outbound-email-configuration)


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

Go to the `config` filder

Then: `sudo nano config.php` (or any other type of editor)

Find `recordListMaxSizeLimit` and change the number to the desired numer

Close and save.

# Access logs via SSH (Putty)

The logs are useful to check for numerous reasons:
* Check errors related to API calls
* more to add..


Daily logs can be accessed via the following steps:
1. Install Putty https://www.putty.org/
2. Open Putty and fill in Host Name (for example dchtest.510.global). Leave Port to 22 and Connection type to SSH.
3. Click on Open and a new window should appear
4. Fill in login credentials. The password will be invisible when you add this. You can paste the password by right-clicking on the password field. 
5. Navigate to /var/www/espocrm/data/espocrm/data/logs via:
First go up 2 directories by using:
```
cd ../../
```
Second, navigate to the folder containing the logs:
```
 cd var/www/espocrm/data/espocrm/data/logs
```
7. Use `ls` to see the list of available logs
8. Open specific log (for example 'espo-2022-12-15.log') by following command: 
`cat espo-2022-12-15.log`

Protip: you can get more descriptive logs by [enabling the debug mode](https://docs.espocrm.com/administration/troubleshooting/#debug-mode).

# Setting up backup schedule for VM

## Preparation
- Create a VM in Azure

## Setup back up configuration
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

- From the [Azure Portal](https://portal.azure.com/), select your VM > `Updates` > `Update settings`.
- Under `Patch orchestration` select `Customer Managed Schedules` then `Save`.
- [OPTION 1] From the Maintenance Configuration [`security-updates-EspoCRM-VMs`](https://portal.azure.com/#@rodekruis.onmicrosoft.com/resource/subscriptions/b2d243bd-7fab-4a8a-8261-a725ee0e3b47/resourceGroups/510-espo-dev/providers/Microsoft.Maintenance/maintenanceConfigurations/security-updates-EspoCRM-VMs/overview), select `Machines` > `+ Add` > your VM > `Ok`.
**Critical security updates will be installed on the last Sunday of every month, at midnight CET (UTC+01:00)**.
- [OPTION 2] If you want to customize the Maintenance Configuration (e.g. install security updates every week): from the [Update Management Center](https://portal.azure.com/#view/Microsoft_Azure_Automation/UpdateCenterMenuBlade/~/overview) select `Maintenance Configurations` > `+ Create` > customize it. Then add your VM to your Maintenance Configuration as in option 1.

# Renew SSL Certificate with Docker containers configuration
The renewal of the certificate has to be done from the certbot docker container.

It's recommended to do a dry-run first to see if it is well configurated with the following command:

`sudo docker exec -it espocrm-certbot certbot renew --dry-run`

If the dry run success, the following command can be executed:

`sudo docker exec -it espocrm-certbot certbot renew`

## ACME challenge error when renewing the certificate

This is caused because letsencrypt doesn't have access to the acme-challenge folder through port 443 (HTTPS), only through port 80 (HTTP). To solve it we've to edit the following file:

`/var/www/espocrm/data/nginx/conf.d/default.conf`

In the server section listening on 443 we have to add the following lines (copied from the server section listening on 80):

```
     location /.well-known/acme-challenge/ {
       root /var/www/certbot;
   }
```

After that, reboot the nginx docker container:

`sudo docker-compose -f /var/www/espocrm/docker-compose.yml restart espocrm-nginx`

If docker-compose is not found we should install it:

`sudo apt install docker-compose`

Then renew the certificate:

`sudo docker exec -it espocrm-certbot certbot renew`

And reboot the nginx server again:

`sudo docker-compose -f /var/www/espocrm/docker-compose.yml restart espocrm-nginx`

# Single Sign On Active Directory

Based on the following [manual](https://devcrm.it/how-to-configure-microsoft-sso/)

1. Log in to the Azure portal or [Entra Admin Center (for non-Azure, 365 tenants](https://entra.microsoft.com/)
2. Select the “Azure Active Directory” option from the left-hand menu
3. Select the “App registrations” option
4. Click on the “New registration” button
5. Enter a name for the app (e.g. EspoCRM)
7. Click on the “Register” button to create the app and get the “Application (client) ID”.

Now that you have the necessary information from the Azure portal, you can configure EspoCRM for Office 365 integration. To do this, follow these steps:

1. In your EspoCRM instance, go to Administration -> Authentication and change the Authentication Method to “OIDC”.
2. Disable 'Only one auth token per user'
3. If your Active Directory SSO has 2 factor authentication then disable 'Enable 2-Factor Authentication' (or you will have double 2FA). Otherwise enable.
4. Enable 'Disable password recovery'. Passwords have to be recovered through the Active Directory regular process
5. In the Azure Portal, in the App Registration, go to API permissions. Set the following permissions:
 ![image](https://github.com/rodekruis/EspoCRM-knowledge-base/assets/62642010/42efab4d-e577-42a8-a140-7c8d1ce19c61)
7. Scroll down to the “OIDC” section in EspoCRM and enter the “Application (client) ID” that you copied from the Azure Portal into the “Client ID” field.
8. In the Azure Portal, go to the “Certificates & secrets” tab on the left-hand side and click on the “New client secret” button to create a new secret key for your app.
9. Copy the value of the newly created secret key and paste it into the “Client Secret” field in the “OIDC” section of EspoCRM.
10. In the Azure Portal, go to the “Authentication” tab on the left-hand side and paste the “Authorization Redirect URI” that you copied from EspoCRM into the “Web Redirect URIs” section.
11. In the Azure Portal, go to the Overview page, and in the right screen, click Endpoints
  1. In EspoCRM, copy the “OAuth 2.0 authorization endpoint (v2)” value from the “Endpoints” section of your Azure app and paste it into the “Authorization Endpoint” field in the “OIDC” section.
  2. Copy the “OAuth 2.0 authorization endpoint (v2)” value from the “Endpoints” section of your Azure app and paste it into the “Authorization Endpoint” field in the “OIDC” section, inside EspoCRM.
  3. Similarly, copy the “OAuth 2.0 token endpoint (v2)” value and paste it into the “Token Endpoint” field.
  4. Open the “OpenID Connect metadata document endpoint” in your browser, copy the value of the “jwks_uri” parameter, and paste it into the “JSON Web Key Set Endpoint” field in EspoCRM. Also, copy the value of the “end_session_endpoint” parameter and paste it into the “Logout URL” field in EspoCRM.
10. Change content of Username Claim in EspoCRM to email. Thanks to that username will be matched by email address from Microsoft.
11. Ensure all Users in Espocrm have their Email address as username (can be migrated using a report and workflow, or a formula script)
12. Disable checkbox under Create User, unless you want all users in the Active Directory to have access to the CRM by default
13. Enable checkbox under Allow OIDC login for admin users.
14. Enable fall back login for admin users. Disable for regular users 
15. Finally click on the “Save” button in EspoCRM.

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

# Set up outbound email configuration
EspoCRM documentation can be found [here.](https://docs.espocrm.com/user-guide/imap-smtp-configuration/#smtp-configuration)

Prerequisites: 
* SMTP server (e.g. smtp.sendgrid.net)
* API key
* API secret

Note: most Outlook accounts don't support SMTP service. 

Steps to get a SMTP server **with** Sendgrid:
1. [?????](https://docs.sendgrid.com/for-developers/sending-email/getting-started-smtp)

Steps to get a SMTP server **without** Sendgrid:
1. ?????

Steps to configure outbound email configuration in EspoCRM:
1. Administration -> Outbound Emails
2. In case of using Sendgrid, use the following settings: (crm@510.global as an example but should be removed later)
![image](https://github.com/rodekruis/EspoCRM-knowledge-base/assets/110089322/947fcfdb-4f9e-40d2-be86-7a7eeaf0ffca)
