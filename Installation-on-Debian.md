# VuFind® Installation on Debian

These instructions were tested on Debian trixie (the current stable release) in a Podman container.

## Podman container setup

## Installation

```
# Update Debian packages.
apt-get update
apt-get upgrade -y

# Install Git and editor.
apt-get install -y git vim-tiny

# Install Apache web server.
apt-get -y install apache2
a2enmod rewrite

# Install MariaDB database server.
apt-get -y install mariadb-server

# Install required PHP modules.
apt-get -y install php-fpm php-mbstring php-pear php php-dev php-gd php-intl php-json php-ldap php-mysql php-xml php-soap php-curl
a2enmod proxy_fcgi setenvif
a2enconf php8.4-fpm

# Install OpenJDK (Java).
apt-get -y install default-jdk

# Get latest VuFind code.
git clone https://github.com/UB-Mannheim/vufind.git /usr/local/vufind

# Install composer and npm.
apt-get install -y composer npm

# Install PHP packages and Solr.
cd /usr/local/vufind
composer install

# The two next steps are optional.
npm install
npm run build

# Create log file.
touch /var/log/vufind.log
chown www-data: /var/log/vufind.log
chown -R www-data: /usr/local/vufind/local/

php public/index.php install/install --non-interactive --module-name=ubma

service mariadb restart
php public/index.php install/database vufind vufind vufind

# Add and enable Apache configuration.
ln -s /usr/local/vufind/local/httpd-vufind.conf /etc/apache2/conf-available
a2enconf httpd-vufind

# (Re)start required services.
service apache2 restart
service php8.4-fpm restart

# Start Solr.
SOLR_ADDITIONAL_START_OPTIONS="--force --user-managed" SOLR_ULIMIT_CHECKS=false ./solr.sh start
```

Now load http://localhost:8000/vufind/Install/ in your web browser.

Add default password for root in MariaDB:
```
mariadb --execute="SET PASSWORD FOR 'root'@'localhost' = PASSWORD('password');"
```

```
# Create admin user for MariaDB.
mariadb --execute="CREATE USER admin@localhost IDENTIFIED BY 'vufind';"
mariadb --execute="GRANT ALL ON *.* TO admin@localhost WITH GRANT OPTION;"
mariadb --execute="GRANT ALL PRIVILEGES ON *.* TO 'admin'@'localhost' WITH GRANT OPTION;"
```

Install demo:
```
vendor/bin/phing shutdown
COMPOSER_ALLOW_SUPERUSER=1 SOLR_ADDITIONAL_START_OPTIONS="--force --user-managed" vendor/bin/phing startup
```

### PHP-FPM

Create a local configuration file, for example /etc/php/8.4/mods-available/ubma.ini (Debian stable, UB Mannheim):
```
[Session]
; Enable garbage collection with 1 h timeout for /tmp/vufind_sessions.
session.use_strict_mode = 1
session.gc_probability = 1
session.gc_divisor = 10
session.gc_maxlifetime = 3600
```

Activate this configuration, for the example with `phpenmod ubma`. Then reload or restart PHP-FPM.

## Running tests
```
apt-get update
apt-get upgrade -y
apt-get install -y git vim-tiny
apt-get -y install apache2
a2enmod rewrite
apt-get -y install mariadb-server
apt-get -y install php-mbstring php-pear php php-dev php-gd php-intl php-json php-ldap php-mysql php-xml php-soap php-curl
a2enmod proxy_fcgi setenvif
apt-get -y install default-jdk
git clone https://github.com/UB-Mannheim/vufind.git /usr/local/vufind
apt-get install -y composer npm
apt-get install -y chromium
cd /usr/local/vufind
composer install
```

```
#!/usr/bin/env bash

# chromium --disable-gpu --remote-debugging-address=0.0.0.0 --remote-debugging-port=9222 --window-size="1366,768" --disable-extensions --user-data-dir=~/chromium-test-user-dir &

export LANG=C.UTF-8

export VUFIND_HOME=/usr/local/vufind
export VUFIND_LOCAL_DIR="/$VUFIND_HOME/local"
export SOLR_PORT=8983

cd $VUFIND_HOME

exec $VUFIND_HOME/vendor/bin/phing -Dmysqlrootuser=admin -Dmysqlrootpass=vufind -Dmink_driver="chrome" -Dextra_shutdown_cleanup="sudo chown -R $USER: $VUFIND_LOCAL_DIR/cache" -Dapacheconfdir="/etc/apache2/conf-enabled" -Dapachectl="sudo /etc/init.d/apache2" -Dvufindurl=http://localhost/vufind_test $*
exec $VUFIND_HOME/vendor/bin/phing -Dmysqlrootuser=admin -Dmysqlrootpass=vufind -Dmink_driver="chrome" $*
```
