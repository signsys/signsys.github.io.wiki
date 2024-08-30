# Docker 설치 on Ubuntu 24.04/22.04/20.04

## Docker 설치

참고: https://docs.docker.com/engine/install/ubuntu/

문서를 참고하여 설치 스크립트를 작성

설치 스크립트: docker-install.sh

    $ vi docker-install.sh

--> 내용 추가

    #!/usr/bin/env bash
    ## INFO: https://docs.docker.com/engine/install/ubuntu/
    
    # Add Docker's official GPG key:
    sudo apt-get update
    sudo apt-get -y install ca-certificates curl
    sudo install -m 0755 -d /etc/apt/keyrings
    sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
    sudo chmod a+r /etc/apt/keyrings/docker.asc
    
    # Add the repository to Apt sources:
    echo \
      "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
      $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
      sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
    
    # Install Docker CE
    sudo apt-get update && sudo apt-get -y install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
    
    # Use Docker without root
    sudo usermod -aG docker $(whoami)
    groups $(whoami)

설치

    $ chmod u+x docker-install.sh
    $ ./docker-install.sh
    $ sudo shutdown -r now                --> usermod 적용

확인

    $ docker version
    $ docker compose version
    $ docker run hello-world

## cgroup 드라이버 구성

Kubernetes 설치하는 경우: 컨테이너 런타임과 kubelet은 "cgroup 드라이버"라는 속성을 갖고 있으며, cgroup 드라이버는 리눅스 머신의 cgroup 관리 측면에 있어서 중요하다

참고: https://morian-kim.tistory.com/17

설정 확인

    $ docker info

--> 확인할 정보

    Storage Driver: overlay2
    Cgroup Driver: systemd

위의 정보가 아닌 경우 설정 변경

    $ cat <<EOF | sudo tee /etc/docker/daemon.json
    {
      "exec-opts": ["native.cgroupdriver=systemd"],
      "log-driver": "json-file",
      "log-opts": {
        "max-size": "100m"
      },
      "storage-driver": "overlay2"
    }
    EOF
    $ sudo systemctl restart docker
    $ docker info

# Docker 설치 on Rocky Linux 9/8

## Docker 설치

참고: https://docs.docker.com/engine/install/centos/

Rocky Linux는 CentOS 설치 문서를 참고하여 설치 스크립트를 작성

설치 스크립트: docker-install.sh

    $ vi docker-install.sh

--> 내용 추가

    #!/usr/bin/env bash
    ## INFO: https://docs.docker.com/engine/install/centos/
    
    sudo yum install -y yum-utils
    sudo yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
    sudo yum install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
    sudo systemctl start docker
    sudo systemctl enable docker
    
    # Use Docker without root
    sudo usermod -aG docker $(whoami)
    groups $(whoami)

설치

    $ chmod u+x docker-install.sh
    $ ./docker-install.sh
    $ sudo shutdown -r now                --> usermod 적용을 위해

확인

    $ docker version
    $ docker compose version
    $ docker run hello-world

## cgroup 드라이버 구성

Kubernetes 설치하는 경우: 컨테이너 런타임과 kubelet은 "cgroup 드라이버"라는 속성을 갖고 있으며, cgroup 드라이버는 리눅스 머신의 cgroup 관리 측면에 있어서 중요하다

참고: https://morian-kim.tistory.com/17

설정 확인

    $ docker info

--> 확인할 정보

    Storage Driver: overlay2
    Cgroup Driver: systemd

위의 정보가 아닌 경우 설정 변경

    $ cat <<EOF | sudo tee /etc/docker/daemon.json
    {
      "exec-opts": ["native.cgroupdriver=systemd"],
      "log-driver": "json-file",
      "log-opts": {
        "max-size": "100m"
      },
      "storage-driver": "overlay2"
    }
    EOF
    $ sudo systemctl restart docker
    $ docker info
