On this page, you can find documentation and step-by-step guide on how to install EspoCRM.

* [Install a Virtual Machine for EspoCRM in Azure](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Installation#install-a-virtual-machine-for-espocrm-in-azure)
* [Installation of EspoCRM from script](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Installation#installation-of-espocrm-from-script)
* [Security](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Installation#security)
* [Cloning a VM in Azure](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Installation#cloning-a-vm-in-azure)
* [Dump database from the MySQL container](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Installation#dump-database-from-the-mysql-container)

# Install a Virtual Machine for EspoCRM in Azure 

### Introduction
This guide assumes that you are going to host EspoCRM on a Virtual Machine (VM) in Azure. There are other ways to host EspoCRM as well but these are not supported in these docs. These docs are loosely inspired by this [tutorial](https://rodekruis.sharepoint.com/sites/510-Team/Gedeelde%20%20documenten/Forms/AllItems.aspx?id=%2Fsites%2F510%2DTeam%2FGedeelde%20%20documenten%2F%5BPRJ%5D%20Cash%20Thematic%20Area%2FEspoCRM%20Standardized%20documents%2FCreate%20an%20ESPO%20instance%20in%20Microsoft%20Azure%2Epdf&parent=%2Fsites%2F510%2DTeam%2FGedeelde%20%20documenten%2F%5BPRJ%5D%20Cash%20Thematic%20Area%2FEspoCRM%20Standardized%20documents&p=true&ga=1)

* **Resource Group**: A resource group is a container that stores related resources for an Azure solution. In our case, one of our resources would be a virtual machine for EspoCRM. The resources in the resource group can be managed as a group. Generally, add resources that are part of the same project, share the same lifecycle to the same resource group so you can easily deploy, update, and delete them as a group
![image](assets/images/resource_group.png)
* **Virtual Machine**: A Virtual Machine is a compute resource that uses software instead of a physical computer to run programs and deploy apps. EspoCRM can be installed on local computer or laptop. However, we want to ensure that EspoCRM is running non stop. This means your computer would then need to ‘act’ like a server, meaning it should run all the time. This is sometimes not possible if your laptop is out of power, or has an issue. Therefore, it is recommended to install EspoCRM on a cloud based server.


### Steps to create VM specific for hosting EspoCRM:
1. Go to the Azure Resource Group where you want to create the VM
2. Find in the Azure _Market Place_ and create a new resource called 'virtual machine'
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
   - Password: generate a strong password and save it in a password manager like [Bitwarden](https://bitwarden.com/)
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

# Installation of EspoCRM from script 

### Prerequisites:
* Running Ubunty Server VM with:
   * user name  
   * password (or auth key)
   * ip address
   * Ports 22 open for jumpbox and 443 opened for any
 * Domain with:
   * Domain name with A-record pointing towards the IP of the VM
   * Email

### Steps: 
1. Access the VM from a local machine (`ssh [USER NAME]@[IP ADDRESS]`)
2. There are [three ways](https://docs.espocrm.com/administration/installation-by-script/) to install EspCRM. The preferred way is to install with SSL/TLS certificate. Run the following commands:
   1. `wget https://github.com/espocrm/espocrm-installer/releases/latest/download/install.sh`
   2. `sudo bash install.sh -y --ssl --letsencrypt --domain=[YOUR_ESPOCRM_DOMAIN] --email=[YOUR_EMAIL_ADDRESS]`
   3. In case you do not have a domain and need to use an IP address to access EspoCRM page, you can run the previous step without the flag `--ssl`
3. When the installation is completed, it will list important details of the Espo instance. Note these down in a password manager:
   - Public domain IP address/ URL of Espo instance
   - Admin username, password of Espo instance
4. Login to the newly created EspoCRM instance via the domain (or IP address) to ensure you have access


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
