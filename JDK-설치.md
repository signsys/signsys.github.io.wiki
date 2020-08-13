# Oracle JDK 설치 on CentOS 7
참조한 글  
https://blog.seotory.com/post/2016/08/java-setting-at-centos  
오라클 JDK 다운로드 페이지  
http://www.oracle.com/technetwork/java/javase/downloads/index.html  
오라클 JDK 7 다운로드 페이지  
http://www.oracle.com/technetwork/java/javase/downloads/java-archive-downloads-javase7-521261.html  
오라클 JDK 6 설치  
https://sangchul.kr/271  
  
  
모든 사용자를 위한 java를 설치할 예정이니, root 계정으로 로그인한다.
~~~
# yum list installed wget
# yum install -y wget
~~~
~~~
# getconf LONG_BIT
# wget --no-check-certificate --header "Cookie: oraclelicense=accept-securebackup-cookie" "https://download.oracle.com/otn-pub/java/jdk/8u192-b12/750e1c8617c5452694857ad95c3ee230/jdk-8u192-linux-x64.rpm"
~~~
~~~
# yum localinstall jdk-8u192-linux-x64.rpm
# which java
# cd /usr/bin/
# ls -al | grep java
~~~
JAVA_HOME 설정
~~~
# vi /etc/profile
~~~
내용추가
~~~
export JAVA_HOME=$(readlink -f /usr/bin/javac | sed "s:/bin/javac::")
~~~
환경변수 적용
~~~
# source /etc/profile
# echo $JAVA_HOME
# $JAVA_HOME/bin/javac -version
~~~

***

# OpenJDK 설치 on CentOS 7
참조한 글  
https://blog.hanumoka.net/2018/04/30/centOs-20180430-centos-install-jdk/
~~~
# yum list java*jdk-devel
# yum install java-1.8.0-openjdk-devel.x86_64 -> OpenJDK 1.8 설치
# javac -version -> 설치확인
# rpm -qa java*jdk-devel -> 설치확인
~~~
JAVA 설치 경로 확인
~~~
# which javac
# readlink -f /bin/javac -> javac의 실제 경로 확인
~~~
JAVA_HOME 설정
~~~
# vi /etc/profile
~~~
내용추가
~~~
export JAVA_HOME=$(readlink -f /usr/bin/javac | sed "s:/bin/javac::")
~~~
환경변수 적용
~~~
# source /etc/profile
# echo $JAVA_HOME
# $JAVA_HOME/bin/javac -version
~~~

***

# OpenJDK 설치 on Ubuntu 16
OpenJDK 8
~~~
$ sudo apt-get install openjdk-8-jdk
~~~
javac 위치 확인
~~~
$ which javac
$ readlink -f /bin/javac -> javac의 실제 경로 확인
~~~
JAVA_HOME 설정
~~~
$ sudo vi /etc/profile
~~~
파일 하단에 아래 내용 추가
~~~
export JAVA_HOME=$(readlink -f /usr/bin/javac | sed "s:/bin/javac::")
# export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64
~~~
환경변수 적용
~~~
$ source /etc/profile
$ echo $JAVA_HOME
$ $JAVA_HOME/bin/javac -version
~~~

***

# OpenJDK 설치 on Ubuntu 14.04
**_Ubuntu 14 Repository에 OpenJDK 1.8이 없음_** 
~~~
$ sudo add-apt-repository ppa:openjdk-r/ppa  --> add repository
$ sudo apt-get update  --> update cache
~~~
openjdk-8-jdk 설치
~~~
$ sudo apt-get install openjdk-8-jdk
$ java -version
$ javac -version
~~~
JAVA_HOME 설정
~~~
$ sudo vi /etc/profile
~~~
파일 하단에 아래 내용 추가
~~~
export JAVA_HOME=$(readlink -f /usr/bin/javac | sed "s:/bin/javac::")
# export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64
~~~
환경변수 적용
~~~
$ source /etc/profile
$ echo $JAVA_HOME
$ $JAVA_HOME/bin/javac -version
~~~

~~~
# At this time, if you check the version of java/javac,
# you will see the version of JAVA 7
# You need to update alternatives for java and javac
 
# You can find the new one for the java-8-openjdk-amd64
sudo update-alternatives --display javac
 
# Configure(select) the version of java & javac you want to use by interactive mode
sudo update-alternatives --config java
sudo update-alternatives --config javac
~~~ 

