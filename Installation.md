# Installation from script - SSL by letsencrypt

Prerequisites:
* Running Ubunty Server VM with:
   * user name  
   * password (or auth key)
   * ip address
   * Ports 22 open for jumpbox and 443 opened for any
 * Domain with:
   * Domain name with A-record pointing towards the IP of the VM
   * Email

Additional instructions:
- [Installation by script in EspoCRM docs](https://docs.espocrm.com/administration/installation-by-script/)

Steps:
1. Open Windows PowerShell
2. connect to the VM: `ssh [USER NAME]@[IP ADDRESS]`
3. `wget https://github.com/espocrm/espocrm-installer/releases/latest/download/install.sh`
4. `sudo bash install.sh -y --ssl --letsencrypt --domain=[DOMAIN NAME] --email=[EMAIL]` please substitute items with `[]`
5. After the installation script is done, username and password will be printed in bash. 
6. Login to the specific EspoCRM instance

# Cloning a VM in Azure

## Preparation
- Create backup of the VM in Azure

## Restore backup in a new VM
- Click on restore the VM and in the "Restore type" select "Create new Virtual Machine".

## Configure network access
- For the new VM, if the IP has not been created, create a new and then associate it with the VM interface
- If a Network Security Group has not been created, create it, associate it with the VM and open ports SSH (22) and HTTPS (443)


## Re-configure EspoCRM URL
- Once cloned, the IP will rediret to the original VM. To solve that, you can re-run the installation script with:
```
bash install.sh -y --ssl --letsencrypt --domain=<NEW-URL> --email=<YOUR-EMAIL-ADDRESS>
```
N.B. if you will not use a custom domain - e.g. if the EspoCRM instance is for demo or training - simply do
```
bash install.sh -y
```

## Final configuration

- Pay attention to the URL, it may happen that the new VM keeps redirecting to the original one. In that case go to the page `https://<NEW-URL>/#Admin/settings` and change the Site URL to the new URL.
- Be sure that none of the test projets is using textit.
- Deactivate the workflows "Send messages" and "Get message status".

## Troubleshooting

### If Apache2 is serving webs from the new VM.
- Log-in through SSH and uninstall Apache2:
  `sudo apt remove apache2`
- Reboot the docker containers:
  `sudo docker-compose -f /var/www/espocrm/docker-compose.yml restart`

# Dump database from the MySQL container


To get a dump of the database, you will need to get the MySQL root password first from the dockercompose file:
```
cat /var/www/espocrm/docker-compose.yml
```
Then copy the root mysql password to be found as `MYSQL_ROOT_PASSWORD`

Good practice is to create a dir to store the backups:
```
mkdir ~/backups
```

Next, go into the docker container of the mysql and execute bash replacing <PASSWORD> by the password and <DATE> by the date:
```
sudo docker exec -ti espocrm-db /usr/bin/mariadb-dump -u root --password=<PASSWORD> espocrm > ~/backups/mysqldump_<DATE>.sql
```
# Security

## Limit ports to 80 and 443

1. Go to the VM in Azure
2. Go to the Networking tab
3. Click 'create port rule' with settings: 
   * Source: IP Addresses: Any
   * Source port ranges: *
   * Destination: Any
   * Destination port ranges: 80
   * Protocol: Any
   * Action: Allow
   * Priority: 310
   * Description (optional): http
4. Do the same for port 443 (https)

## Setup Access to VM with Jumpbox

A jumpbox for a Virtual Machine is a secure gateway server that provides controlled access to other VMs within a network, often used for administrative tasks and enhanced security.

Assumptions: 
* you are using a Virtual Machine in Azure and have the correct permissions to change settings.
* you already have an existing jumpbox 

### Setup the Jumpbox for the specific VM:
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

### Access the VM via Jumpbox
1. To access the VM with the jumpbox, go to your preferred SSH-client ([PuTTY ](https://www.putty.org/)for example) and login with: <YOUR_USERNAME>@<JUMP_IP_ADDRESS> and port 22 (<YOUR_USERNAME> is usually your full email address)
2. Go to [https://microsoft.com/devicelogin](https://microsoft.com/devicelogin) and enter <YOUR_ONE_TIME_CODE> to authenticate. Follow the verification process and hit 'enter' in the SSH-client when ready.
3. Now you can enter the VM of your choice by using the command `ssh <USER>@<VM_IP_ADDRESS>` (user is usually `espoadmin`) and the relevant password. 
