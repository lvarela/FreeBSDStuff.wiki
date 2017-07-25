
**Packages**
```
sudo pkg install -y tomcat85 wget mc iftop ncdu

```

**Enviroment**
```
vim /usr/local/apache-tomcat-8.5/bin/setenv.sh
```
Copy/Paste
```
CATALINA_HOME=/usr/local/apache-tomcat-8.5
export CATALINA_HOME
JAVA_VERSION="1.8+"
export JAVA_VERSION
```
```
wget https://www.bouncycastle.org/download/bcprov-jdk15on-154.jar /usr/local/openjdk8/jre/lib/ext/
```







