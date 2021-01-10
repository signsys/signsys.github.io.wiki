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