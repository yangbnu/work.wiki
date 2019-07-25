1.

all_proxy=http://cn-proxy.jp.[XXX].com:80 brew install maven

2.

which mvn

3. config path (check vsersion use mvn -v)

/usr/local/Cellar/maven/3.6.1/libexec/conf/

4. backup config

cd /usr/local/Cellar/maven/3.6.1/libexec/conf/

sudo cp settings.xml   settings.xml.bak

5. edit config

open -a TextEdit /usr/local/Cellar/maven/3.6.1/libexec/conf/settings.xml






