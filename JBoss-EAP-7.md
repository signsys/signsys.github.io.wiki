# JBoss EAP 7.3 설치 on CentOS 7

참고: https://chanchan-father.tistory.com/258

다운로드: https://developers.redhat.com/content-gateway/file/jboss-eap-7.3.0.zip

유저 jboss 추가 / sudo group에 추가

    $ su -
    # grep /bin/bash /etc/passwd | cut -f1 -d:
    # adduser jboss
    # passwd jboss
    # usermod -aG wheel jboss
    # exit

jboss로 로그인

    $ su - jboss
    $ cd ~

다운로드

    $ sudo yum install -y wget
    $ wget https://developers.redhat.com/content-gateway/file/jboss-eap-7.3.0.zip

압축해제

    $ sudo yum install -y unzip
    $ unzip jboss-eap-7.3.0.zip

standalone 복사

    $ mkdir domains
    $ cp -r ~/jboss-eap-7.3/standalone ~/domains/www
    $ chown -R jboss: ~/domains/www   --> 필요한가?
    $ mkdir ~/domains/www/bin
