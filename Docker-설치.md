# Docker 설치 on Ubuntu 24.04/22.04/20.04

참고: https://docs.docker.com/engine/install/ubuntu/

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

# Docker 설치 on Rocky Linux 8/9

참고: https://docs.docker.com/engine/install/centos/

Repository 설정

    $ sudo yum install -y yum-utils
    $ sudo yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo

설치

    $ sudo yum -y install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
    $ sudo usermod -aG docker $(whoami)
    $ groups $(whoami)
    $ sudo shutdown -r now                --> usermod 적용

확인

    $ docker version
    $ docker compose version
    $ docker run hello-world

