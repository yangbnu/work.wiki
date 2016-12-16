## mvn

* mvn clean install -Dmaven.test.skip=true

## git

1. * merge

* > git checkout master 
* > git pull --ff-only
* > git checkout yourBranchName
* > git merge --no-ff master 

2. * Update
* > git clone https://sth.git
* > git checkout master
* > git pull --ff-only 

3. * Create
* > git checkout -b yourBranchName
* > git push--set-upstream origin yourBranchName

4. * del
* > git branch -d yourBranchName
* > git push origin –delete yourBranchName


## linux

* find string in files
grep -rinR 'ProxyPass'  *

