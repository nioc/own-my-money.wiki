There a three installation methods :
* from [automatic installer](#installation-from-automatic-installer-recommended) (stablest and easiest, **strongly recommended**)
* from [release archive](#installation-from-release-archive) (stablest and easier)
* from [source code](#installation-from-source-code) (latest)


### Installation from automatic installer (recommended)
* Install [[system prerequisites|system-prerequisites]]
* Open a shell and launch the following command (download and execute installer) as root:
    ````
    wget https://raw.githubusercontent.com/nioc/own-my-money/master/installer.php && su www-data -s /bin/sh -c "php installer.php"
    ````

* Restart Apache:
    ````
    service apache2 restart
    ````

* Complete the setup form in your browser `https://money.yourdomain.ltd/#/setup`


### Installation from release archive
* Install [[system prerequisites|system-prerequisites]]
* Get the latest archive from https://github.com/nioc/own-my-money/releases/latest and download the build archive, for example with a 1.0.0 file:
    ````
    wget https://github.com/nioc/own-my-money/releases/download/1.0.0/own-my-money-1.0.0.tar.gz -O /var/tmp/own-my-money.tar.gz
    ````

* Go into your web folder and unarchive it:
    ````
    cd /var/www &&
    tar -xvzf /var/tmp/own-my-money.tar.gz
    ````

* Change the back-end host (for example replace `http://localhost` by `https://money.yourdomain.ltd`):
    ````
    cd /var/www/own-my-money/money-front-vue/dist/static/js/ &&
    find . -name "*" -type f -exec sed -i "s/http:\/\/localhost/https:\/\/money.yourdomain.ltd/g" {} \;
    ````

* Create the public folder:
    ````
    mkdir /var/www/own-my-money/dist
    ````

* Create a symoblic link to the back-end folder:
    ````
    ln -s /var/www/own-my-money/server /var/www/own-my-money/dist/server
    ````

* Set the correct permissions for your HTTP user (www-data, apache, ...):
    ````
    chown www-data /var/www/own-my-money/dist/ -RL
    ````

* Restart Apache:
    ````
    service apache2 restart
    ````

* Complete the setup form in your browser `https://money.yourdomain.ltd/#/setup`


### Installation from source code
* Install [[system prerequisites|system-prerequisites]]
* Install build prerequisites :
    * Git and curl
    ````
    apt-get install git curl
    ````

    * [Node.js](https://nodejs.org/) :
        ````
        curl -sL https://deb.nodesource.com/setup_10.x | bash -
        apt-get install -y nodejs
        ````

    * npm
    ````
    npm install npm@latest -g
    ````

    * Vue.js
    ````
    npm install -g vue
    ````

    * Vue-cli
    ````
    npm install -g vue-cli
    ````

* Clone git repo:
    ````
    git clone https://github.com/nioc/own-my-money.git /var/www/own-my-money
    ````

* Go to the front-end folder:
    ````
    cd /var/www/own-my-money/money-front-vue
    ````

* Edit the back-end endpoint (API_URL):
    ````
    nano /var/www/own-my-money/money-front-vue/src/services/Config.js
    ````

* Install dependencies
    ````
    npm install
    ````

* Build the front-end
    ````
    npm run build
    ````

* Create the public folder
    ````
    mkdir /var/www/own-my-money/dist
    ````

* Create a symoblic link to the back-end folder:
    ````
    ln -s /var/www/own-my-money/server /var/www/own-my-money/dist/server
    ````

* Set the correct permissions for your HTTP user (www-data, apache, ...):
    ````
    chown www-data /var/www/own-my-money/dist/ -RL
    ````

* Restart Apache:
    ````
    service apache2 restart
    ````

* Complete the setup form in your browser `https://money.yourdomain.ltd/#/setup`
