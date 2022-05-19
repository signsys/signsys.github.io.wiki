# Docker & Kubernetes 설치(Ubuntu 20.04)

## Docker 설치

참고: https://docs.docker.com/engine/install/ubuntu/

참고: https://github.com/tedilabs/fastcampus-devops/blob/main/3-docker-kubernetes/env/ubuntu/install-docker.sh

설치

    $ cat > install-docker.sh        --> 아래 내용 복사
    $ chmod u+x install-docker.sh
    $ ./install-docker.sh
    $ exit                           --> 로그 아웃 후 다시 로그 인

--> 내용

    #!/usr/bin/env bash
    ## INFO: https://docs.docker.com/engine/install/ubuntu/

    set -euf -o pipefail

    DOCKER_USER=name

    # Install dependencies
    sudo apt-get update && sudo apt-get install -y \
      apt-transport-https \
      ca-certificates \
      curl \
      gnupg \
      lsb-release

    # Add Docker’s official GPG key
    curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --yes --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg

    # Set up the stable repository
    echo \
      "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu \
      $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

    # Install Docker CE
    sudo apt-get update && sudo apt-get install -y docker-ce docker-ce-cli containerd.io

    # Use Docker without root
    sudo usermod -aG docker $DOCKER_USER

확인

    $ docker --version


## Docker Compose 설치

참고: https://docs.docker.com/compose/install/

참고: https://github.com/tedilabs/fastcampus-devops/blob/main/3-docker-kubernetes/env/ubuntu/install-docker-compose.sh

설치

    $ cat > install-docker-compose.sh        --> 아래 내용 복사
    $ chmod u+x install-docker-compose.sh
    $ ./install-docker-compose.sh

--> 내용

    #!/usr/bin/env bash
    ## INFO: https://docs.docker.com/compose/install/

    set -euf -o pipefail

    DOCKER_COMPOSE_VERSION=v2.5.1

    # Download and install
    sudo curl -L "https://github.com/docker/compose/releases/download/${DOCKER_COMPOSE_VERSION}/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
    sudo chmod +x /usr/local/bin/docker-compose

확인

    $ docker-compose --version


## kubectl 설치

참고: https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/#install-using-native-package-management

참고: https://github.com/tedilabs/fastcampus-devops/blob/main/3-docker-kubernetes/env/ubuntu/install-kubectl.sh

설치

    $ cat > install-kubectl.sh                --> 아래 내용 복사
    $ chmod u+x install-kubectl.sh
    $ ./install-kubectl.sh


--> 내용

    #!/usr/bin/env bash
    ## INFO: https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/#install-using-native-package-management

    set -euf -o pipefail

    # Install dependencies
    sudo apt-get update && sudo apt-get install -y \
      apt-transport-https \
      ca-certificates \
      curl \
      gnupg \
      lsb-release

    # Add kubectl's official GPG key
    curl -fsSL https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo gpg --dearmor -o /usr/share/keyrings/kubernetes-archive-keyring.gpg

    # Set up the repository
    echo "deb [signed-by=/usr/share/keyrings/kubernetes-archive-keyring.gpg] https://apt.kubernetes.io/ kubernetes-xenial main" | sudo tee /etc/apt/sources.list.d/kubernetes.list

    # Install kubectl
    sudo apt-get update && sudo apt-get install -y kubectl

확인

    $ kubectl info


## kustomize 설치

참고: https://kubectl.docs.kubernetes.io/installation/kustomize/binaries/

참고: https://github.com/tedilabs/fastcampus-devops/blob/main/3-docker-kubernetes/env/ubuntu/install-kustomize.sh

설치

    $ cat > install-kustomize.sh                --> 아래 내용 복사
    $ chmod u+x install-kustomize.sh
    $ ./install-kustomize.sh


--> 내용

    #!/usr/bin/env bash
    ## INFO: https://kubectl.docs.kubernetes.io/installation/kustomize/binaries/

    set -euf -o pipefail

    KUSTOMIZE_VERSION=v4.4.1

    # Download kustomize binary
    curl -s "https://raw.githubusercontent.com/kubernetes-sigs/kustomize/kustomize/${KUSTOMIZE_VERSION}/hack/install_kustomize.sh"  | bash

    # Install to /usr/local/bin
    sudo install -o root -g root -m 0755 kustomize /usr/local/bin/kustomize

