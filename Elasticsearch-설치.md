# Elasticsearch 7.6.2 archive 설치 on CentOS 7 (홈디렉토리)
user "sigmoid" 추가
~~~
$ sudo adduser sigmoid
$ sudo passwd sigmoid
$ sudo usermod -aG wheel sigmoid -> sudo group에 추가
~~~
방화벽 port 열기
~~~
$ sudo firewall-cmd --permanent --zone=public --add-port=9200/tcp
$ sudo firewall-cmd --reload
~~~
max file descriptors 변경
~~~
$ sudo vi /etc/security/limits.conf
~~~
--> 맨 아래 내용추가
~~~
* hard nofile 70000
* soft nofile 70000
root hard nofile 70000
root soft nofile 70000
~~~
vc.max_map_count 설정 변경
~~~
$ sudo vi /etc/sysctl.conf
~~~
--> 맨 아래 내용추가
~~~
vm.max_map_count=262144
~~~
설정 확인 및 재부팅
~~~
$ sudo sysctl -p
$ sudo shutdown -r now
~~~
.tar.gz archive 파일 전송
~~~
--> 아래 두 파일을 홈디렉토리에 FTP 전송
elasticsearch-7.6.2-linux-x86_64.tar.gz
elasticsearch-7.6.2-linux-x86_64.tar.gz.sha512
~~~
압축해제
~~~
$ sha512sum -c elasticsearch-7.6.2-linux-x86_64.tar.gz.sha512
$ tar zxvf elasticsearch-7.6.2-linux-x86_64.tar.gz
~~~
JAVA PATH 추가 및 JAVA_HOME 설정
~~~
$ vi ~/.bash_profile
~~~
--> 내용추가
~~~
PATH=$PATH:$HOME/elasticsearch-7.6.2/jdk/bin
export PATH
export JAVA_HOME=$HOME/elasticsearch-7.6.2/jdk
~~~
JAVA 환경변수 적용
~~~
$ source ~/.bash_profile
$ java -version
$ echo $JAVA_HOME
~~~
API 외부접속 설정 -> elasticsearch.yml 내용변경
~~~
$ cd elasticsearch-7.6.2
$ vi ./config/elasticsearch.yml
~~~
--> elasticsearch.yml 변경 내용
~~~
network.host: 0.0.0.0                       --> 내부+외부 접속
cluster.initial_master_nodes: [172.16.7.23] --> 오류 방지
~~~

Xms/Xmx 변경

    $ cd ~/elasticsearch-7.6.2/
    $ vi ./config/jvm.options

--> 내용 변경

    -Xms1g --> -Xms4g
    -Xmx1g --> -Xmx4g

데몬으로 실행
~~~
$ cd ~/elasticsearch-7.6.2/ 
$ ./bin/elasticsearch -d -p pid  --> 데몬으로 실행
$ curl -XGET 'localhost:9200'
$ pkill -F pid  --> 프로세스 종료
~~~
설치확인
~~~
$ curl -XGET 'localhost:9200'
~~~


***

