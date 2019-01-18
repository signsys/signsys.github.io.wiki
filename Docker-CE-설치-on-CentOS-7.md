## Repository를 이용한 Docker 설치  

Docker 설치 및 repository 설정
~~~
$ sudo yum update
$ sudo yum install -y yum-utils device-mapper-persistent-data lvm2
$ sudo yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
$ sudo yum install -y docker-ce
$ sudo systemctl start docker
$ sudo docker run hello-world
~~~
부팅 시 Docker 자동시작 설정
~~~
$ sudo systemctl enable docker
~~~
Linux에 Docker Compose 설치
~~~
$ sudo curl -L https://github.com/docker/compose/releases/download/1.20.1/docker-compose-`uname -s`-`uname -m` -o /usr/local/bin/docker-compose
$ sudo chmod +x /usr/local/bin/docker-compose
$ docker-compose --version
~~~

https://docs.docker.com/install/linux/docker-ce/centos/#set-up-the-repository