확인

    $ kustomize version






***

# Docker & Kubernetes 설치 on CentOS 7

## Docker 설치

참고: https://docs.docker.com/engine/install/centos/

Docker 설치  

    $ sudo yum update -y
    $ sudo yum install -y yum-utils net-tools
    $ sudo yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
    $ sudo yum install -y docker-ce docker-ce-cli containerd.io
    $ sudo systemctl start docker
    $ sudo systemctl enable docker
    $ sudo docker version

## Kubernetes 설치

참고: https://kubernetes.io/ko/docs/setup/production-environment/tools/kubeadm/install-kubeadm/

Swap 해제

    $ sudo swapoff -a
    $ sudo sed -i '/swap/s/^/#/' /etc/fstab
    $ sudo shutdown -r now

iptables가 bridged traffic을 보게 설정

    $ cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
    br_netfilter
    EOF
    $ cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
    net.bridge.bridge-nf-call-ip6tables = 1
    net.bridge.bridge-nf-call-iptables = 1
    EOF
    $ sudo sysctl --system

방화벽 설정

    $ sudo firewall-cmd --permanent --zone=public --add-port=6443/tcp
    $ sudo firewall-cmd --permanent --zone=public --add-port=2379-2380/tcp
    $ sudo firewall-cmd --permanent --zone=public --add-port=10250/tcp
    $ sudo firewall-cmd --permanent --zone=public --add-port=10259/tcp
    $ sudo firewall-cmd --permanent --zone=public --add-port=10257/tcp
    $ sudo firewall-cmd --permanent --zone=public --add-port=30000-32767/tcp
    $ sudo firewall-cmd --reload
    $ sudo firewall-cmd --list-all

Docker의 cgroup 변경: https://morian-kim.tistory.com/17

    $ sudo docker info | grep -i cgroup
    $ cat <<EOF | sudo tee /etc/docker/daemon.json
    {
      "exec-opts": ["native.cgroupdriver=systemd"],
      "log-driver": "json-file",
      "log-opts": {
        "max-size": "100m"
      },
      "storage-driver": "overlay2",
      "storage-opts": [
        "overlay2.override_kernel_check=true"
      ]
    }
    EOF
    $ sudo systemctl restart docker
    $ sudo docker info | grep -i cgroup

permissive 모드로 SELinux 설정(효과적으로 비활성화)

    $ sudo setenforce 0
    $ sudo sed -i 's/^SELINUX=enforcing$/SELINUX=permissive/' /etc/selinux/config

kubeadm, kubelet, kubectl 설치

    $ cat <<EOF | sudo tee /etc/yum.repos.d/kubernetes.repo
    [kubernetes]
    name=Kubernetes
    baseurl=https://packages.cloud.google.com/yum/repos/kubernetes-el7-\$basearch
    enabled=1
    gpgcheck=0
    EOF
    $ sudo yum install -y kubelet kubeadm kubectl --disableexcludes=kubernetes
    $ sudo systemctl start kubelet
    $ sudo systemctl enable kubelet


    


***

# Docker & Kubernetes 설치  on Ubuntu 20.04

## Docker 설치

참고: https://docs.docker.com/engine/install/ubuntu/  

업데이트 및 패키지 설치

    $ sudo apt-get update
    $ sudo apt-get -y install ca-certificates curl gnupg lsb-release net-tools

GPG key 추가 & Repository 설정(**stable** repository)

    $ curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
    $ echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

Docker Engine 설치

    $ sudo apt-get update
    $ sudo apt-get install -y docker-ce docker-ce-cli containerd.io
    $ sudo systemctl start docker
    $ sudo systemctl enable docker
    $ sudo docker version

## Kubernetes 설치

참고: https://kubernetes.io/ko/docs/setup/production-environment/tools/kubeadm/install-kubeadm/

Swap 해제

    $ sudo swapoff -a
    $ sudo sed -i '/swap/s/^/#/' /etc/fstab
    $ sudo shutdown -r now