# Elasticsearch 7.6.2 rpm 설치 on CentOS 7
참조  
https://www.elastic.co/guide/en/elasticsearch/reference/7.6/rpm.html#rpm-running-systemd  
Java 8 설치  
https://github.com/signsys/signsys.github.io/wiki/JDK-%EC%84%A4%EC%B9%98-on-CentOS-7  
지원되는 Java 버전 정보  
https://www.elastic.co/kr/support/matrix?fbclid=IwAR1JSdHwFECsICWLkM_6nmKf9LJVyCAKta1DjnADp0imX7faO9VWuFsR7D8#matrix_jvm  
.  
user "sigadmin" 추가
~~~
$ sudo adduser sigadmin
$ sudo passwd sigadmin
$ sudo usermod -aG wheel sigadmin -> sudo group에 추가
~~~
방화벽 port 열기
~~~
$ sudo firewall-cmd --permanent --zone=public --add-port=9200/tcp
$ sudo firewall-cmd --reload
$ sudo firewall-cmd --list-all
~~~
RPM 다운로드 및 설치 -> Elasticsearch 7.6.2   
RPM 파일 위치: https://www.elastic.co/kr/downloads/past-releases/elasticsearch-7-6-2  
설치경로: /usr/share/elasticsearch  
~~~
$ sudo yum install -y wget
$ cd ~
$ mkdir Downloads
$ cd Downloads
$ wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-7.6.2-x86_64.rpm
$ wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-7.6.2-x86_64.rpm.sha512
$ sha512sum -c elasticsearch-7.6.2-x86_64.rpm.sha512 
$ sudo rpm --install elasticsearch-7.6.2-x86_64.rpm
$ sudo find / -type f -name elasticsearch
~~~
systemd 자동실행 등록
~~~
$ sudo systemctl daemon-reload
$ sudo systemctl enable elasticsearch.service
$ sudo systemctl status elasticsearch.service
~~~
Elasticsearch API 외부접속 설정
~~~
$ sudo vi /etc/elasticsearch/elasticsearch.yml
~~~
--> elasticsearch.yml 변경 내용
~~~
network.host: 0.0.0.0                       --> 내부+외부 접속
cluster.initial_master_nodes: [172.16.7.23] --> 오류 방지
~~~
서비스 시작/정지/재시작/상태
~~~
$ sudo systemctl start elasticsearch.service
$ sudo systemctl stop elasticsearch.service
$ sudo systemctl restart elasticsearch.service
$ sudo systemctl status elasticsearch.service
~~~
설치확인
~~~
$ curl -XGET 'localhost:9200'
~~~

jvm.options 수정

참고: https://www.elastic.co/guide/en/elasticsearch/reference/current/heap-size.html

    $ sudo vi /etc/elasticsearch/jvm.options


# Elasticsearch 5.6 rpm 설치 on CentOS 7
Java 8 설치  
https://github.com/signsys/signsys.github.io/wiki/JDK-%EC%84%A4%EC%B9%98-on-CentOS-7  
.  
user "sigmoid" 추가
~~~
$ sudo adduser sigmoid
$ sudo passwd sigmoid
$ sudo usermod -aG wheel sigmoid -> sudo group에 추가
~~~
방화벽 port 열기
~~~
$ sudo firewall-cmd --permanent --zone=public --add-port=9200/tcp
$ sudo firewall-cmd --reload
~~~
RPM 다운로드 및 설치 -> Elasticsearch 5.6.16   
RPM 파일: https://www.elastic.co/kr/downloads/past-releases/elasticsearch-5-6-16  
설치경로: /usr/share/elasticsearch  
~~~
$ sudo yum install wget -y
$ wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-5.6.16.rpm
$ sudo rpm --install elasticsearch-5.6.16.rpm
~~~
Elasticsearch API 외부접속 설정
~~~
$ sudo vi /etc/elasticsearch/elasticsearch.yml
~~~
elasticsearch.yml 내용변경
~~~
network.host: 0.0.0.0         # 내부+외부 접속
network.host: 172.16.6.6      # 서버의 IP에 외부에서만 접속
~~~
서비스 시작/정지/재시작/상태/자동시작등록
~~~
$ sudo systemctl start elasticsearch.service
$ sudo systemctl stop elasticsearch.service
$ sudo systemctl restart elasticsearch.service
$ sudo systemctl status elasticsearch.service
$ sudo systemctl enable elasticsearch.service
~~~

jvm.options 수정

참고: https://www.elastic.co/guide/en/elasticsearch/reference/current/heap-size.html

    $ sudo vi /etc/elasticsearch/jvm.options


***

