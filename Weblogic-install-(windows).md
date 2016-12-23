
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


ref

http://www.oracle.com/webfolder/technetwork/tutorials/obe/java/wls_12c_netbeans_install/wls_12c_netbeans_install.html
