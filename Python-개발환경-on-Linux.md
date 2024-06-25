# Anaconda 설치

## Anaconda 설치 on CentOS 7, Rocky Linux 8/9

참고: https://docs.anaconda.com/anaconda/install/linux/#  

Anaconda Installer 다운로드: https://repo.anaconda.com/archive/

    $ sudo yum install -y wget
    $ sudo yum install -y bzip2   --> bzip2 설치
    $ mkdir Downloads
    $ cd Downloads
    $ wget https://repo.anaconda.com/archive/Anaconda3-2020.07-Linux-x86_64.sh
    $ bash Anaconda3-2020.07-Linux-x86_64.sh
    $ source ~/.bashrc
    $ conda -V

***

# Jupyter Notebook 설정

참고: https://goodtogreate.tistory.com/entry/IPython-Notebook-%EC%84%A4%EC%B9%98%EB%B0%A9%EB%B2%95  

(원격서버로 설정 참고)  

설정파일 생성

    $ cd ~
    $ mkdir notebook
    $ jupyter notebook --generate-config   --> 설정파일 생성 ~/.jupyter/jupyter_notebook_config.py
    $ vi ~/.jupyter/jupyter_notebook_config.py

--> jupyter_notebook_config.py 변경 내용

    c = get_config()
    c.NotebookApp.allow_origin = '*'                         --> 모든 IP 접속 허용
    c.NotebookApp.ip = '172.16.7.99'                         --> 서버의 IP
    c.NotebookApp.notebook_dir = '/home/sigadmin/notebook/'  --> 작업 디렉토리
    c.NotebookApp.open_browser = False                       --> 브라우저 실행 금지
    c.NotebookApp.password = ''                              --> 패스워드
    c.NotebookApp.port = 9999                                --> 접속 포트

백그라운드 실행(Ubuntu 14.04)

    $ nohup jupyter notebook &

서비스 등록

    $ sudo vi /etc/systemd/system/jupyter.service

--> jupyter.service 파일내용

    [Unit]
    Description=Jupyter Notebook Server
     
    [Service]
    Type=simple 
    PIDFile=/run/jupyter.pid
    User=sigadmin
    ExecStart=/bin/bash -c ". /home/sigadmin/anaconda3/bin/activate;jupyter-notebook"
    WorkingDirectory=/home/sigadmin
     
    [Install]
    WantedBy=multi-user.target

systemd 자동실행 등록

    $ sudo systemctl daemon-reload
    $ sudo systemctl enable jupyter.service

서비스 시작/정지/상태

    $ sudo systemctl start jupyter.service
    $ sudo systemctl stop jupyter.service
    $ sudo systemctl status jupyter.service

***

# Google Chrome 설치

## Google Chrome 설치 on CentOS 7

참고: https://www.tecmint.com/install-google-chrome-on-redhat-centos-fedora-linux/

Google Chrome YUM repository 설정


    $ sudo vi /etc/yum.repos.d/google-chrome.repo

--> 내용 추가

    [google-chrome]
    name=google-chrome
    baseurl=http://dl.google.com/linux/chrome/rpm/stable/$basearch
    enabled=1
    gpgcheck=1
    gpgkey=https://dl-ssl.google.com/linux/linux_signing_key.pub

Google Chrome 설치

    $ sudo yum install -y google-chrome-stable
    $ google-chrome --version

## Google Chrome 설치 on Ubuntu 14.04

참고: https://gist.github.com/yancyn/114903abed7f1051bca97d3e64991cf2#file-chrome-ubuntu-md

    $ wget -q -O - https://dl-ssl.google.com/linux/linux_signing_key.pub | sudo apt-key add -
    $ sudo sh -c 'echo "deb [arch=amd64] http://dl.google.com/linux/chrome/deb/ stable main" >> /etc/apt/sources.list.d/google-chrome.list'
    $ sudo apt-get update
    $ sudo apt-get install google-chrome-stable
    $ google-chrome --version

## Google Chrome 설치 on Ubuntu 16.04

참고: https://gist.github.com/yancyn/114903abed7f1051bca97d3e64991cf2#file-chrome-ubuntu-md

    $ mkdir Downloads
    $ cd Downloads
    $ wget https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb
    $ sudo dpkg -i --force-depends google-chrome-stable_current_amd64.deb
    $ google-chrome --version
 
## Google Chrome 설치 on Ubuntu 22.04

참고: https://seong6496.tistory.com/332

    $ sudo apt update
    $ sudo apt -y install wget
    $ mkdir ~/Downloads
    $ cd ~/Downloads
    $ wget https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb
    $ sudo apt --fix-broken install ./google-chrome-stable_current_amd64.deb
    $ google-chrome --version
  
