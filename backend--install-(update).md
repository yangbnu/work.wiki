## prepare

* install jdk

sudo apt-get install oracle-java7-installer

sudo apt-get install oracle-java8-installer

## install

* git clone [env project]

* edit src/[env project]/unix/setWS.sh

( write ACCOUNT=... )

* download

put files to  src/[env project]/files/download

* run setWS.sh

wait (long time) until print sys info

* start weblogic

/src/dev/startWebLogic.sh

test : 
http://127.0.0.1:8001/console/login/LoginForm.jsp

* create DB connect

create db config file (*.py) and move the file(*.py) to src/dev

edit the file src/dev/config_jdbc.sh and set the config file(*.py) name


## ref

*  WLS

http://127.0.0.1:8001/console/login/LoginForm.jsp


* start or stop weblogic

/src/dev/startWebLogic.sh

/src/dev/stopWebLogic.sh



