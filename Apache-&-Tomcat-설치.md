# Tomcat 9 설치 on CentOS 7
참고: https://linuxize.com/post/how-to-install-tomcat-9-on-centos-7/  
.  



***
.  

***
.  
***
.  
***

# mod_jk 설정
CentOS7 에서 Yum 으로 설치한 Apache 의 경우에는 설정하는데 카테고리별로 디렉토리를 분리를 해놨다.

* 모듈 로딩 설정 디렉토리: /etc/httpd/conf.modules.d
* 모듈별 설정 디렉토리:  /etc/httpd/conf.d

mod_jk 로딩
~~~
# vi /etc/httpd/conf.modules.d/00-jk.conf -> 아래 줄 추가
~~~
~~~
LoadModule jk_module modules/mod_jk.so
~~~