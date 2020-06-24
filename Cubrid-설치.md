# Cubrid 10.2 on CentOS 7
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
