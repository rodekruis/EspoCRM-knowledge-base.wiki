# External MySQL database server for EspoCRM

On this page, you can find documentation and step-by-step guide on how to set up an external database for your EspoCRM.


## Introduction
EspoCRM when set up is ready equipped with its internal relational database from [MySQL](https://dev.mysql.com/doc/refman/8.0/en/what-is-mysql.html), or [MariaDB](https://aws.amazon.com/compare/the-difference-between-mariadb-vs-mysql/) on recent versions. The database locates within an installation folder of the EspoCRM, dockerised.

With the increase of data flow and its relationships between each other when operating, we want to ensure that EspoCRM is able to running non stop. This means the database should not be limited by the VM storage size but should be set in secure, scalable way and ensure its performance.

Therefore, it is recommended to set up for the EspoCRM instance an external database preferably in a cloud server as the [Azure VM for EspoCRM](Installation.md#install-a-virtual-machine-for-espocrm-in-azure).

This guide assumes that you have an EspoCRM hosted an Azure Virtual Machine (VM). This guide is inspired by this [detailed tutorial](https://rodekruis.sharepoint.com/sites/510-Team/Gedeelde%20%20documenten/%5BPRJ%5D%20Cash%20Thematic%20Area/EspoCRM%20Standardized%20documents/Create%20an%20external%20database%20for%20ESPO%20instance.pdf?csf=1&web=1&e=aOJGVY).

## Set up
### Step 1: Dump existing EspoCRM database
The goal is to export the current internal EspoCRM database into a file to be copied to the external database server.

From a terminal, enter the VM of the EspoCRM instance which you want to dump its database, with `ssh` for instance:
`ssh <vm-username>@<vm-ip-address>` 

There, open the _docker-compose_ file using the command below, find and note down the root password of the current database (to be found as `MARIADB_ROOT_PASSWORD`) under `espocrm-db` service:
`cat /var/www/espocrm/docker-compose.yml`
![image](assets/images/espodb_root_pw.png)

As a good practice, create a directsory to store data backup copies:
`mkdir ~/backups`

Next, export the current EspoCRM database (inside its own docker container) into a .sql file in the _backups_ folder by executing the command below. Use the root password above, and name the sql file with a date for tracking version:
`sudo docker exec -ti espocrm-db /usr/bin/mariadb-dump -u root --password=<PASSWORD> espocrm > ~/backups/mysqldump_<DATE>.sql
`

Once done, the file .sql should be created in the backups folder. The exporting might take long depending on how large the exisiting database is.

### Step 2: Create a new MySQL database server

1. Go to the Azure Resource Group where you want to create a new database server. It is ideally in the same resource group with the EspoCRM VM
2. Find in the Azure _Market Place_ and create a new resource called 'Azure Database for MySQL Flexible Server'
3. Give the following settings for the **Basics** page. If needed, adapt the settings to your own case.
    - Subscription: your subscription
    - Resource Group: your preferred RG under the selected subscription where the VM will be created within
    - Give it a descriptive name. An example for DEH: `[country]-[project]-[environment]`
    - Region (region of hosting centre): select the region depending on your country location and data privacy policy
    - MySQL version: select the latest version.
    - Workload type and Compute+storage accordingly to your plan
    - Authentication method: _MySQL authentication only_ and set username and password to enter the server. Generate a strong password and save it in a password manager like [Bitwarden](https://bitwarden.com/)
4. The following settings for the **Networking** page. Adjust to your plan if needed.
    - Connectivity method: _Public access and Private endpoint_
    - Public access: check _Allow public access ..._
    - Firewall rules: when the option above checked, set the firewall rule by adding the EspoCRM instance VM IP address to allow this only IP address to access the server. Your current IP address should also be added to the firewall rules for later setup steps
    - Private endpoint: beside the public access setting, this option increases an secure access to the server via an private URL endpoint. Set one up at _Add private endpoint_. The endpoint resource should be in the same resource group and choose the default virtual network/subnet.
5. Settings of the remaining pages can be kept as default
6. Go to **Review + Create** for final check of the settings and then choose _Create_ to deploy the MySQL database server.
![image](assets/images/azure_mysql.png)

### Step 3: Configure the MySQL database

Continue in the VM terminal from step 1.

1. Access to the MySQL database server

    Go to the created MySQL resource in the resource group, in the Connect tab, copy the sample cmd line _Connect from browser or locally_. 

    From the terminal, paste the command to enter the mySQL server. Use the password created in step 2 when prompted.
    
    ![image](assets/images/mysql_connect.png)

    MySQL package should be installed to execute MySQL command lines: `sudo apt install mysql-client-core-8.0`

2. Create a database and a database user

    You should be accessed to the MySQL server via the CLI. From here, SQL is the main language for communicating with the server.

    Create a database container: `CREATE DATABASE <db-name>;`

    Create a new MySQL user, password and grant the user all permissions to the created database:
    ```
    CREATE USER '<username>'@'%' IDENTIFIED BY '<password>';
    GRANT ALL ON <db-name>.* TO '<username>'@'%';
    ```
    ![image](assets/images/mysql_cli.png)
    
3. Copy data dump to the new database

    Exit the connection to the database server and return to the VM. Copy the dump .sql created in step 1 to the created database in the server in the previous step :
    ```
    mysql -h espo-db.mysql.database.azure.com -u <username> -p --database <db-name> < mysqldump_<date>.sql;
    ```

4. Point EspoCRM to the external database
    In the VM, go to the EspoCRM data configuration directory :
    `cd /var/www/espocrm/data/espocrm/data`

    Edit the _config-internal.php_ file using your preferred text editor (e.g. [VIM](https://www.linuxfoundation.org/blog/blog/classic-sysadmin-vim-101-a-beginners-guide-to-vim)) by changing :
    - _host_, _username_, _password_ of the created user of the database, 
    - _actualDatabaseType_ to _"mysql"_, _actualDatabaseVersionto_ to its version (e.g _8.0_)

    ![image](assets/images/config_internal_php.png)

    Restart the docker container with the command below. The external MySQL database should then be connected to the Espo.
    `docker-compose restart` 

### [Optional] Secure connection to the database server

The secure connection here is done with SSL certificate provided by Azure MySQL.
1. Download the SSL certificate from the _Networking_ of the Azure MySQL database resource.
![image](assets/images/SSL_cert.png)
2. Copy the certificate to the Espo VM under `/var/www/html/data/` using the command:
```
scp .\<certificatename>.crt.pem <espo-username>@<espo-ip-address>:/home/espo_admin
sudo mv DigiCertGlobalRootCA.crt.pem /var/www/espocrm/data/espocrm/data
```
3. Edit the Espo data configuration file config-internal.php by adding file under `database` this line:
`'sslCA' => '/var/www/html/data/ <certificatename>.crt.pem'`
4. Restart the docker and SSL should be then used.
`docker-compose restart`


