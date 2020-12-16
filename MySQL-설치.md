# MySQL 8.0 설치 on CentOS 8 (RPM 설치)(내부망 설치)
참조: https://itgameworld.tistory.com/50  
다운로드: https://dev.mysql.com/downloads/mysql/  
다운로드 파일: https://cdn.mysql.com//Downloads/MySQL-8.0/mysql-8.0.22-1.el8.x86_64.rpm-bundle.tar  
다운로드 받은 파일을 FTP 전송 -> 경로: ~/Downloads/
.  
RPM 설치(설치 순서 중요)
~~~
$ cd ~/Downloads/
$ tar xvf mysql-8.0.22-1.el8.x86_64.rpm-bundle.tar
$ sudo rpm -ivh mysql-community-client-plugins-8.0.22-1.el8.x86_64.rpm
$ sudo rpm -ivh mysql-community-common-8.0.22-1.el8.x86_64.rpm
$ sudo rpm -ivh mysql-community-libs-8.0.22-1.el8.x86_64.rpm
$ sudo rpm -ivh mysql-community-client-8.0.22-1.el8.x86_64.rpm
~~~
***
# MySQL 5.6 설치 on CentOS 7 (RPM 설치)
참조: https://sparkdia.tistory.com/11  
다운로드: https://dev.mysql.com/downloads/mysql/  
.  
RPM 다운로드 및 설치
~~~
$ sudo yum install -y wget
$ wget https://dev.mysql.com/get/Downloads/MySQL-5.6/MySQL-5.6.49-1.el7.x86_64.rpm-bundle.tar
$ tar xvf MySQL-5.6.49-1.el7.x86_64.rpm-bundle.tar
$ sudo yum -y localinstall mysql-community-*
~~~
***
# MySQL 5.7 설치 on CentOS 7 (RPM 설치)
참조: https://sparkdia.tistory.com/11  
다운로드: https://dev.mysql.com/downloads/mysql/  
.  
RPM 다운로드 및 설치
~~~
$ sudo yum install -y wget
$ wget https://dev.mysql.com/get/Downloads/MySQL-5.7/mysql-5.7.31-1.el7.x86_64.rpm-bundle.tar
$ tar xvf mysql-5.7.31-1.el7.x86_64.rpm-bundle.tar
$ sudo yum -y localinstall mysql-community-*
~~~
***
# MySQL 5.6/5.7 설치 on CentOS 7 (Yum Repository 방식)
CentOS 7에 MySQL 5.6 설치(CentOS7부터 MariaDB가 MySQL을 대체)  
https://dev.mysql.com/doc/refman/5.6/en/linux-installation-yum-repo.html  
.  
MySQL Yum Repository 추가
~~~
$ sudo yum install -y wget
$ sudo yum install -y yum-utils
$ wget https://dev.mysql.com/get/mysql80-community-release-el7-3.noarch.rpm
$ sudo yum localinstall -y mysql80-community-release-el7-3.noarch.rpm
~~~
Release Series 선택 -> MySQL 5.6/5.7 경우
~~~
$ sudo yum repolist all | grep mysql
$ sudo yum-config-manager --disable mysql80-community -> 8.0 선택 해제
$ sudo yum-config-manager --enable mysql56-community -> 5.6 선택
$ sudo yum-config-manager --enable mysql57-community -> 5.7 선택
~~~
MySQL 설치
~~~
$ sudo yum install -y mysql-community-server
~~~
***
# MySQL 설치 후 설정
서비스 시작/정지/재시작/상태/자동시작등록  
https://shas15.github.io/install-centos-mysql/  
~~~
$ sudo systemctl start mysqld
$ sudo systemctl stop mysqld
$ sudo systemctl restart mysqld
$ sudo systemctl status mysqld
$ sudo systemctl enable mysqld
~~~
root 임시 패스워드 찾기
~~~
$ sudo grep 'temporary password' /var/log/mysqld.log
~~~
로컬 접속
~~~
$ mysql -uroot -p
mysql> show databases;
~~~
패스워드 변경
~~~
mysql> ALTER USER 'root'@'localhost' IDENTIFIED BY '패스워드'; -> 패스워드 변경
mysql> SHOW VARIABLES LIKE 'validate_password%'; -> 패스워드 정책 확인
mysql> SET GLOBAL validate_password_policy=LOW; -> 패스워드 정책 변경
~~~
부팅 시 자동시작 설정
~~~
$ sudo systemctl enable mysqld.service
$ systemctl is-enabled mysqld.service
~~~
.  
***
# MySQL 5.1 설치 on CentOS 6
CentOS 6.9에 yum 명령으로 MySQL 5.1 설치  
https://zetawiki.com/wiki/CentOS_MySQL_%EC%84%A4%EC%B9%98
~~~
$ sudo yum install mysql-server
~~~
서비스 시작
~~~
$ sudo service mysqld start
~~~
root 패스워드 설정
~~~
$ mysql_secure_installation
~~~
로컬 접속
~~~
$ mysql -uroot -p
mysql> show databases;
~~~
부팅 시 자동시작 설정
~~~
$ sudo chkconfig mysqld on
$ chkconfig --list mysqld
~~~
.  
.  
# MySQL 관련 팁
MySQL 전체 백업
~~~
$ cd ~
$ sudo docker exec docker_db_1 sh -c 'exec mysqldump --all-databases -uroot -p"$MYSQL_ROOT_PASSWORD"' > ./all-databases.sql
~~~
MySQL 전체 복구
~~~
$ sudo docker cp ./all-databases.sql docker_db_1:/
$ sudo docker exec -it docker_db_1 bash
# mysql -uroot -p < all-databases.sql
~~~
