* [Apache 2.4 설치 on CentOS 7](https://github.com/signsys/signsys.github.io/wiki/Apache-&-Tomcat-%EC%84%A4%EC%B9%98#apache-24-%EC%84%A4%EC%B9%98-on-centos-7)
* [Tomcat 9.0 설치 on CentOS 7](https://github.com/signsys/signsys.github.io/wiki/Apache-&-Tomcat-%EC%84%A4%EC%B9%98#tomcat-90-%EC%84%A4%EC%B9%98-on-centos-7)

***

# Apache 2.4 설치 on CentOS 7
사전설치
~~~
# yum install -y wget
# yum install -y gcc gcc-c++ expat-devel openssl-devel
~~~
다운로드
~~~
# cd /usr/local/src/
# wget https://ftp.pcre.org/pub/pcre/pcre-8.44.tar.gz
# wget https://downloads.apache.org/httpd/httpd-2.4.46.tar.gz
# wget https://downloads.apache.org/apr/apr-1.7.0.tar.gz
# wget https://downloads.apache.org/apr/apr-util-1.6.1.tar.gz
~~~
pcre 설치
~~~
# cd /usr/local/src/
# tar zxvf pcre-8.44.tar.gz
# cd /usr/local/src/pcre-8.44/
# ./configure
# make
# make install
~~~
httpd 설치
~~~
# cd /usr/local/src/
# tar zxvf httpd-2.4.46.tar.gz
# tar zxvf apr-1.7.0.tar.gz
# tar zxvf apr-util-1.6.1.tar.gz
# mv apr-1.7.0 ./httpd-2.4.46/srclib/apr
# mv apr-util-1.6.1 ./httpd-2.4.46/srclib/apr-util
# cd /usr/local/src/httpd-2.4.46/
# ./configure --prefix=/usr/local/apache2 --enable-mods-shared=all --enable-so --enable-rewrite --enable-proxy --enable-proxy-ajp --enable-proxy-balaner --enable-proxy-http --enable-proxy-connect --enable-ssl --with-included-apr
# make
# make install
~~~
서비스 등록
~~~
# vi /usr/lib/systemd/system/httpd.service
~~~
--> 내용 추가
~~~
[Unit]
Description=The Apache HTTP Server

[Service]
Type=forking
PIDFile=/usr/local/apache2/logs/httpd.pid
ExecStart=/usr/local/apache2/bin/apachectl start
ExecReload=/usr/local/apache2/bin/apachectl graceful
ExecStop=/usr/local/apache2/bin/apachectl stop
KillSignal=SIGCONT
PrivateTmp=true

[Install]
WantedBy=multi-user.target
~~~
서비스 등록
~~~
$ sudo systemctl daemon-reload
$ sudo systemctl enable httpd  --> 상태
$ sudo systemctl start httpd   --> 시작
$ sudo systemctl stop httpd    --> 정지
$ sudo systemctl status httpd  --> 상태
~~~
보안설정
~~~
# cp /usr/local/apache2/conf/httpd.conf /usr/local/apache2/conf/httpd.conf.20210108
# vi /usr/local/apache2/conf/httpd.conf
~~~
--> 내용 추가
~~~
ServerTokens OS         --> HTTP 헤더에 OS, 아파치 버전 정보를 숨김
ServerSignature On      --> 404 페이지에서 OS, 아파치 버전 정보를 숨김
AddDefaultCharset UTF-8 --> Charset 설정
~~~
httpd 재기동
~~~
# systemctl restart httpd
~~~

***
# Tomcat 9.0 설치 on CentOS 7
다운로드: https://tomcat.apache.org/download-90.cgi  
선행작업: [OpenJDK 1.8 설치](https://github.com/signsys/signsys.github.io/wiki/JDK-%EC%84%A4%EC%B9%98#openjdk-%EC%84%A4%EC%B9%98-on-centos-7)  
.  
Tomcat 다운로드
~~~
$ sudo yum install -y wget
$ mkdir ~/Downloads
$ cd ~/Downloads
$ wget https://downloads.apache.org/tomcat/tomcat-9/v9.0.41/bin/apache-tomcat-9.0.41.tar.gz

~~~
Tomcat 압축해제/이동/링크
~~~
$ tar zxvf apache-tomcat-9.0.41.tar.gz
$ sudo mkdir /usr/local/tomcat
$ sudo mv ./apache-tomcat-9.0.41 /usr/local/tomcat/
$ sudo ln -s /usr/local/tomcat/apache-tomcat-9.0.41 /usr/local/tomcat/latest
~~~
systemd unit file 생성
~~~
$ sudo vi /etc/systemd/system/tomcat.service
~~~
--> 내용 추가
~~~
[Unit]
Description=Apache Tomcat 9
After=syslog.target network.target

[Service]
Type=forking

Environment="JAVA_HOME=/usr/lib/jvm/jre"
Environment="JAVA_OPTS=-Djava.security.egd=file:///dev/urandom"

Environment="CATALINA_BASE=/usr/local/tomcat/latest"

Environment="CATALINA_HOME=/usr/local/tomcat/latest"
Environment="CATALINA_PID=/usr/local/tomcat/latest/temp/tomcat.pid"
Environment="CATALINA_OPTS=-Xms512M -Xmx1024M -server -XX:+UseParallelGC"

ExecStart=/usr/local/tomcat/latest/bin/startup.sh
ExecStop=/usr/local/tomcat/latest/bin/shutdown.sh

User=root
Group=root
UMask=0007
RestartSec=10

[Install]
WantedBy=multi-user.target
~~~
Tomcat Manager 사용자 등록
~~~
$ sudo vi /usr/local/tomcat/latest/conf/tomcat-users.xml
~~~
--> 내용 수정 (username/password 수정 필수)
~~~
<tomcat-users>
<!--
    Comments
-->
  <role rolename="admin-gui"/>
  <role rolename="manager-gui"/>
  <user username="admin" password="admin_password" roles="admin-gui,manager-gui"/>
</tomcat-users>
~~~
manager 접속 IP 제한 해제
~~~
$ sudo vi /usr/local/tomcat/latest/webapps/manager/META-INF/context.xml
~~~
--> 내용 수정
~~~
<Context antiResourceLocking="false" privileged="true" >
<!--
  <Valve className="org.apache.catalina.valves.RemoteAddrValve"
         allow="127\.\d+\.\d+\.\d+|::1|0:0:0:0:0:0:0:1" />
-->
</Context>
~~~
host-manager 접속 IP 제한 해제
~~~
$ sudo vi /usr/local/tomcat/latest/webapps/host-manager/META-INF/context.xml
~~~
--> 내용 수정
~~~
<Context antiResourceLocking="false" privileged="true" >
<!--
  <Valve className="org.apache.catalina.valves.RemoteAddrValve"
         allow="127\.\d+\.\d+\.\d+|::1|0:0:0:0:0:0:0:1" />
-->
</Context>
~~~
방화벽 포트 오픈
~~~
$ sudo firewall-cmd --zone=public --permanent --add-port=8080/tcp
$ sudo firewall-cmd --reload
~~~
서비스 등록
~~~
$ sudo systemctl daemon-reload
$ sudo systemctl enable tomcat  --> 상태
$ sudo systemctl start tomcat   --> 시작
$ sudo systemctl stop tomcat    --> 정지
$ sudo systemctl status tomcat  --> 상태
~~~
CATALINA_BASE 변경
~~~
$ sudo systemctl stop tomcat
$ cd ~/
$ mkdir www
$ cd www
$ sudo cp -r /usr/local/tomcat/latest/conf ./
$ sudo cp -r /usr/local/tomcat/latest/logs ./
$ sudo cp -r /usr/local/tomcat/latest/temp ./
$ sudo cp -r /usr/local/tomcat/latest/webapps ./
$ sudo cp -r /usr/local/tomcat/latest/work ./
$ sudo vi /etc/systemd/system/tomcat.service
~~~
--> 내용변경
~~~
변경 전: Environment="CATALINA_BASE=/usr/local/tomcat/latest"
변경 후: Environment="CATALINA_BASE=/home/name/www"
~~~
tomcat 재시작
~~~
$ sudo systemctl daemon-reload
$ sudo systemctl start tomcat   --> 시작
~~~


***


# Tomcat 9.0 설치 on CentOS 7 (B)
참고: https://linuxize.com/post/how-to-install-tomcat-9-on-centos-7/  
다운로드: https://tomcat.apache.org/download-90.cgi  
선행작업: [OpenJDK 1.8 설치](https://github.com/signsys/signsys.github.io/wiki/JDK-%EC%84%A4%EC%B9%98#openjdk-%EC%84%A4%EC%B9%98-on-centos-7)  
.  
서비스 기동을 위한 시스템 유저 tomcat 생성
~~~
$ sudo useradd -m -U -d /opt/tomcat -s /bin/false tomcat
~~~
Tomcat 다운로드/압축해제
~~~
$ sudo yum install -y wget
$ mkdir ~/Downloads
$ cd ~/Downloads
$ wget https://downloads.apache.org/tomcat/tomcat-9/v9.0.41/bin/apache-tomcat-9.0.41.tar.gz
$ tar zxvf apache-tomcat-9.0.41.tar.gz
~~~
Tomcat 디렉토리 이동/링크/소유변경/실행속성
~~~
$ sudo mv ./apache-tomcat-9.0.41 /opt/tomcat/
$ sudo ln -s /opt/tomcat/apache-tomcat-9.0.41 /opt/tomcat/latest
$ sudo chown -R tomcat: /opt/tomcat
$ sudo sh -c 'chmod +x /opt/tomcat/latest/bin/*.sh'
~~~
systemd unit file 생성
~~~
$ sudo vi /etc/systemd/system/tomcat.service
~~~
--> 내용 추가
~~~
[Unit]
Description=Tomcat 9 servlet container
After=network.target

[Service]
Type=forking

User=tomcat
Group=tomcat

Environment="JAVA_HOME=/usr/lib/jvm/jre"
Environment="JAVA_OPTS=-Djava.security.egd=file:///dev/urandom"

Environment="CATALINA_BASE=/opt/tomcat/latest"
Environment="CATALINA_HOME=/opt/tomcat/latest"
Environment="CATALINA_PID=/opt/tomcat/latest/temp/tomcat.pid"
Environment="CATALINA_OPTS=-Xms512M -Xmx1024M -server -XX:+UseParallelGC"

ExecStart=/opt/tomcat/latest/bin/startup.sh
ExecStop=/opt/tomcat/latest/bin/shutdown.sh

[Install]
WantedBy=multi-user.target
~~~
Tomcat Manager 사용자 등록
~~~
$ sudo vi /opt/tomcat/latest/conf/tomcat-users.xml
~~~
--> 내용 수정
~~~
<tomcat-users>
<!--
    Comments
-->
   <role rolename="admin-gui"/>
   <role rolename="manager-gui"/>
   <user username="admin" password="admin_password" roles="admin-gui,manager-gui"/>
</tomcat-users>
~~~
manager 접속 IP 제한 해제
~~~
$ sudo vi /opt/tomcat/latest/webapps/manager/META-INF/context.xml
~~~
--> 내용 수정
~~~
<Context antiResourceLocking="false" privileged="true" >
<!--
  <Valve className="org.apache.catalina.valves.RemoteAddrValve"
         allow="127\.\d+\.\d+\.\d+|::1|0:0:0:0:0:0:0:1" />
-->
</Context>
~~~
host-manager 접속 IP 제한 해제
~~~
$ sudo vi /opt/tomcat/latest/webapps/host-manager/META-INF/context.xml
~~~
--> 내용 수정
~~~
<Context antiResourceLocking="false" privileged="true" >
<!--
  <Valve className="org.apache.catalina.valves.RemoteAddrValve"
         allow="127\.\d+\.\d+\.\d+|::1|0:0:0:0:0:0:0:1" />
-->
</Context>
~~~
방화벽 포트 오픈
~~~
$ sudo firewall-cmd --zone=public --permanent --add-port=8080/tcp
$ sudo firewall-cmd --reload
~~~
서비스 등록
~~~
$ sudo systemctl daemon-reload
$ sudo systemctl enable tomcat  --> 상태
$ sudo systemctl start tomcat   --> 시작
$ sudo systemctl stop tomcat    --> 정지
$ sudo systemctl status tomcat  --> 상태
~~~
Manager에 등록할 어플리케이션 생성
~~~
$ mkdir -p ~/www/WEB-INF
$ cat > index.jsp
tomcat test
^C
$ cd WEB-INF/
$ cat > web.xml
<web-app/>
^C
~~~

***
.  

***
.  
***
.  
***

# mod_jk 설정
CentOS7 에서 Yum 으로 설치한 Apache 의 경우에는 설정하는데 카테고리별로 디렉토리를 분리를 해놨다.

* 모듈 로딩 설정 디렉토리: /etc/httpd/conf.modules.d
* 모듈별 설정 디렉토리:  /etc/httpd/conf.d

mod_jk 로딩
~~~
# vi /etc/httpd/conf.modules.d/00-jk.conf -> 아래 줄 추가
~~~
~~~
LoadModule jk_module modules/mod_jk.so
~~~