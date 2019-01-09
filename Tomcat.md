**Packages**
```
doas pkg install -y tomcat9 
```

**rc.conf**
```
tomcat9_enable="YES"
tomcat9_java_opts="-server -Djava.security.properties=/etc/java.security  -Dfile.encoding=ISO-8859-1 -Djava.net.preferIPv4Stack=true -Xms256m -Xmx1024m"
tomcat9_env="CATALINA_HOME=/usr/local/apache-tomcat-9.0"
```

**bouncycastle library**
```
wget https://www.bouncycastle.org/download/bcprov-jdk15on-154.jar /usr/local/openjdk8/jre/lib/ext/
```







