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