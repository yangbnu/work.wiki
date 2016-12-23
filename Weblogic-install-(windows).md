
* Unzip the downloaded file wls1213_dev_update2.zip into the wls directory folder

D:\work\weblogic\wls12130

* set up the environment variables

JAVA_HOME, MW_HOME 

set MW_HOME=D:\work\weblogic\wls12130 
(Note: this directory should contains configure.cmd)

set JAVA_HOME=C:\java

check:
echo %JAVA_HOME%

(Note: The JAVA_HOME value cannot contain any spaces, and that is why PROGRA~1 is used as the PROGRAM FILES directory short name.)

* execute configure.cmd in dir D:\work\weblogic\wls12130 

D:\work\weblogic\wls12130 >configure.cmd


* create datasource

(Note: should installed python)

(Note: start weblogic server)


set ACS_DOMAIN_PORT=7001

set MW_HOME=D:\work\weblogic\wls12130

set JAVA_HOME=C:\java

D:\work\weblogic\wls12130\wlserver\server\bin\setWLSEnv.cmd

java weblogic.WLST -i  D:\src\portal-workspace\unix\dev\config_jdbc_QA2.py

(Note: should update the config_jdbc_QA2.py)

* update config_jdbc_QA2.py

Line 68 set('Targets',jarray.array([ObjectName('com.bea:Name=myserver,Type=Server')], ObjectName))

**com.bea:Name** is domain target

Line 89 cd('/JTA/mydomain')  

**/JTA/mydomain** is domain name








ref

http://www.oracle.com/webfolder/technetwork/tutorials/obe/java/wls_12c_netbeans_install/wls_12c_netbeans_install.html
