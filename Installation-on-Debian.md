# VuFind® Installation on Debian

These instructions were tested on Debian trixie (the current stable release) in a Podman container.

## Podman container setup

## Installation

```
apt-get upgdate -y
apt-get upgrade -y

apt-get install -y sudo vim-tiny

sudo apt-get -y install apache2
sudo a2enmod rewrite

sudo apt-get -y install mariadb-server

sudo apt-get -y install php-fpm php-mbstring php-pear php php-dev php-gd php-intl php-json php-ldap php-mysql php-xml php-soap php-curl
a2enmod proxy_fcgi setenvif
a2enconf php8.4-fpm

sudo apt-get -y install default-jdk

git clone https://github.com/UB-Mannheim/vufind.git /usr/local/vufind

sudo apt-get -y composer
cd /usr/local/vufind
composer install

sudo apt-get -y npm
npm install
npm run build

touch /var/log/vufind.log
chown www-data: /var/log/vufind.log

sudo chown -R www-data: /usr/local/vufind/local/

ln -s /usr/local/vufind/local/httpd-vufind.conf /etc/apache2/conf-available
a2enconf httpd-vufind

service apache2 restart
service mariadb restart
service php8.4-fpm restart

/solr.sh start
```