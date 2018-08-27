CentOS 6.9에 yum 명령으로 MySQL 5.1 설치  
https://zetawiki.com/wiki/CentOS_MySQL_%EC%84%A4%EC%B9%98
```
$ sudo yum install mysql-server
```
서비스 시작
```
$ sudo service mysqld start
```
root 패스워드 설정
```
$ mysql_secure_installation
```
로컬 접속
```
$ mysql -uroot -p
mysql> show databases;
```
부팅 시 자동시작 설정
```
$ sudo chkconfig mysqld on
$ chkconfig --list mysqld
```