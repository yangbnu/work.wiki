## 1. edit config tools

$ sudo gedit /path/to/filename


## 2. apt-get proxy create

Creating  an Apt Proxy Conf File

Apt loads all configuration files under /etc/apt/apt.conf.d. We can create a configuration specifically for our proxy there, keeping it separate from all other configurations.

    Create a new configuration file named proxy.conf.

    sudo touch /etc/apt/apt.conf.d/proxy.conf

    Open the proxy.conf file in a text editor.

    sudo vi /etc/apt/apt.conf.d/proxy.conf

    Add the following line to set your HTTP proxy.

    Acquire::http::Proxy "http://user:password@proxy.server:port/";

    Add the following line to set your HTTPS proxy.

    Acquire::https::Proxy "http://user:password@proxy.server:port/";

    Save your changes and exit the text editor.

Your proxy settings will be applied the next time you run Apt.

## 3. install yum
sudo apt-get update
sudo apt-get install yum

## 4. install sublime-text

sudo apt-get update

sudo apt-get install sublime-text


