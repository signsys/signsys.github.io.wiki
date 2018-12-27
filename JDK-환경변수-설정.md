$JAVA_HOME 설정
```
$ sudo vi /etc/profile
```
내용추가
```
export JAVA_HOME=$(readlink -f /usr/bin/javac | sed "s:bin/javac::")
```
환경변수 적용
```
$ . /etc/profile
```