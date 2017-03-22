 

 sudo apt install npm  

 npm config set proxy [...:80]

 npm config set https-proxy [...:80]

 sudo npm install gulp -g


main.js

`//if not logged in`
`function() {`
`window.location.href = "login.html?r=" + encodeURIComponent(window.location);`
`});`