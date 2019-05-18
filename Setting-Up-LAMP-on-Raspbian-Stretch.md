## Update system
`sudo apt-get update` <br>
`sudo apt-get upgrade -y`

## Install Apache2
`sudo apt-get install apache2 -y`<br>
`sudo a2enmod rewrite`<br>
`sudo service apache2 restart`

## Install PHP
`sudo apt-get install php libapache2-mod-php -y`<br>

## Install MySQL
`sudo apt-get install mysql-server php-mysql -y`<br>
`sudo service apache2 restart`

## Install PhpMyAdmin
`sudo apt-get install phpmyadmin -y`

## Setup MariaDB

`sudo mysql -u root`<br>

`[MariaDB] use mysql;`<br>
`[MariaDB] update user set plugin='' where User='root';`<br>
`[MariaDB] flush privileges;`<br>
`[MariaDB] \q`<br>

`mysql_secure_installation`

Phpmyadmin won't allow access with an empty password by default.
To allow passwordless access, uncomment the lines in /etc/phpmyadmin/config.inc.php where 'AllowNoPassword' is mentioned, but recommended to setup password.

## Creating Symlinks

`cd /etc/apache2/conf-available`<br>
`sudo ln -s ../../phpmyadmin/apache.conf phpmyadmin.conf`<br>
`cd /etc/apache2/conf-enabled`<br>
`sudo ln -s ../conf-available/phpmyadmin.conf phpmyadmin.conf`<br>
`sudo service apache2 restart`<br>

Pointing your browser at http://127.0.0.1/phpmyadmin should then give access to the phpmyadmin tool

## Public Webpage
Place index.php and website files in:<br>
`/var/www/html`