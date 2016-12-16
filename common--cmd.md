## mvn

* mvn clean install -Dmaven.test.skip=true

## git

merge

* > git checkout master 
* > git pull --ff-only
* > git checkout yourBranchName
* > git merge --no-ff master 

Update

* > git clone https://sth.git
* > git checkout master
* > git pull --ff-only 

Create

* > git checkout -b yourBranchName
* > git push--set-upstream origin yourBranchName

del

* > git branch -d yourBranchName
* > git push origin –delete yourBranchName


## linux

* find string in files
grep -rinR 'ProxyPass'  *