iptables가 bridged traffic을 보게 설정

    $ cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
    br_netfilter
    EOF
    $ cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
    net.bridge.bridge-nf-call-ip6tables = 1
    net.bridge.bridge-nf-call-iptables = 1
    EOF
    $ sudo sysctl --system

방화벽 설정 또는 방화벽 해제

    $ sudo firewall-cmd --permanent --zone=public --add-port=6443/tcp
    $ sudo firewall-cmd --permanent --zone=public --add-port=2379-2380/tcp
    $ sudo firewall-cmd --permanent --zone=public --add-port=10250/tcp
    $ sudo firewall-cmd --permanent --zone=public --add-port=10259/tcp
    $ sudo firewall-cmd --permanent --zone=public --add-port=10257/tcp
    $ sudo firewall-cmd --permanent --zone=public --add-port=30000-32767/tcp
    $ sudo firewall-cmd --reload
    $ sudo firewall-cmd --list-all

Docker의 cgroup 변경: https://morian-kim.tistory.com/17

    $ sudo docker info | grep -i cgroup
    $ cat <<EOF | sudo tee /etc/docker/daemon.json
    {
      "exec-opts": ["native.cgroupdriver=systemd"],
      "log-driver": "json-file",
      "log-opts": {
        "max-size": "100m"
      },
      "storage-driver": "overlay2",
      "storage-opts": [
        "overlay2.override_kernel_check=true"
      ]
    }
    EOF
    $ sudo systemctl restart docker
    $ sudo docker info | grep -i cgroup

업데이트 및 패키지 설치

    $ sudo apt-get update
    $ sudo apt-get install -y apt-transport-https ca-certificates curl

GPG key 추가 & Repository 설정

    $ sudo curl -fsSLo /usr/share/keyrings/kubernetes-archive-keyring.gpg https://packages.cloud.google.com/apt/doc/apt-key.gpg
    $ echo "deb [signed-by=/usr/share/keyrings/kubernetes-archive-keyring.gpg] https://apt.kubernetes.io/ kubernetes-xenial main" | sudo tee /etc/apt/sources.list.d/kubernetes.list

kubeadm, kubelet, kubectl 설치

    $ sudo apt-get update
    $ sudo apt-get install -y kubelet kubeadm kubectl
    $ sudo apt-mark hold kubelet kubeadm kubectl

명령 자동 완성(일반 user)

    $ source <(kubectl completion bash)
    $ echo "source <(kubectl completion bash)" >> ~/.bashrc

명령 자동 완성(root)

    # source <(kubectl completion bash)
    # echo "source <(kubectl completion bash)" >> ~/.bashrc


## Master 작업: kubeadm으로 cluster 생성

참고: https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/create-cluster-kubeadm/

Control-plane node 초기화

    $ sudo kubeadm init

root 아닌 user의 kubectl 사용을 위한 명령

    $ mkdir -p $HOME/.kube
    $ sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
    $ sudo chown $(id -u):$(id -g) $HOME/.kube/config

root의 kubectl 사용을 위한 명령

    # export KUBECONFIG=/etc/kubernetes/admin.conf

kubeadmin jon 명령 저장

    $ cat > toket.txt

Pod Network add-on 설치(Weave Net add-on 설치)

    $ kubectl get nodes
    $ kubectl apply -f "https://cloud.weave.works/k8s/net?k8s-version=$(kubectl version | base64 | tr -d '\n')"
    $ kubectl get nodes

## Work Node 추가

Node 추가(root로 실행)

    $ su -
    # kubeadm join 172.16.9.10:6443 --token pejjft.2jakn85tcm2m3776 \
	--discovery-token-ca-cert-hash sha256:04ee29295e1582a90013e73129766623c506c93319ef5291acc979db6b58eabb

Master에서 확인

    $ kubectl get nodes -o wide


***

# Docker Compose 설치
참고: https://docs.docker.com/compose/install/  

    $ sudo curl -L "https://github.com/docker/compose/releases/download/1.25.4/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
    $ sudo chmod +x /usr/local/bin/docker-compose
    $ docker-compose --version



