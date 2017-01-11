* place

workspace/portal_env/dev/run/wls/wls12130/user_projects/domains/newcms_domain

* weblogic arg

export WLS_OPTS="-Duser.timezone=UTC -Duser.language=en -Xmx1536m -XX:MaxPermSize=512m -XX:+HeapDumpOnOutOfMemoryError -XX:NewRatio=2 -Djxl.nogc=true -XX:+UseStringCache -XX:+OptimizeStringConcat"
 

* Set following java option with in startup script in setDomainEnv.sh file.

JAVA_OPTIONS="${JAVA_OPTIONS} -Djava.security.egd=file:///dev/urandom"

 
* ref

http://www.oracle.com/webfolder/technetwork/tutorials/obe/fmw/wls/12c/01-01-004-ZipDistributionandCodeExample/zip_distribution_code_examples.html#section3

http://www.oracle.com/webfolder/technetwork/tutorials/obe/java/wls_12c_netbeans_install/wls_12c_netbeans_install.html

