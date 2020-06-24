# Cubrid 10.2.1 on CentOS 7
참조  
https://www.cubrid.com/index.php?mid=tutorial&category=3793477&document_srl=3794148  
https://www.slideshare.net/ssuserc227d5/20150714-50489386  
.  
방화벽 port 열기
~~~
# firewall-cmd --permanent --zone=public --add-port=8001/tcp --> Cubrid Manager 용
# firewall-cmd --permanent --zone=public --add-port=8002/tcp --> Cubrid Manager 용
# firewall-cmd --permanent --zone=public --add-port=30000/tcp --> Cubrid Brocker 용
# firewall-cmd --permanent --zone=public --add-port=33000/tcp --> Cubrid Brocker 용
# firewall-cmd --reload
# firewall-cmd --list-all
~~~
wget 설치하기
~~~
# yum install wget -y
~~~
hosts 파일 설정하기
~~~
# /etc/hosts
~~~
--> hosts 파일에 추가할 내용
~~~
127.0.0.1   localhost localhost.localdomain localhost4 localhost4.localdomain4 **Cubrid01**
~~~
cubrid 계정 만들기 및 라이브러리 설치 확인
~~~
# useradd cubrid
# passwd cubrid
# su - cubrid
$ rpm -qa | grep glibc
$ rpm -qa | grep curses
$ rpm -qa | grep gcrypt
$ rpm -qa | grep stdc++
~~~
Cubrid 엔진 다운로드 및 설치 -> Cubrid 10.2.1  
파일: http://ftp.cubrid.org/CUBRID_Engine/10.2/CUBRID-10.2.1.8849-de852d6-Linux.x86_64.sh  
~~~
$ mkdir cubrid
$ cd cubrid
$ wget http://ftp.cubrid.org/CUBRID_Engine/10.2/CUBRID-10.2.1.8849-de852d6-Linux.x86_64.sh
$ sh ./CUBRID-10.2.1.8849-de852d6-Linux.x86_64.sh
~~~