***

# Redmine

## Redmine 설치

https://hub.docker.com/_/redmine  
Docker 이미지(Redmine, MySQL) 다운로드

    $ sudo docker pull redmine
    $ sudo docker pull mysql

Docker 및 Redmine 디렉토리 생성

    $ cd /srv
    $ sudo mkdir docker
    $ sudo chmod 757 docker
    $ cd docker
    $ sudo mkdir redmine
    $ sudo chmod 757 redmine


docker-compose.yml 작성

    $ sudo vi docker-compose.yml

-> 내용

    version: '3.2'

    services:

         redmine:
              image: redmine:4.2
              restart: always
              container_name: redmine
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
                   REDMINE_SECRET_KEY_BASE: supersecretkey
                   
         db:
              image: mysql:5.7
              restart: always
              ports:
                   - 3306:3306
              environment:
                   MYSQL_ROOT_PASSWORD: redmine
                   MYSQL_DATABASE: redmine
              command:
                   - --character-set-server=utf8mb4
                   - --collation-server=utf8mb4_unicode_ci

docker container 생성 및 기동

    $ sudo docker-compose up -d
    $ sudo docker ps -a

docker container 접근

    $ sudo docker exec -it redmine bash
    $ sudo docker exec -it docker_db_1 bash

SMTP 설정파일(configuration.yml) 수정 및 복사  
(삽질하지 말고 Gmail을 쓰자!! 보안수준 낮은 앱 https://support.google.com/accounts/answer/6010255?hl=ko#)

    $ cd /srv/docker
    $ sudo docker cp redmine:/usr/src/redmine/config/configuration.yml.example ./configuration.yml
    $ sudo vi configuration.yml
    $ sudo docker cp ./configuration.yml redmine:/usr/src/redmine/config/
    $ sudo docker-compose restart

기본 데이터 입력

    $ sudo docker exec -it redmine bash
    # rake redmine:load_default_data RAILS_ENV=production

초기 패스워드

    admin / admin

첨부파일 백업: /srv/docker/redmine/files  
DB 백업

    $ sudo docker exec docker_db_1 sh -c 'exec mysqldump --all-databases -uroot -p"$MYSQL_ROOT_PASSWORD"' > /srv/docker/redmine.sql

DB 백업 파일 복사

    $ cd /srv/docker
    $ sudo docker cp ./redmine.sql docker_db_1:/root/
    $ sudo docker exec -it docker_db_1 bash

DB 복원

    # cd /root
    # mysql -uroot -predmine < ./redmine.sql
    # exit

레드마인 서버 쉘

    $ sudo docker exec -it redmine bash

마이그레이션

    # bundle exec rake db:migrate RAILS_ENV=production
    # bundle exec rake tmp:cache:clear bundle exec rake tmp:sessions:clear
    # exit

Docker 재기동

    $ sudo docker-compose restart


.  
.  
## Redmine Plugin 설치
* 플러그인의 소스를 git 이나 서브버전 저장소로부터 체크 아웃
* 또는 zip 이나 tar.gz 로 제공되는 패키지를 다운로드
* plugins 디렉터리에 압축을 해제
* 레드마인 설치 디렉터리에서 번들 명령어로 데이타 이관을 실행
~~~
bundle exec rake redmine:plugins:migrate RAILS_ENV=production
~~~
.  
.  
.  
***

# Docker CE 설치 on Ubuntu 16.04
Docker repository 설정
~~~
$ sudo apt-get update
$ sudo apt-get install
$ sudo apt-get install apt-transport-https ca-certificates curl software-properties-common
$ curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
$ sudo apt-key fingerprint 0EBFCD88
$ sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
~~~
Linux에 Docker Compose 설치
~~~
$ sudo curl -L https://github.com/docker/compose/releases/download/1.20.1/docker-compose-`uname -s`-`uname -m` -o /usr/local/bin/docker-compose
$ sudo chmod +x /usr/local/bin/docker-compose
$ docker-compose --version
~~~
https://docs.docker.com/install/linux/docker-ce/ubuntu/#set-up-the-repository


