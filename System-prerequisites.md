#### Packages installation

Own-my-money needs some core components to works:
* a web server (Apache in the following, but you can use nginx too) for serving files
* PHP for the back-end side
* a database (MariaDB in the following, but you can use MySQL too) for persisting data
* Curl for downloading application updates

````
apt-get install apache2 php curl mariadb-server php-mysql php-xml php-curl php-intl
````


#### Web server configuration (Apache)

* Add the required Apache modules: `a2enmod ssl headers rewrite`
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

            <Directory /var/www/own-my-money/server/>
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
* Do **not** restart your apache now, the root folder does not exist yet (created during application installation)


#### Database configuration (MariaDB)

* Configure MariaDB: `mysql_secure_installation` (if you already have a working database, skip this)
* Modifiy the DB root user (or create a database super user): `mysql -u root` and type the following commands:

    ````
    use mysql;
    update user set plugin='' where User='root';
    flush privileges;
    \q
    ````
