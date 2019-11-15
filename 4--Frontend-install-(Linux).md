
## apache install

* sudo apt update

* sudo gedit /etc/apt/sources.list 

--change cn to jp


* sudo apt install apache2

## apache config

* cd /etc/apache2

* sudo cp /etc/apache2/sites-available/000-default.conf /etc/apache2/sites-available/000-default.conf.bak

* gksu gedit /etc/apache2/sites-available/000-default.conf

* sudo a2enmod proxy

* sudo /etc/init.d/apache2 restart

* sudo a2enmod proxy
* sudo a2enmod proxy_http
* sudo a2enmod proxy_balancer
* sudo a2enmod lbmethod_byrequests
* sudo systemctl restart apache2


***



* npm install -g gulp

* sudo chown -R 1000:1000 "/home/yz/.npm"

* nvm install 10.15.3

* nvm use 10.15.3

* nvm alias default 10.15.3

* gulp all

* ln -s {source-filename} {symbolic-filename}

* sudo npm cache clean -f 



***

------------------------------------

* install npm

> $  sudo apt-get autoclean

> $  sudo apt-get update 

> $  sudo apt-get install npm

> $  npm -v

* install node (need set curl proxy)

Perhaps the easiest way to get curl to use a proxy is to add the details into ~/.curlrc file. The syntax is as follows:

> $  gedit ~/.curlrc 

the syntax is:

proxy = http://username:password@proxy-host:port

 
> $  curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.35.1/install.sh | bash

> $  nvm install v12.13.0

* remove proxy

> $ npm config rm proxy

> $ npm config rm https-proxy

* add set  registry

> $ npm config set registry https://seng-virtual-npm.dockerhub-den.oraclecorp.com/api/npm/seng-virtual-npm/ 

> $ npm config set registry https://registry.npmjs.com/

* run script

> $ sudo ./setup_workspace.sh 

 

##  others : useful command

> $  npm config set registry https://registry.npmjs.org/

> $  npm install -g gulp

> $  npm config list

> $  npm config rm proxy

> $  npm config rm https-proxy

> $  npm config set strict-ssl false










***



# fix issue

* Couldn't find preset "env" relative to directory

npm i babel-core -D

 
 
***



# Install

*  Edit gulpfile.js

/portal/gulpfile.js

repository: "file:///home/matrix/workspace/src/[ProjectName]/.git"

* install node.js

 sudo apt install npm  

 npm config set proxy [...:80]

 npm config set https-proxy [...:80]

 sudo npm install gulp -g
 
 

*  remove npm proxy

npm config rm proxy

npm config rm https-proxy


* run script

sudo ./setup_workspace.sh

***

main.js

`//if not logged in`

`function() {`
`window.location.href = "login.html?r=" + encodeURIComponent(window.location);`
`});`