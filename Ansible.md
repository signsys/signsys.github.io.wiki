# Ansible 설치

## Ansible 설치 on Ubuntu

참고: https://docs.ansible.com/ansible/latest/installation_guide/installation_distros.html#installing-ansible-on-ubuntu

설치

    $ sudo apt update
    $ sudo apt -y install software-properties-common
    $ sudo add-apt-repository --yes --update ppa:ansible/ansible
    $ sudo apt -y install ansible

## Ansible 설치 on CentOS7

참고: https://kim-dragon.tistory.com/53

설치

    sudo yum install -y epel-release
    sudo yum update -y
    sudo yum install -y ansible

# Ansible 사용법

SSH key 생성/전송

    $ ssh-keygen
    $ ssh-copy-id [원격서버계정ID]@[원격서버IP]
    $ ssh [원격서버계정ID]@[원격서버IP]

인벤토리파일 작성 

    $ sudo vi /etc/ansible/hosts

-> 내용 추가

    [web]
    172.16.0.98
    172.16.0.99

인벤토리 서버 확인

    $ ansible web -u root -m ping

셧다운

    $ ansible web -u root -m command -a "shutdown -P now"


    