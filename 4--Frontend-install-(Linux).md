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