# Elasticsearch 7.6.2 deb 설치 on Ubuntu 14.04
참조 https://www.elastic.co/guide/en/elasticsearch/reference/7.6/deb.html#install-deb  
.  
방화벽 port 열기
~~~
$ sudo firewall-cmd --permanent --zone=public --add-port=9200/tcp
$ sudo firewall-cmd --reload
$ sudo firewall-cmd --list-all
~~~
DEB 다운로드 및 설치 -> Elasticsearch 7.6.2
DEB 파일 위치: https://www.elastic.co/kr/downloads/past-releases/elasticsearch-7-6-2
설치경로: /usr/share/elasticsearch  
~~~
$ wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-7.6.2-amd64.deb
$ wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-7.6.2-amd64.deb.sha512
$ shasum -a 512 -c elasticsearch-7.6.2-amd64.deb.sha512 
$ sudo dpkg -i elasticsearch-7.6.2-amd64.deb
~~~
Elasticsearch API 외부접속 설정
~~~
$ sudo vi /etc/elasticsearch/elasticsearch.yml
~~~
--> elasticsearch.yml 변경 내용
~~~
network.host: 0.0.0.0                       --> 내부+외부 접속
cluster.initial_master_nodes: [172.16.7.23] --> 오류 방지
~~~
sysV 자동실행 등록 / 시작 / 중지
~~~
$ sudo update-rc.d elasticsearch defaults 95 10
$ sudo -i service elasticsearch start
$ sudo -i service elasticsearch stop
~~~
설치확인
~~~
$ curl -XGET 'localhost:9200'
~~~

# Elasticsearch 5.4 설치 on Ubuntu 16
Java 8 설치  
https://zetawiki.com/wiki/%EC%9A%B0%EB%B6%84%ED%88%AC_Java_8_%EC%84%A4%EC%B9%98  
~~~
$ sudo apt-get install software-properties-common
$ sudo add-apt-repository ppa:webupd8team/java
$ sudo apt-get update
$ sudo apt-get install oracle-java8-installer
~~~

Elasticsearch 5.4 설치  
https://www.elastic.co/guide/kr/elasticsearch/reference/current/gs-installation.html
~~~
$ curl -L -O https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-5.4.3.tar.gz
$ tar -xvf elasticsearch-5.4.3.tar.gz
$ cd elasticsearch-5.4.3/bin
$ ./elasticsearch -d
~~~
Elasticsearch API를 외부접속
~~~
$ cd elasticsearch-2.4.4/config
$ vi elasticsearch.yml
~~~
elasticsearch.yml 내용변경
~~~
network.host: 172.16.1.10     # 서버의 IP에 외부에서만 접속
network.host: 0.0.0.0         # 내부+외부 접속
~~~
  
***

# Elasticsearch 2.4 설치  
Elasticsearch 2.4.4 다운로드  
~~~
$ curl -L -O https://download.elastic.co/elasticsearch/release/org/elasticsearch/distribution/tar/elasticsearch/2.4.4/elasticsearch-2.4.4.tar.gz
~~~
설치 설명서 https://www.elastic.co/guide/kr/elasticsearch/reference/current/gs-installation.html  
다운로드 https://www.elastic.co/downloads/past-releases/elasticsearch-2-4-4  

압축해제
~~~
$ tar -xvf elasticsearch-2.4.4.tar.gz
~~~
실행
~~~
$ cd elasticsearch-2.4.4/bin
$ ./elasticsearch -d
~~~
포트확인
~~~
$ netstat -tnlp
~~~
Elasticsearch API를 외부접속
~~~
$ cd elasticsearch-2.4.4/config
$ vi elasticsearch.yml
~~~
elasticsearch.yml 내용변경
~~~
network.host: 111.222.333.444 # 외부만 접속
network.host: 0.0.0.0         # 내부+외부 접속
~~~  
  
***

# ElasticSearch 예제
~~~
http://localhost:9200/gware_bbs/_search?q=subject:서울시&pretty&from=0&size=4&sort=num:desc
~~~

# Python 라이브러리 설치
~~~
$ pip insatll elasticsearch==5.5.3
~~~

# JDK가 32bit인 경우, 엘라스틱서치 자바 힙메모리 설정
~~~
> elasticsearch-service.bat manager -> JAVA 탭의 Initail memory poot/Maximum memory pool -> 1024
~~~
