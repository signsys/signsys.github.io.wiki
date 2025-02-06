# Redmine 설치

## Redmine 설치 on Docker

https://hub.docker.com/_/redmine  
Docker 이미지(Redmine, MariaDB) 다운로드

    $ docker pull redmine:6.0
    $ docker pull mariadb:11.4

Docker 및 Redmine 디렉토리 생성

    $ sudo mkdir -p /srv/docker/redmine
    $ sudo chmod -R 757 /srv/docker

docker-compose.yml 작성

    $ cd /srv/docker
    $ sudo vi docker-compose.yml

-> 내용

    services:

         redmine:
              container_name: redmine
              image: redmine:6.0
              restart: always
              volumes:
                   - ./redmine/files:/usr/src/redmine/files
                   - ./redmine/plugins:/usr/src/redmine/plugins
                   - ./redmine/themes:/usr/src/redmine/public/themes
              ports:
                   - 3000:3000
              environment:
                   REDMINE_DB_MYSQL: db
                   REDMINE_DB_PASSWORD: redmine
                   REDMINE_DB_DATABASE: redmine
                   REDMINE_DB_ENCODING: utf8
                   SECRET_KEY_BASE: supersecretkey  --> IP 마다 정해진 코드 사용

         db:
              container_name: db
              image: mariadb:11.4
              restart: always
              ports:
                   - 3306:3306
              environment:
                   MYSQL_ROOT_PASSWORD: redmine
                   MYSQL_DATABASE: redmine
              command:
                   - --character-set-server=utf8mb4
                   - --collation-server=utf8mb4_unicode_ci

docker container 생성 및 기동 -> 자동 시작 등록됨

    $ docker compose up -d
    $ docker ps -a

docker container 접근

    $ docker exec -it redmine bash
    $ docker exec -it db bash

SMTP 설정파일(configuration.yml) 수정 및 복사  
(삽질하지 말고 Gmail을 쓰자!! 보안수준 낮은 앱 https://support.google.com/accounts/answer/6010255?hl=ko#)

    $ cd /srv/docker
    $ docker cp redmine:/usr/src/redmine/config/configuration.yml.example ./configuration.yml
    $ sudo vi configuration.yml
    $ docker cp ./configuration.yml redmine:/usr/src/redmine/config/
    $ docker compose restart

기본 데이터 입력

    $ docker exec -it redmine bash
    # rake redmine:load_default_data RAILS_ENV=production

초기 패스워드

    admin / admin

Redmine WYSIWYG Editor plugin 설치
   
    $ sudo apt -y install git
    $ cd /srv/dockerredmine/plugins/
    $ sudo git clone https://github.com/taqueci/redmine_wysiwyg_editor.git
    $ cd /srv/docker/
    $ docker compose restart

첨부파일 백업: /srv/docker/redmine/files

DB 백업

    $ docker exec db sh -c 'exec mariadb-dump --all-databases -uroot -p"$MYSQL_ROOT_PASSWORD"' > /srv/docker/redmine.sql

복원할 DB 백업 파일 복사

    $ cd /srv/docker
    $ docker cp ./redmine.sql db:/root/
    $ docker exec -it db bash

DB 복원

    # cd /root
    # mysql -uroot -predmine < ./redmine.sql
    # exit

레드마인 서버 쉘

    $ docker exec -it redmine bash

마이그레이션

    # bundle exec rake db:migrate RAILS_ENV=production
    # bundle exec rake tmp:cache:clear bundle exec rake tmp:sessions:clear
    # exit

Docker 재기동

    $ docker compose restart


## Redmine Plugin 설치

* 플러그인의 소스를 git 이나 서브버전 저장소로부터 체크 아웃
* 또는 zip 이나 tar.gz 로 제공되는 패키지를 다운로드
* plugins 디렉터리에 압축을 해제
* 레드마인 설치 디렉터리에서 번들 명령어로 데이타 이관을 실행

    bundle exec rake redmine:plugins:migrate RAILS_ENV=production

