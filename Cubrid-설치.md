# Cubrid 11.0.8 rpm 설치 on CentOS 7

참조: https://www.cubrid.org/manual/ko/11.0/install_upgrade.html

RPM 파일: https://ftp.cubrid.org/CUBRID_Engine/11.0.8/CUBRID-11.0.8.0319-9bf7636-Linux.x86_64.rpm

설치경로: /opt/cubrid

설치 전 확인 사항

    $ rpm -qa | grep glibc
    $ rpm -qa | grep curses
    $ rpm -qa | grep gcrypt
    $ rpm -qa | grep stdc++

방화벽 port 열기

    $ sudo firewall-cmd --permanent --zone=public --add-port=8001/tcp --> Cubrid Manager 용
    $ sudo firewall-cmd --permanent --zone=public --add-port=8002/tcp --> Cubrid Manager 용
    $ sudo firewall-cmd --permanent --zone=public --add-port=30000/tcp --> Cubrid Brocker 용
    $ sudo firewall-cmd --permanent --zone=public --add-port=33000/tcp --> Cubrid Brocker 용
    $ sudo firewall-cmd --reload
    $ sudo firewall-cmd --list-all

RPM 다운로드 및 설치 -> Cubrid 11.0.8(64bit)   

    $ mkdir ~/Downloads
    $ cd ~/Downloads
    $ sudo yum install wget -y
    $ wget --no-check-certificate https://ftp.cubrid.org/CUBRID_Engine/11.0.8/CUBRID-11.0.8.0319-9bf7636-Linux.x86_64.rpm
    $ sudo yum localinstall -y CUBRID-11.0.8.0319-9bf7636-Linux.x86_64.rpm

cubrid 계정 비번 변경

    $ sudo passwd cubrid

demodb 생성 --> **logout 후 cubrid 계정으로 login 필수**

    $ sh /opt/cubrid/demo/make_cubrid_demo.sh

Cubrid 시작/정지 --> **logout 후 cubrid 계정으로 login 필수**

    $ cubrid service start     --> 시작
    $ cubrid service stop      --> 정지
    $ cubrid service restart   --> 재시작
    $ cubrid service status    --> 상태


***

# Cubrid 10.2.8 rpm 설치 on CentOS 7

참조: https://www.cubrid.org/manual/ko/10.2/install_upgrade.html  

RPM 파일: https://ftp.cubrid.org/CUBRID_Engine/10.2.8/CUBRID-10.2.8.8904-7c40d08-Linux.x86_64.rpm  

설치경로: /opt/cubrid  

설치 전 확인 사항

    $ rpm -qa | grep glibc
    $ rpm -qa | grep curses
    $ rpm -qa | grep gcrypt
    $ rpm -qa | grep stdc++

방화벽 port 열기

    $ sudo firewall-cmd --permanent --zone=public --add-port=8001/tcp --> Cubrid Manager 용
    $ sudo firewall-cmd --permanent --zone=public --add-port=8002/tcp --> Cubrid Manager 용
    $ sudo firewall-cmd --permanent --zone=public --add-port=30000/tcp --> Cubrid Brocker 용
    $ sudo firewall-cmd --permanent --zone=public --add-port=33000/tcp --> Cubrid Brocker 용
    $ sudo firewall-cmd --reload
    $ sudo firewall-cmd --list-all

RPM 다운로드 및 설치 -> Cubrid 10.2.8(64bit)   

    $ mkdir ~/Downloads
    $ cd ~/Downloads
    $ sudo yum install wget -y
    $ wget --no-check-certificate https://ftp.cubrid.org/CUBRID_Engine/10.2.8/CUBRID-10.2.8.8904-7c40d08-Linux.x86_64.rpm
    $ sudo yum localinstall -y CUBRID-10.2.8.8904-7c40d08-Linux.x86_64.rpm

cubrid 계정 비번 변경

    $ sudo passwd cubrid

demodb 생성 --> **logout 후 cubrid 계정으로 login 필수**

    $ sh /opt/cubrid/demo/make_cubrid_demo.sh

Cubrid 시작/정지 --> **logout 후 cubrid 계정으로 login 필수**

    $ cubrid service start     --> 시작
    $ cubrid service stop      --> 정지
    $ cubrid service restart   --> 재시작
    $ cubrid service status    --> 상태

***

# Cubrid 9.2.29 rpm 설치 on CentOS 7

참조: https://www.cubrid.org/manual/ko/9.2.0/install.html  

RPM 파일: https://ftp.cubrid.org/CUBRID_Engine/9.2.29/cubrid-9.2.29.0001-el5.x86_64.rpm  

설치경로: /opt/cubrid  

설치 전 확인 사항

    Curses Library (rpm -q ncurses)
    gcrypt Library (rpm -q libgcrypt)
    stdc++ Library (rpm -q libstdc++)

방화벽 port 열기

    $ sudo firewall-cmd --permanent --zone=public --add-port=8001/tcp --> Cubrid Manager 용
    $ sudo firewall-cmd --permanent --zone=public --add-port=8002/tcp --> Cubrid Manager 용
    $ sudo firewall-cmd --permanent --zone=public --add-port=30000/tcp --> Cubrid Brocker 용
    $ sudo firewall-cmd --permanent --zone=public --add-port=33000/tcp --> Cubrid Brocker 용
    $ sudo firewall-cmd --reload
    $ sudo firewall-cmd --list-all

RPM 다운로드 및 설치 -> Cubrid 9.2.29(64bit)   

    $ sudo yum install wget -y
    $ mkdir ~/Downloads
    $ cd ~/Downloads
    $ wget --no-check-certificate https://ftp.cubrid.org/CUBRID_Engine/9.2.29/cubrid-9.2.29.0001-el5.x86_64.rpm
    $ sudo yum localinstall -y cubrid-9.2.29.0001-el5.x86_64.rpm

cubrid 계정 비번 변경

    $ sudo passwd cubrid

demodb 생성 --> **logout 후 cubrid 계정으로 login 필수**

    $ sh /opt/cubrid/demo/make_cubrid_demo.sh

Cubrid 시작/정지 --> **logout 후 cubrid 계정으로 login 필수**

    $ cubrid service start     --> 시작
    $ cubrid service stop      --> 정지
    $ cubrid service restart   --> 재시작
    $ cubrid service status    --> 상태

