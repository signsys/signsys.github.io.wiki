# JBoss EAP 7.3 설치 on CentOS 7
다운로드: https://developers.redhat.com/content-gateway/file/jboss-eap-7.3.0.zip
~~~
$ sudo yum install -y unzip
$ mkdir ~/Downloads
$ cd ~/Downloads
$ wget https://developers.redhat.com/content-gateway/file/jboss-eap-7.3.0.zip
~~~
압축해제/이동
~~~
$ unzip jboss-eap-7.3.0.zip
$ sudo mkdir /usr/local/jboss
$ sudo mv ./jboss-eap-7.3 /usr/local/jboss/
$ sudo ln -s /usr/local/jboss/jboss-eap-7.3 /usr/local/jboss/latest
~~~
standalone 복사
~~~
$ cd ~/
$ sudo cp -r /usr/local/jboss/latest/standalone ~/jboss_site_fo
$ sudo chown -R name: ~/jboss_site_fo
$ mkdir ~/jboss_site_fo/bin
~~~