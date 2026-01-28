# EspoCRM Installation and Configuration Guide

On this page, you can find documentation and step-by-step guide on how to install EspoCRM.

## Table of Contents
* [Create a Virtual Machine in Azure](#create-a-virtual-machine-in-azure)
* [Installation from script](#installation-from-script)
* [Installation with external MySQL database](#installation-with-external-mysql-database)
* [Security](#security)
* [Cloning a VM in Azure](#cloning-a-vm-in-azure)
* [Dump database from the MySQL container](#dump-database-from-the-mysql-container)

---

## Create a Virtual Machine in Azure

### Introduction
This guide assumes that you are going to host EspoCRM on a Virtual Machine (VM) in Azure. There are other ways to host EspoCRM as well but these are not supported in these docs. These docs are inspired by this [tutorial](https://rodekruis.sharepoint.com/sites/510-Team/Gedeelde%20%20documenten/Forms/AllItems.aspx?id=%2Fsites%2F510%2DTeam%2FGedeelde%20%20documenten%2F%5BPRJ%5D%20Cash%20Thematic%20Area%2FEspoCRM%20Standardized%20documents%2FCreate%20an%20ESPO%20instance%20in%20Microsoft%20Azure%2Epdf&parent=%2Fsites%2F510%2DTeam%2FGedeelde%20%20documenten%2F%5BPRJ%5D%20Cash%20Thematic%20Area%2FEspoCRM%20Standardized%20documents&p=true&ga=1) and this [training of Azure](https://learn.microsoft.com/en-us/training/modules/describe-azure-compute-networking-services/)

* **Resource Group**: A resource group is a container that stores related resources for an Azure solution. In our case, one of our resources would be a virtual machine for EspoCRM. The resources in the resource group can be managed as a group. Generally, add resources that are part of the same project, share the same lifecycle to the same resource group so you can easily deploy, update, and delete them as a group
![image](assets/images/resource_group.png)
* **Virtual Machine**: A Virtual Machine is a compute resource that uses software instead of a physical computer to run programs and deploy apps. EspoCRM can be installed on local computer or laptop. However, we want to ensure that EspoCRM is running non stop. This means your computer would then need to 'act' like a server, meaning it should run all the time. This is sometimes not possible if your laptop is out of power, or has an issue. Therefore, it is recommended to install EspoCRM on a cloud based server.

### Steps to create VM specific for hosting EspoCRM:

1. Go to the Azure Resource Group where you want to create the VM
2. Find in the Azure _Market Place_ and create a new resource called 'virtual machine' (you could check which VMs and regions Azure has in offer [here](https://azure.microsoft.com/en-gb/pricing/vm-selector/))
3. Give the following settings for the **Basics** page. If needed, adapt the settings to your own case.
   - Subscription: your subscription
   - Resource Group: your preferred RG under the selected subscription where the VM will be created within
   - Give it a descriptive name. An example for DEH: `deh-espocrm-[country]-[environment]`
   - Region should be _West Europe_, unless there are specific data requirements. Warning: related resources to this VM configured with other regions could lead to conflicts.
   - Availability options: _Availability zone_
   - Availability zone: _Zones 1_
   - Security Type: _Trusted launch virtual machines_
   - Image: _Ubuntu Server 20.04 LTS - x64 Gen2_ or the latest version
   - VM architecture: _x64_
   - Size: _Standard_DS1_v2 - 1 vcpu, 3.5 GiB memory_ (should be about 40 euros a month)
   - Authentication type: _Password_
   - Username: name your admin VM user name
   - Password: generate a strong password and save it in a password manager like [Bitwarden](https://bitwarden.com/) Make sure to share this password with colleagues in a Bitwarden collection.
   - Public inbound ports: _Allow selected ports_
   - Select inbound ports: _SSH (22), HTTP (80), HTTPS (443)_
4. Following settings for the **Disk** page, or adjust them to your needs: 
   - OS disk size: _Image default (30 GiB)_
   - OS disk type: _Premium SSD (locally-redundant storage)_
   - Delete with VM: _TRUE_
5. Settings for **Networking** page:
   - Create a new virtual network or select an existing one (when would we want to create a new virtual network)
   - Subnet: _default_
   - Public IP: _default_
   - NIC network security group: _Basic_
6. Settings of the next pages **Management**, **Monitoring**, **Advanced**, **Tags** can be kept as default
7. Go to **Review + Create** for final check of the settings and then choose _Create_ to deploy the VM.

**Note:** besides the VM, 5 other resources will also be created. Their names all start with the VM name. They support the VM functions such as disk, IP address, basic network security. In case the VM needs to be removed, those accompanied resources to the VM should be manually removed as well.

8. [Enable automated security updates](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Administration#automated-security-updates)

---

## Installation from script

### Prerequisites:
* Running Ubuntu Server VM with:
   * user name  
   * password (or auth key)
   * ip address
   * Ports 22 open for jumpbox and 443 opened for any
 * Domain with:
   * Domain name with A-record pointing towards the IP of the VM
   * Email

### Steps to install EspoCRM: 

1. Access the VM from a local machine:
```bash
ssh [USER NAME]@[IP ADDRESS]
```

2. There are [three ways](https://docs.espocrm.com/administration/installation-by-script/) to install EspCRM. The preferred way is to install with SSL/TLS certificate but this requires that you have run the next step called 'Steps to 'connect' a public IP address to a URL:'. Run the following commands for using this preferred way:

   **For EspoCRM v8 installation:**
   ```bash
   wget https://raw.githubusercontent.com/rodekruis/espocrm-installer/refs/heads/master/install.sh
   chmod +x install.sh
   sudo bash install.sh -y --ssl --letsencrypt --domain=[YOUR_ESPOCRM_DOMAIN] --email=[YOUR_EMAIL_ADDRESS] --version=8.4.2
   ```

   **For EspoCRM v9 installation:**
   ```bash
   wget https://github.com/espocrm/espocrm-installer/releases/latest/download/install.sh
   sudo bash install.sh -y --ssl --letsencrypt --domain=[YOUR_ESPOCRM_DOMAIN] --email=[YOUR_EMAIL_ADDRESS]
   ```

   **For installation without domain (using IP address only - not recommended):**
   ```bash
   # Run the previous step without the --ssl flag
   # Note: This is not recommended due to security matters with HTTP
   ```

3. When the installation is completed, it will list important details of the Espo instance. Note these down in a password manager (like in a Collection in Bitwarden):
   - Public domain IP address/ URL of Espo instance
   - Admin username, password of Espo instance

4. Login to the newly created EspoCRM instance via the domain (or IP address) to ensure you have access.

If the public IP address/ URL of the Espo instance is not accessible, make sure the Inbound port rules set/created in VM's Network settings to allow any HTTPS and HTTP. For the latter, it is highly recommended to allow HTTP inbound from specific IP addresses such as (yours, office's) to restrict less secured access.

![image](https://github.com/rodekruis/EspoCRM-knowledge-base/assets/45565029/1f3b2e4b-6f9c-421f-8353-0c4a79b1883f)

### Steps to 'connect' a public IP address to a URL: (this is called creating a new DNS rule)

1. Make sure you have access to the Domain Name System (DNS) of the National Society. These docs assume that there is an existing domain. If not, you can buy one via the DNS.
2. Find the page within the DNS where you can add new rule
3. Usually, there are three variables needed when adding an new rule:
    1. Record type: A ([most used type](https://en.wikipedia.org/wiki/List_of_DNS_record_types))
    2. Name: the URL name including the NS domain (e.g. deh.demo.510.global)
    3. Content: the IP address from the VM (e.g. 172.205.203.9)
4. Add this new rule and test it by going to the newly created URL and confirm it leads to the same page as the IP address leads to

### Steps to switch EspoCRM instance from HTTP to secure HTTPS with own SSL certificates **ONLY**

1. In a directory in the EspoCRM instance, e.g. _~/certs_, create a Certificate Signing Request (CSR) and private key files:
   ```bash
   openssl req -new -newkey rsa:2048 -nodes -keyout <domain_ulr>.key -out <domain_ulr>.csr
   ```
   You might need to fill in information when prompted, particularly when your expected url is a subdomain:
      - Country Name
      - Org Name e.g. _org-name_ 
      - Common Name (CN): *.<main-domain> e.g. _*.org-name.com_
      - Subject Alternative Name (SAN): e.g. _org-name.com_

2. Use the CSR file to request a SSL cert. When downloading the SSL cert, choose _nginx_ as server platform. 

3. Reinstall EspoCRM with SSL settings with step 1-2 in this [manual installation](https://docs.espocrm.com/administration/installation-by-script/#manually-advanced-users-only). 

4. Replace the command in step 3 of the manual installation with [this command](https://docs.espocrm.com/administration/installation-by-script/#from-http-to-own-ssltls-certificate). Then continue the manual from step 4.

5. Once finished the manual, add the SSL (_.pem_) and the generated private key (_.key_) with [these steps](https://docs.espocrm.com/administration/installation-by-script/#2-own-ssltls-certificate)

6. You might need to add new inbound rule of the EspoCRM VM (in Azure portal) to allow all HTTPS inbound.

7. The EspoCRM should be accessed via the URL in HTTPS. If so, remove all HTTP inbound rules to disabled insecure connection.

---

## Installation with external MySQL database

Installing EspoCRM with an external [MySQL](https://dev.mysql.com/doc/refman/8.0/en/what-is-mysql.html) database server - instead of hosting the database on the VM itself - makes the system more robust and scalable in case of high volume and/or flow of data, and it is therefore recommended in those scenarios.

These instructions follow the [manual installation](https://docs.espocrm.com/administration/installation/) steps, with some heavy customization.

### Prerequisites and Setup

0. [Create the VM](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Installation/#create-a-virtual-machine-in-azure), if not already done

1. Download and extract EspoCRM:
```bash
sudo apt install unzip
sudo mkdir /var/www
wget https://www.espocrm.com/downloads/EspoCRM-X.X.X.zip
unzip EspoCRM-X.X.X.zip -d /var/www/espocrm
cd /var/www/espocrm/EspoCRM-X.X.X
sudo find data -type d -exec chmod 775 {} +
sudo chown -R 33:33 .
```

2. Install and configure Nginx:
```bash
sudo apt update
sudo apt install nginx -y
sudo systemctl enable nginx
```

3. Install PHP and extensions:
```bash
sudo apt install php8.3 -y
sudo apt install php8.3-fpm php-mbstring php8.3-zip php8.3-gd php8.3-mysql php8.3-curl php8.3-xml -y
```

4. Configure PHP settings by editing `/etc/php/8.3/cli/php.ini`:
```bash
sudo nano /etc/php/8.3/cli/php.ini
```
Update these lines:
```ini
max_execution_time = 180
max_input_time = 180
memory_limit = 256M
post_max_size = 50M
upload_max_filesize = 50M
```

5. Configure Nginx default site `/etc/nginx/sites-available/default`:
```bash
sudo nano /etc/nginx/sites-available/default
```
Add index.php to the list:
```nginx
index index.php index.html index.htm index.nginx-debian.html;
```

Uncomment and modify the PHP block:
```nginx
location ~ \.php$ {
    include snippets/fastcgi-php.conf;
    fastcgi_pass unix:/run/php/php8.3-fpm.sock;
}
```

Uncomment the .htaccess block:
```nginx
location ~ /\.ht {
    deny all;
}
```

6. Replace `/etc/nginx/nginx.conf` entirely (make sure to replace EspoCRM-X.X.X with your version):
```bash
sudo nano /etc/nginx/nginx.conf
```

```nginx
worker_processes  1;
user www-data www-data;
 
events {
    worker_connections  1024;
}
 
http {
    include       mime.types;
    default_type  application/octet-stream;
 
    sendfile        on;
    keepalive_timeout  65;
 
server {
    listen 80 default_server;
    listen [::]:80 default_server;
 
    server_name localhost; # domain name
 
    charset utf-8;
    index index.html index.php;
 
    client_max_body_size 50M;
    keepalive_timeout 300;
    types_hash_max_size 2048;
 
    server_tokens off;
    fastcgi_send_timeout 300;
    fastcgi_read_timeout 300;
 
    gzip on;
    gzip_types text/plain text/css text/javascript application/javascript application/json;
    gzip_min_length 1000;
    gzip_comp_level 9;
 
    root /var/www/espocrm/EspoCRM-X.X.X/public/;
 
    access_log  /var/logs/host.access.log;
    error_log  /var/logs/host.error.log info;
 
    location /client {
        root /var/www/espocrm/EspoCRM-X.X.X/;
        autoindex off;
 
        location ~* ^.+\.(js|css|png|jpg|svg|svgz|jpeg|gif|ico|tpl)$ {
            access_log off;
            expires max;
        }
    }
 
    location = /favicon.ico { access_log off; log_not_found off; }
    location = /robots.txt  { access_log off; log_not_found off; }
 
    location ~ \.php$ {
        fastcgi_pass unix:/run/php/php-fpm.sock;
        include fastcgi_params;
        fastcgi_index index.php;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        fastcgi_param QUERY_STRING $query_string;
    }
 
    location /api/v1/ {
        if (!-e $request_filename){
            rewrite ^/api/v1/(.*)$ /api/v1/index.php last; break;
        }
    }
 
    location /portal/ {
        try_files $uri $uri/ /portal/index.php?$query_string;
    }
 
    location /api/v1/portal-access {
        if (!-e $request_filename){
            rewrite ^/api/v1/(.*)$ /api/v1/portal-access/index.php last; break;
        }
    }
 
    location ~ /(\.htaccess|\web.config|\.git) {
        deny all;
    }
}
 
    include servers/*;
}
```

7. Create log directory and restart services:
```bash
sudo mkdir -m 777 /var/logs
sudo systemctl restart nginx php8.3-fpm
```

8. If you navigate in your browser to the IP address of the VM you should now see the EspoCRM installation page

### Database Setup

9. Create an MySQL server and database: `Marketplace` > `Azure Database for MySQL Flexible Server`

10. Configure MySQL server from Azure Portal:
   - Go to `Settings` > `Databases` > `+ Add` > create a new database called `espocrm`
   - Go to `Settings` > `Server parameters` and select `require_secure_transport`: `OFF` (only temporarily)
   - Go to `Settings` > `Networking` and select `Allow public access from any Azure service within Azure to this server`

11. Complete EspoCRM installation:
   - Go back to the EspoCRM installation page and proceed with installation
   - Select `Platform`: `MySQL / MariaDB`
   - Insert database server credentials:
     - `Host Name`: `XXX.mysql.database.azure.com:3306`
     - `Database Name`: `espocrm`
   - Ignore any warnings of failed requirements

### Secure Database Connection

12. Download and configure SSL certificate:
```bash
# From Azure Portal > MySQL database resource, download SSL certificate
# Copy certificate to EspoCRM VM
scp ./DigiCertGlobalRootCA.crt.pem <espo-username>@<espo-ip-address>:<your-home-dir>
sudo mv DigiCertGlobalRootCA.crt.pem /var/www/espocrm/EspoCRM-X.X.X/data/certs
```

13. Edit the Espo configuration file `config-internal.php`:
```bash
sudo nano /var/www/espocrm/EspoCRM-X.X.X/data/config-internal.php
```
Add under `database` section:
```php
'sslCA' => 'data/certs/DigiCertGlobalRootCA.crt.pem'
```

14. Re-enable secure transport:
   - Go back to Azure Portal > MySQL database resource > `Server parameters`
   - Set `require_secure_transport`: `ON`

---

## Reinstall
If a VM already has EspoCRM installed, and you want to completely reinstall it, so completely wipe it clean, the following can be used.

Please note that all customization will be lost! This is most likely only used in development phase.

`sudo bash install.sh --clean`

## Security

The following recommendations follow two dedicated EspoCRM penetration tests (see [here](https://rodekruis.sharepoint.com/sites/510-Team/_layouts/15/guestaccess.aspx?share=Eeg1Sf1COPREqHhyVOxMOtYBPVHY-WRSW60oUeMhRpXwZg&e=paiyBC) and [here](https://github.com/user-attachments/files/15511591/PRAUDIT_IFRC_Digital_Engagement_Hub_security_test_20240530.xlsx)) and a [server hardening assessment](https://rodekruis.sharepoint.com/sites/510-Team/_layouts/15/guestaccess.aspx?share=EZ6wHkeflb9NhCDzQgRCCb8BfG6pOp5h2f2lIHxNP-ZMrw&e=NEUHrR), see those documents for the rationale and more details.

### Web Application Security

#### Enforce short session timeout, strong passwords and 2FA

In `Administration` > `Authentication` select:
* Auth Token Max Idle Time (hours): 4
* Enable 2-Factor Authentication: yes
* Force regular users to set up 2FA: yes
* Length of generated passwords: 10
* Minimum password length: 10
* Number of letters required in password: 2
* Password must contain letters of both upper and lower case: yes
* Number of digits required in password: 1

##### Set up user roles with no right to disable 2 factor authentication

When setting up roles, make sure that users are not able to disable mandatory 2 factor authentication:
* Within the role
* Under `Field Level`
* Go to entity `Users`
* Set `Type` to Read -> no

Extra information: If this is not done, users can disable 2FA from their user page. If `Force regular users to set up 2FA` is set to `yes` (as above), when the user logs out and logs in again, (s)he is enforced to set up 2FA. Still, this means that in the meanwhile 2FA is disabled for that user.

#### Disable iframe dashlet to prevent XSS attack

```bash
sudo rm /var/www/espocrm/data/espocrm/application/Espo/Resources/metadata/dashlets/Iframe.json
sudo /var/www/espocrm/command.sh rebuild
```

#### Enable security headers

```bash
sudo nano /var/www/espocrm/data/espocrm/data/config-internal.php
```

Check if the following is already in this file and if not, add the appropriate lines:
```php
'clientSecurityHeadersDisabled' => false,
'clientCspDisabled' => false,
'clientCspScriptSourceList' => [
   0 => 'https://maps.googleapis.com'
 ],
'clientStrictTransportSecurityHeaderDisabled' => false,
'clientXFrameOptionsHeaderDisabled' => false,
```

### Linux Hardening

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

#### [510 only] Setup Access to VM with Jumpbox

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

## Restoring installation to a new VM

### Preparation

- Create backup of the VM in Azure
- Optionally, create a new virtual network in the same resource group as the VM you are trying to restore. Create a new resource (resource name "Virtual network"). Fill in the name of the virtual network and leave all default settings.
- Optionally, create a new storage account in same resource group as VM. Go to Azure Portal homepage. Open the topleft menu, click storage accounts or create a new resource and select Azure Storage solution for Sentinel. Click create. Fill in the name and leave the rest at default setting.

### Restore backup in a new VM

- Navigate to the VM -> Backup + disaster recovery. 
- Find the backup you want to restore and click on restore VM 
    - "Restore target": "Create New"
    - "Restore type": "Create new Virtual Machine"
    - "Subscription": to be determined
    - "Resource Group": same as VM to be restored
    - "Virtual Network": optionally the newly created virtual network
    - "Subnet": leave default value
    - "Staging Location": optionally the newly created storage account 

### Configure network access

- For the new VM, if the IP has not been created, create a new one (Create resource -> Public IP Address, leave all settings to default) and then associate it with the new VM's Network Interface . 
- If a Network Security Group has not been created, create it, and associate it with the VM and open ports SSH (22), HTTPS (443) and HTTP only if you don't have a valid SSL certificate (80). Go to create new resource -> Network Security Group. Optionally, manually copy paste the rules from the existing network security group associated with the VM to be restored. Then go to the new VM's Network Interface -> settings -> network security group -> select newly created Network Security Group

### Re-configure EspoCRM URL

- Once cloned, the IP might redirect to the original VM. To solve that, ask Maarten or Jacopo to make the new IP address point towards the domain name you want to use for the new environment (they need to change this in the DNS server). Also, you need to change the siteURL the Espo installation is pointing towards. See steps below
- update the ip address in the docker-compose.yml (if using docker)

### Troubleshooting

#### If Apache2 is serving webs from the new VM

```bash
# Log-in through SSH and uninstall Apache2
sudo apt remove apache2

# Reboot the docker containers
sudo docker-compose -f /var/www/espocrm/docker-compose.yml restart
```

### Restoring the database

To restore the database you can either (1) create an sql dump of the old database and restore it into the new database or (2) recover a backup of the database

#### Dump database from the MySQL container

To get a dump of the database, you will need to get the MySQL root password first:
```bash
cat /var/www/espocrm/docker-compose.yml
```
Then copy the root mysql password to be found as `MYSQL_ROOT_PASSWORD`

Create a directory to store the backups:
```bash
mkdir ~/backups
```

Execute the database dump:
```bash
sudo docker exec -ti espocrm-db /usr/bin/mariadb-dump -u root --password=<PASSWORD> espocrm > ~/backups/mysqldump_<DATE>.sql
```

### Restore backup of the database

- Navigate to to (MySQL) database in Azure portal
- Go to Setting -> Backup and Restore. 
- If no backup available, run one through by clicking Backup
- For the relevant Backup, click Fast Restore
- Azure will automatically create a new database resource with the same specifications as the database you are restoring
- After deployment, go to Settings -> Networking and update Firewall rules. Under firewall rule name enter a new rule with the ip address of the new VM as start and end ip address
- You might want to create a new MySQL user for the test environment. If that user is then used by the test environment, you know for 110% sure you cannot make changes in the production database. To do so take the following steps:
    - Go to the database and navigate to Settings -> Connect ->  Connect from browser or locally
    - Run the shown script in a Linux shell (you could login to the new VM). You might have to install the MySQL client:
    ```bash
    sudo apt install mysql-client-core-8.0
    ```
    - You will need the password of the MySQL user of the original database
    - Check all databases:
    ```sql
    SHOW DATABASES;
    ```
    - Select the relevant database:
    ```sql
    USE your_database_name;
    ```
    - Optionally check out if all tables are in the database:
    ```sql
    SHOW TABLES;
    ```
    - Create a new user in Bitwarden
    - Create the new test user:
    ```sql
    CREATE USER 'new_user'@'%' IDENTIFIED BY 'your_secure_password';
    ```
    - Grant all privileges to the new user:
    ```sql
    GRANT ALL ON `<db-name>`.* TO '<username>'@'%';
    ```

### Connect new database to EspoCRM

- Go to the new database resource
- Navigate to Settings -> Networking
- Click Download SSL Certificate. This will send you to an Azure docs page where you will find the link to download the certificate.
- Open a command prompt and navigate to the folder where you saved the certificate
- Move the file to the new VM. Make sure your local ip address has access to the VM (if needed, add a firewall rule for this):
```bash
scp ./<certificate-file> <ssh-username>@<new-vm-ip>:/home/<your-home-dir>
```

- SSH into the vm and navigate to your home directory:
```bash
ssh <ssh-username>@<new-vm-ip>
cd /home/<your-home-dir>
```

- Move the certificate file:
```bash
sudo mv ./<certificate-file> /var/www/espocrm/data/espocrm/data
```

- Set proper permissions:
```bash
cd /var/www/espocrm/data/espocrm/data
sudo chown www-data:www-data <certificate-file>
```

- Edit config-internal.php:
```bash
sudo nano /var/www/espocrm/data/espocrm/data/config-internal.php
```

Update the following settings:
   - Adjust "host" to the public url of the server-name of the new database
   - Make sure the dbname is still correct
   - Adjust user to newly created user (if applicable)
   - Adjust password to newly created user (if applicable)
   - Adjust sslCA to point to the new ssl certificate (only adjust the name of the certificate, the path /var/www/html/data/ path can remain as is)
   - Check if actualDatabaseType and actualDatabaseVersion are set correctly (both can be found in Azure resource)

- Edit config.php:
```bash
sudo nano /var/www/espocrm/data/espocrm/data/config.php
```
   - Change field siteUrl to url of new vm

- Optionally remove the mysql container in the docker-compose file since we are using an external database:
```bash
cd /var/www/espocrm
sudo nano docker-compose.yml
```
   - Remove the mysql service from the docker-compose file
   - In the espocrm service, remove the "depends-on" part
   - In the same espocrm service set the fields ESPOCRM_DATABASE_HOST, ESPOCRM_DATABASE_USER and ESPOCRM_DATABASE_PASSWORD to the correct values for the external database
   - Run:
   ```bash
   docker compose up -d --build
   ```

### Reset SSL certificate on new VM

```bash
# Stop the server because certbot needs port 80
docker stop espocrm-nginx

# Install certbot if needed
sudo apt-get install certbot

# Create a new ssl certificate for the new domain name
sudo certbot certonly --standalone -d <new domain name>
```

This creates folders at `/etc/letsencrypt/live/<new domain name>` and `/etc/letsencrypt/archive/<new domain name>`. We need to move these files to the nginx docker container:

```bash
# Copy the archive folder into the container
docker cp /etc/letsencrypt/archive <container id>:/etc/nginx/ssl

# Enter the nginx container
docker exec -it <nginx container> bash

# Copy the certificates
cp /etc/letsencrypt/archive/<new domain name>/chain2.pem /etc/nginx/ssl/live/<new domain name>/chain.pem 
cp /etc/letsencrypt/archive/<new domain name>/fullchain2.pem /etc/nginx/ssl/live/<new domain name>/fullchain.pem
cp /etc/letsencrypt/archive/<new domain name>/cert2.pem /etc/nginx/ssl/live/<new domain name>/cert.pem
cp /etc/letsencrypt/archive/<new domain name>/privkey2.pem /etc/nginx/ssl/live/<new domain name>/privkey.pem
```
Also update all references to the old domain name and pointers to old domain name sll certificates in the nginx configuration to use the new domain name;
```
# update config
cd /etc/nginx/conf.d
nano default.conf

# Leave container
exit
```
# Start nginx
docker start espocrm-nginx
```

### Final considerations

- Be sure that none of the test projects is using textit.
- Deactivate any active workflows that might still run on the copied production data (e.g. "Send messages" and "Get message status").

---

## Support and Resources

For additional help and resources:
- [EspoCRM Official Documentation](https://docs.espocrm.com/)
- [EspoCRM Community Forum](https://forum.espocrm.com/)
- [Azure Documentation](https://docs.microsoft.com/en-us/azure/)

---

*This guide was created for the 510 Red Cross Red Crescent organization. For questions or updates, please contact the technical team.*