***

# ChromeDriver 설치

아래 URL에서 설치된 chromium-browser와 호환되는 chromedriver를 확인  

http://chromedriver.chromium.org/downloads  

아래 URL에서 호환되는 chromedriver를 다운로드  

http://chromedriver.storage.googleapis.com/index.html  

    $ cd ~/Downloads
    $ wget https://chromedriver.storage.googleapis.com/84.0.4147.30/chromedriver_linux64.zip

chromedriver.zip 파일을 압축해제 -> 압축해제한 파일을 /usr/bin으로 이동  

    $ sudo yum install -y unzip
    $ unzip chromedriver_linux64.zip
    $ sudo mv chromedriver /usr/bin
    $ sudo chmod a+x /usr/bin/chromedriver  --> 전체 사용자 실행 권한 부여
    $ chromedriver -version

***

# Oracle Instant Client 설치

## RPM Files 설치 on CentOS 7 (Oracle 11g)

참고: https://cx-oracle.readthedocs.io/en/latest/user_guide/installation.html#oracle-instant-client-rpms  

다운로드: https://www.oracle.com/database/technologies/instant-client/linux-x86-64-downloads.html  

파일명: oracle-instantclient11.2-basic-11.2.0.4.0-1.x86_64.rpm (오라클 버전에 따라 다운로드)  

다운로드 후 RPM 설치

    $ sudo yum install -y oracle-instantclient11.2-basic-11.2.0.4.0-1.x86_64.rpm
    $ sudo yum install -y libaio

permanently add Instant Client to the runtime link path

    $ sudo su -c "echo /usr/lib/oracle/11.2/client64/lib > /etc/ld.so.conf.d/oracle-instantclient.conf"
    $ sudo ldconfig

환경변수에 경로 추가

    $ vi ~/.bashrc

--> 파일 끝에 아래 내용 추가

    export LD_LIBRARY_PATH=/usr/lib/oracle/11.2/client64/lib:$LD_LIBRARY_PATH

환경변수 적용

    $ source  ~/.bashrc

## Zip Files 설치 on Ubuntu 14.04 (Oracle 11g)

참고: https://cx-oracle.readthedocs.io/en/latest/user_guide/installation.html#oracle-instant-client-zip-files  

다운로드: https://www.oracle.com/database/technologies/instant-client/linux-x86-64-downloads.html  

파일명: instantclient-basic-linux.x64-11.2.0.4.0.zip (오라클 버전에 따라 다운로드)  

다운로드 후 압축풀기

    $ sudo mkdir /opt/oracle
    $ sudo mv instantclient-basic-linux.x64-11.2.0.4.0.zip /opt/oracle
    $ cd /opt/oracle
    $ sudo unzip instantclient-basic-linux.x64-11.2.0.4.0.zip

libaio1 설치

    $ sudo apt install libaio1

permanently add Instant Client to the runtime link path

    $ sudo su -c "echo /opt/oracle/instantclient_11_2 > /etc/ld.so.conf.d/oracle-instantclient.conf"
    $ sudo ldconfig

환경변수에 경로 추가

    $ vi ~/.bashrc

--> 파일 끝에 아래 내용 추가

    export LD_LIBRARY_PATH=/opt/oracle/instantclient_11_2:$LD_LIBRARY_PATH

환경변수 적용

    $ source  ~/.bashrc

## cx_oracle 설치

    $ pip install cx_oracle

***

# 필요한 모듈 설치

conda-forge에서 jPype 설치

    $ conda install -c conda-forge jpype1

pip에서 모듈 설치

    $ pip install konlpy         --> KoNLPy 설치
    $ pip install elasticsearch  --> Elastic Search 설치
    $ pip install schedule       --> schedule 설치

***

# PyInstaller 설치  

참고: http://cafe.daum.net/_c21_/bbs_search_read?grpid=1V0Ky&fldid=eEPA&datanum=5&q=exe&_referer=V7kfJwkeLEGMZxGlgqZEmYVHqBrX2OhS  

spec 파일 얻기

    $ pyinstaller --onefile test.py

spec 파일 편집(Analysis 내부 datas 변경)

    datas=[("/home/sigadmin/anaconda3/lib/python3.6/site-packages/konlpy/", "./konlpy"),("/home/sigadmin/anaconda3/lib/python3.6/site-packages/konlpy/java/", "./konlpy/java"),("/home/sigadmin/anaconda3/lib/python3.6/site-packages/konlpy/data/tagset/*", "./konlpy/data/tagset"),],

실행 파일 만들기

    $ pyinstaller test.spec

