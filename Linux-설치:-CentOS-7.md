# CentOS 7 설치  
설치 중 화면이 안나오고 검은 화면만 보이는 경우  
~~~
-> choose troubleshooting 선택  
-> Install CentOS 7 in basic graphics mode 선택  
~~~
sudo PATH 추가(/etc/visudoers 편집)  
수정: Defaults    secure_path = /sbin:/bin:/usr/sbin:/usr/bin**:/usr/local/sbin:/usr/local/bin**
~~~
$ sudo visudo
~~~
IP변경
~~~
$ sudo vi /etc/sysconfig/network-scripts/ifcfg-ens33
$ sudo systemctl restart network
~~~
방화벽 port 열기
~~~
$ sudo firewall-cmd --permanent --zone=public --add-port=3000/tcp
$ sudo firewall-cmd --reload
~~~
방화벽 port 열기(http, https, mysql)
~~~
$ sudo firewall-cmd --permanent --add-service=http
$ sudo firewall-cmd --permanent --add-service=https
$ sudo firewall-cmd --permanent --add-service=mysql
$ sudo firewall-cmd --reload
$ sudo firewall-cmd --list-all
~~~

user 추가
```
$ sudo adduser sigadmin
$ sudo passwd sigadmin
```

sudo group에 추가
```
$ sudo usermod -aG wheel sigadmin
```
하드디스크 추가  
http://zero-gravity.tistory.com/297  
.  
.  
# CentOS 6 VMware 복제
VM을 clone 후  MAC을 확인하여 메모
~~~
# vi /etc/udev/rules.d/70-persistent-net.rules -> MAC 일치 항목 eth0로 수정(나머지 삭제)
# vi /etc/sysconfig/network-scripts/ifcfg-eth0 -> MAC을 수정하고, IP 변경
# shutdown -r now
~~~
방화벽 port 열기
~~~
# vi /etc/sysconfig/iptables
~~~
열고자 하는 포트를 아래 라인과 같이 추가. (80 & 443 포트 열기)
~~~
-A INPUT -m state --state NEW -m tcp -p tcp --dport 80 -j ACCEPT
-A INPUT -m state --state NEW -m tcp -p tcp --dport 443 -j ACCEPT
~~~
수정된 port 반영
~~~
# service iptables restart
# netstat -tulpn | grep LISTEN
~~~