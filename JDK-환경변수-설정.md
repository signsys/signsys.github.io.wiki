JAVA 경로확인
```
$ which javac
$ readlink -f /usr/bin/javac
```

$JAVA_HOME 설정
```
$ sudo vi /etc/profile
```
내용추가
```
export JAVA_HOME=/usr/java/jdk1.7.0_80
export PATH=$PATH:/usr/java/jdk1.7.0_80/bin
```
환경변수 적용
```
$ . /etc/profile
```