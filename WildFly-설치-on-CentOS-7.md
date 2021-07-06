# WildFly 설치 on CentOS 7
선행작업: [OpenJDK 1.8 설치](https://github.com/signsys/signsys.github.io/wiki/JDK-%EC%84%A4%EC%B9%98#openjdk-%EC%84%A4%EC%B9%98-on-centos-7)  
.
유저 생성
~~~
$ sudo groupadd -r wildfly
$ sudo useradd -r -g wildfly -d /opt/wildfly -s /sbin/nologin wildfly
~~~
다운로드
~~~
$ mkdir ~/Downloads
$ cd ~/Downloads
$ WILDFLY_VERSION=16.0.0.Final
$ wget https://download.jboss.org/wildfly/$WILDFLY_VERSION/wildfly-$WILDFLY_VERSION.tar.gz
$ sudo tar zxvf wildfly-$WILDFLY_VERSION.tar.gz -C /opt/
$ sudo ln -s /opt/wildfly-$WILDFLY_VERSION /opt/wildfly
$ sudo chown -RH wildfly: /opt/wildfly
~~~