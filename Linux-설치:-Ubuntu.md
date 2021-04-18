# Linux 설치: Ubuntu 20.04
Ubuntu Server 설치 참고  
https://vincetory.com/46  

IP 변경 (18.04, 20.04)
참고: https://www.manualfactory.net/13079
~~~
$ cd /etc/netplan
$ ls -alh                            --> yaml 파일 찾기
$ sudo vi 00-installer-config.yaml   --> IP 설정
$ sudo netplan apply
~~~
hostname 설정
~~~
$ sudo hostname
$ sudo hostnamectl set-hostname abc
~~~

***

# Linux 설치: Ubuntu 16.04
설치 참고  
http://itstudyblog.tistory.com/387  

Ubuntu 고정IP 설정
```
$ sudo vi /etc/network/interfaces
```
수정사항
```
auto eth0
iface eth0 inet static
address 172.16.0.50
netmask 255.255.0.0
gateway 172.16.0.1
dns-nameservers 8.8.8.8
```
네트워크 재시작
```
$ sudo systemctl restart networking.service
```

Ubuntu 저장소(repository) 변경하기

```
$ cd /etc/apt
$ sudo cp sources.list sources.list.bak
$ sudo vi sources.list
```

vi 바꾸기 명령어 사용하여 sources.list 파일의 repository 변경

```
:%s/kr.archive.ubuntu.com/mirror.kakao.com/g
:%s/security.ubuntu.com/mirror.kakao.com/g
:wq
```
또는
```
:%s/us.archive.ubuntu.com/mirror.kakao.com/g
:%s/security.ubuntu.com/mirror.kakao.com/g
:wq
```

ssh 설치

~~~
$ sudo apt-get update
$ sudo apt-get upgrade
$ sudo apt-get install ssh (server와 client 동시 설치)
~~~

user 추가
~~~
$ sudo adduser --ingroup sudo sigadmin
~~~
