
### apache

1. apache  配置文件

/etc/apache2/sites-available/default

ref:
http://wiki.ubuntu.org.cn/Apache%E9%85%8D%E7%BD%AE%E6%96%87%E4%BB%B6httpd.conf%E5%86%85%E5%AE%B9%E7%BF%BB%E8%AF%91

2. apache  命令

启动apache

sudo /etc/init.d/apache2 start

重启apache

sudo /etc/init.d/apache2 restart

停止apache

sudo /etc/init.d/apache2 stop


### new portal config

1. npm config set proxy http://cn-proxy.jp.oracle.com:80 
2. npm config set https-proxy http://cn-proxy.jp.oracle.com:80 




3. add to not login 

``//if not logged in``
``function() { ``
``/*do nothing*/``
``window.location.href = "login.html?r=" + encodeURIComponent(window.location);``

``});``


4.  the update for no login
``\modules\base\js\user-validation.js``
``//failedCallBack();``
``successCallback(data.privileges ? data.privileges: data.roles);``


### weblogic

1. http://localhost:8001/console/login/LoginForm.jsp


### 测试环境

1.
http://mcsp-int-2.in.oracle.com/www2/




### useful    link

1. https://versionone.us.oracle.com/VersionOne/Default.aspx?menu=PrimaryBacklogPage&feat-nav=m0
