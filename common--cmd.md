
start redis

* redis-server

## mvn

* mvn clean install -Dmaven.test.skip=true

*  mvn clean install -Dmaven.test.skip=true  -f pom_all.xml

*  check dependency 

mvn dependency:tree | grep jpa


## run
---------------------------------------
1. /d/src/back/v16Pro/portalservices/user_mgmt_rest_services/usermgmt_spring-boot/target
2. $ java -jar usermgmt_spring-boot-1.0-SNAPSHOT.jar  --spring.config.location=application.properties

or 
> 1.mvn spring-boot:run


restart linux:
> sudo reboot

--------------------------------------------

## sqldeveloper

* sudo alien sqldeveloper-19.2.1.247.2212.noarch.rpm

* sudo /opt/sqldeveloper/sqldeveloper.sh

## test tool
chrome-extension://ehafadccdcdedbhcbddihehiodgcddpl/index.html

## git

check out other branch file

* > git checkout master -- myplugin.js

merge

* > git checkout master 
* > git pull --ff-only
* > git checkout yourBranchName
* > git merge --no-ff master 
* > git push

* > give up merge: 
`git merge --abort`


Update

* > git clone https://sth.git
* > git checkout master
* > git pull --ff-only 

Create

* > git checkout -b yourBranchName
* > git push  --set-upstream origin yourBranchName

del

* > git branch -D yourBranchName
* > git push origin --delete yourBranchName

del files before commit
* > git rm --cached <added_file_to_undo>

reset

* > git reset HEAD .


Delete Files

$ git rm filename

$ git commit -m "Deleted the file from the git repository"

$ git push


## linux

find file
* find /  -name "abc.java"


find string in files
* grep -rinR 'ProxyPass'  *

rename dir
* mv /home/user/oldname /home/user/newname

copy dir
* cp -R source destination/

del dir
* rm -rf mydir

del file
* rm /path/to/fileName

change permission
* sudo chmod +x  filename

create link 
* mac:
ln -s /path/to/original /path/to/link


To copy a directory from a local to remote system, use the -r option:
* scp -r /local/directory remote_username@10.10.0.2:/remote/directory


To copy a directory from a remote system to local, use the -r option:
* scp -r user@ssh.example.com:/path/to/remote/source /path/to/local/destination



To copy a file from a local to a remote system run the following command:
* scp file.txt remote_username@10.10.0.2:/remote/directory

## chmod 777 to a folder

* chmod -R 777 ./

## apache
* sudo service apache2 restart
* sudo service apache2 stop
* sudo service apache2 start

