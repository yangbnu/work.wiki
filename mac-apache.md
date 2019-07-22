1. change the dir：

**cd /etc/apache2**

2. backup:

**sudo cp httpd.conf httpd.conf.bak**

3. repair:

**sudo cp httpd.conf.bak httpd.conf**

4. edit:

**sudo vim httpd.conf**

5. change to : 

Include /private/etc/apache2/extra/httpd-userdir.conf

**LoadModule userdir_module libexec/apache2/mod_userdir.so**

**LoadModule proxy_module modules/mod_proxy.so**

**LoadModule proxy_balancer_module modules/mod_proxy_balancer.so**

**LoadModule proxy_connect_module modules/mod_proxy_connect.so**

**LoadModule proxy_http_module modules/mod_proxy_http.so**

**LoadModule lbmethod_byrequests_module modules/mod_lbmethod_byrequests.so**

6. restart apache

**sudo apachectl restart**



 







