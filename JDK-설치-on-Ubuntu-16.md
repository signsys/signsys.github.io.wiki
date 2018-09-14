## OpenJDK 설치
OpenJDK 8
```
$ sudo apt-get install openjdk-8-jdk
```
javac 위치 확인
```
$ which javac
$ readlink -f /usr/bin/javac
```
$JAVA_HOME 설정
```
$ sudo vi /etc/profile
```
파일 하단에 아래 내용 추가
```
export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64
```
환경변수 적용
```
$ source /etc/profile
```