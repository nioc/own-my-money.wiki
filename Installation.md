There a two installation methods :
* from the release archive (stablest and easiest, **strongly recommended**)
* from the source code (latest)


### Installation from release archive
* Get the latest archive from https://github.com/nioc/own-my-money/releases/latest and download the build archive, for example with a 1.0.0 file: `wget https://github.com/nioc/own-my-money/releases/download/1.0.0/own-my-money-1.0.0.tar.gz -O /var/tmp/own-my-money.tar.gz`
* `cd /var/www`
* Unarchive it `tar -xvzf /var/tmp/own-my-money.tar.gz`
* Change the back-end host (for example replace http://localhost by https://money.yourdomain.ltd):
`cd /var/www/own-my-money/money-front-vue/dist/static/js/ && find . -name "*" -type f -exec sed -i "s/http:\/\/localhost/https:\/\/money.yourdomain.ltd/g" {} \;`
* Follow the [Common setup section](#common-setup-for-both-installation-methods-web-server-and-database) in this page


### Installation from source code
* Install prerequisites :
    * Git and curl `apt-get install git curl`
    * [Node.js](https://nodejs.org/) :
        * `curl -sL https://deb.nodesource.com/setup_10.x | bash -`
        * `apt-get install -y nodejs`
    * npm `npm install npm@latest -g`
    * Vue.js `npm install -g vue`
    * Vue-cli `npm install -g vue-cli`
* Create source folder : `mkdir /var/www/own-my-money`
* Clone git repo : `git clone https://github.com/nioc/own-my-money.git /var/www/own-my-money`
* Go to the front-end folder `cd /var/www/own-my-money/money-front-vue`
* Edit the back-end endpoint (API_URL): `nano /var/www/own-my-money/money-front-vue/src/services/Config.js`
* Install dependencies `npm install`
* Build the front-end `npm run build`
* Follow the [Common setup section](#common-setup-for-both-installation-methods-web-server-and-database) in this page


### Common setup for both installation methods (web server and database)
* Install a web server (Apache in the following, but you can use nginx too), PHP, Git and a database (MariaDB, but also MySQL): `apt-get install apache2 php git curl mariadb-server php-mysql php-xml`
* Add the required Apache modules: `a2enmod ssl headers rewrite`
* Create the public folder `mkdir /var/www/own-my-money/dist`
* Create a symoblic link to the back-end folder: `ln -s /var/www/own-my-money/server /var/www/own-my-money/dist/server`
* Set the correct permissions for your HTTP user (www-data, apache, ...): `chown www-data /var/www/own-my-money/dist/ -RL`
* Configure two apache virtual hosts:
    * one for the http port (80): `nano /etc/apache2/sites-available/001-money.conf`

        ````
        <VirtualHost *:80>
            ServerAdmin  webmaster@yourdomain.ltd
            ServerName   money.yourdomain.ltd
            ServerAlias  money.yourdomain.ltd
            Redirect     permanent / https://money.yourdomain.ltd
            LogLevel     warn
            ErrorLog     ${APACHE_LOG_DIR}/money_error.log
            CustomLog    ${APACHE_LOG_DIR}/money_access.log vhost_combined
        </VirtualHost>
        ````
    * another for the https port (443): `nano /etc/apache2/sites-available/001-money-ssl.conf`
        ````
        <VirtualHost *:443>
            ServerAdmin      webmaster@yourdomain.ltd
            ServerName       money.yourdomain.ltd
            ServerAlias      money.yourdomain.ltd

            Protocols        h2 http/1.1
            DocumentRoot     /var/www/own-my-money/dist
            alias  /server/  /var/www/own-my-money/server/
            alias  /         /var/www/own-my-money/money-front-vue/dist/

            SSLEngine	           on
            SSLCertificateFile     /etc/ssl/certs/ssl-cert-snakeoil.pem
            SSLCertificateKeyFile  /etc/ssl/private/ssl-cert-snakeoil.key
            Header always set Strict-Transport-Security "max-age=15768000"

            <Directory /var/www/own-my-money/web>
                Options -Indexes +FollowSymLinks -MultiViews -ExecCGI
                AllowOverride All
                Require all granted
            </Directory>
            <Directory /var/www/own-my-money/server/>
                Options -Indexes +FollowSymLinks -MultiViews -ExecCGI
                AllowOverride All
                Order allow,deny
                allow from all
            </Directory>
            <Directory /var/www/own-my-money/money-front-vue/dist>
                Options -Indexes +FollowSymLinks -MultiViews -ExecCGI
                AllowOverride All
                Order allow,deny
                allow from all
            </Directory>

            LogLevel     warn
            ErrorLog     ${APACHE_LOG_DIR}/money_error.log
            CustomLog    ${APACHE_LOG_DIR}/money_access.log vhost_combined
        </VirtualHost>
        ````
* Enable theses two vhosts: `a2ensite 001-money 001-money-ssl`
* Configure MariaDB: `mysql_secure_installation` (if you already have a working database, skip this)
* Modifiy the DB root user (or create a database super user): `mysql -u root` and type the following commands:
    ````
    use mysql;
    update user set plugin='' where User='root';
    flush privileges;
    \q
    ````
* Go to setup page in your browser `money.yourdomain.ltd/#/setup`

