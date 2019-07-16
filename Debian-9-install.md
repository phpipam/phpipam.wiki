# Install prerequisite 
```
sudo apt update
sudo apt upgrade -y
sudo apt-get install  fping php7.0-snmp apache2 mariadb-server php php-pear php7.0-gmp php7.0-mysql php7.0-mbstring php7.0-gd php7.0-mcrypt php7.0-curl git -y 
```
# Making Mysql secure
```
sudo mysql_secure_installation
```

# download phpIPAM
```
sudo git clone --recursive https://github.com/phpipam/phpipam.git /var/www/phpipam
cd /var/www/phpipam
sudo git checkout -b 1.4 origin/1.4
```

# Config files
Copy config.php, and if need make any change you need.
```
sudo cp -v  config.dist.php config.php 
sudo nano config.php 
```
## apache2 config
```
sudo nano /etc/apache2/sites-available/000-default.conf
```
Example config of apache:
```
<VirtualHost *:80>
	DocumentRoot /var/www/phpipam
	<Directory "/var/www/phpipam">
		Options FollowSymLinks
		AllowOverride all
		Order allow,deny
		Allow from all
	</Directory>
	ErrorLog ${APACHE_LOG_DIR}/error.log
	CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>

```
Enable apache2 rewrite and restarting the service.
```
sudo a2enmod rewrite
sudo service apache2 restart
```
Add pingcheck and discovery to cron, if you wanted it to be able to auto update.
```
echo "# update host statuses every 5 minutes
*/5 * * * * www-data /usr/bin/php /var/www/phpipam/functions/scripts/pingCheck.php >> /dev/null 2>&1
*/5 * * * * www-data /usr/bin/php /var/www/phpipam/functions/scripts/discoveryCheck.php >> /dev/null 2>&1" | sudo tee /etc/cron.d/phpipam
```
## change owner of install folder
```
sudo chown www-data:www-data -R /var/www/phpipam/
```
## Update file access 
```
cd /var/www/phpipam/
sudo find . -type f -exec chmod 0644 {} \;
sudo find . -type d -exec chmod 0755 {} \;
```
# Make a Mysql user
Modife USER and PASSWORD to fit you, this is user will have access to **ALL** databases.
This is a user to create user and database for phpIPMI via the html interface. 
```
[root@ipam ~]# mysql -u root -p
CREATE USER 'USER'@'localhost' IDENTIFIED BY 'PASSWORD';
GRANT ALL PRIVILEGES ON *.* TO 'USER'@'localhost' with grant option;
FLUSH PRIVILEGES;
```
#