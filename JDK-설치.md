# OpenJDK 17 설치

## Ubuntu 24.04

OpenJDK 17 설치

    $ sudo apt update
    $ sudo apt install openjdk-17-jdk
    $ sudo update-alternatives --config java
    $ java -version

환경변수 JAVA_HOME 설정

    $ sudo vi /etc/environment

--> 내용 추가

    JAVA_HOME="/usr/lib/jvm/java-17-openjdk-amd64"

환경변수 적용

    $ source /etc/environment
    $ echo $JAVA_HOME

# OpenJDK 설치 on CentOS 7 (오프라인, 홈디렉토리)

참조: https://dev-box.tistory.com/64

--> amazon-corretto-8.312.07.1-linux-x64.tar 파일을 홈디렉토리에 FTP 전송

압축해제

    $ tar zxvf amazon-corretto-8.312.07.1-linux-x64.tar

PATH 추가 및 JAVA_HOME 설정

    $ vi ~/.bash_profile

--> 내용추가

    PATH=$PATH:$HOME/amazon-corretto-8.312.07.1-linux-x64/bin
    export PATH
    export JAVA_HOME=$HOME/amazon-corretto-8.312.07.1-linux-x64

환경변수 적용

    $ source ~/.bash_profile
    $ java -version
    $ echo $JAVA_HOME

# OpenJDK 설치 on CentOS 7

참조: https://blog.hanumoka.net/2018/04/30/centOs-20180430-centos-install-jdk/

    $ sudo yum list java*jdk-devel
    $ sudo yum install -y java-1.8.0-openjdk-devel.x86_64   --> OpenJDK 1.8 설치
    $ sudo javac -version -> 설치확인
    $ sudo rpm -qa java*jdk-devel -> 설치확인

JAVA_HOME 설정

    $ sudo vi /etc/profile

--> 내용추가

    export JAVA_HOME=$(readlink -f /usr/bin/javac | sed "s:/bin/javac::")

환경변수 적용

    $ source /etc/profile
    $ echo $JAVA_HOME
    $ $JAVA_HOME/bin/javac -version

JAVA 설치 경로 확인

    $ which javac
    $ readlink -f /bin/javac -> javac의 실제 경로 확인

# OpenJDK 설치 on Ubuntu 16

OpenJDK 8

    $ sudo apt-get install openjdk-8-jdk

javac 위치 확인

    $ which javac
    $ readlink -f /bin/javac -> javac의 실제 경로 확인

JAVA_HOME 설정

    $ sudo vi /etc/profile

--> 내용 추가

    export JAVA_HOME=$(readlink -f /usr/bin/javac | sed "s:/bin/javac::")

환경변수 적용

    $ source /etc/profile
    $ echo $JAVA_HOME
    $ $JAVA_HOME/bin/javac -version

# OpenJDK 설치 on Ubuntu 14.04

**_Ubuntu 14 Repository에 OpenJDK 1.8이 없음_** 

    $ sudo add-apt-repository ppa:openjdk-r/ppa  --> add repository
    $ sudo apt-get update  --> update cache

openjdk-8-jdk 설치

    $ sudo apt-get install openjdk-8-jdk
    $ java -version
    $ javac -version

JAVA_HOME 설정

    $ sudo vi /etc/profile

파일 하단에 아래 내용 추가

    export JAVA_HOME=$(readlink -f /usr/bin/javac | sed "s:/bin/javac::")

환경변수 적용

    $ source /etc/profile
    $ echo $JAVA_HOME
    $ $JAVA_HOME/bin/javac -version

    # At this time, if you check the version of java/javac,
    # you will see the version of JAVA 7
    # You need to update alternatives for java and javac
     
    # You can find the new one for the java-8-openjdk-amd64
    sudo update-alternatives --display javac
     
    # Configure(select) the version of java & javac you want to use by interactive mode
    sudo update-alternatives --config java
    sudo update-alternatives --config javac

# Oracle JDK 설치 on CentOS 7

참조: https://blog.seotory.com/post/2016/08/java-setting-at-centos  

오라클 JDK 다운로드: http://www.oracle.com/technetwork/java/javase/downloads/index.html  

오라클 JDK 7 다운로드: http://www.oracle.com/technetwork/java/javase/downloads/java-archive-downloads-javase7-521261.html  

오라클 JDK 6 설치: https://sangchul.kr/271  

모든 사용자를 위한 java를 설치할 예정이니, root 계정으로 로그인한다.

    # yum list installed wget
    # yum install -y wget
    
    # getconf LONG_BIT
    # wget --no-check-certificate --header "Cookie: oraclelicense=accept-securebackup-cookie" "https://download.oracle.com/otn-pub/java/jdk/8u192-b12/750e1c8617c5452694857ad95c3ee230/jdk-8u192-linux-x64.rpm"
    
    # yum localinstall jdk-8u192-linux-x64.rpm
    # which java
    # cd /usr/bin/
    # ls -al | grep java

JAVA_HOME 설정

    # vi /etc/profile

내용추가

    export JAVA_HOME=$(readlink -f /usr/bin/javac | sed "s:/bin/javac::")

환경변수 적용

    # source /etc/profile
    # echo $JAVA_HOME
    # $JAVA_HOME/bin/javac -version
