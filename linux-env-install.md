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

1.
wget https://download.sublimetext.com/sublime_text_3_build_3176_x64.tar.bz2

2.
tar vxjf sublime_text_3_build_3176_x64.tar.bz2
  
3.
sudo ln -s /<INSTALL_DIR>/sublime_text_3/sublime_text /usr/bin/sublime3

4.
Add Sublime Text 3 to launcher. Edit /usr/share/applications/sublime3.desktop.

## 5. INSTALL JAVA

* Download the latest JAVA 8 SE development kit from here: 
https://www.oracle.com/technetwork/java/javase/downloads/java-archive-javase8-2177648.html

* Open your terminal.

 $sudo mkdir /opt/jdk

* Untar Java in your new folder 

$sudo tar -zxf  ./jdk-8u202-linux-x64.tar.gz    -C /opt/jdk

* Set oracle JDK as the default JVM by running those two instructions (or something around that depending on your configuration):

$sudo update-alternatives --install /usr/bin/java java /opt/jdk/jdk1.8.0_202/bin/java 100

$sudo update-alternatives --install /usr/bin/javac javac /opt/jdk/jdk1.8.0_202/bin/javac 100

* check   

$java -version 







