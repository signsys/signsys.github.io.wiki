# Anaconda 설치
Anaconda Installer 다운로드: https://repo.anaconda.com/archive/
~~~
$ sudo yum install -y wget
$ sudo yum install -y bzip2   --> bzip2 설치
$ mkdir Downloads
$ cd Downloads
$ wget https://repo.anaconda.com/archive/Anaconda3-5.2.0-Linux-x86_64.sh
$ bash Anaconda3-5.2.0-Linux-x86_64.sh
$ source ~/.bashrc
~~~

***

# Jupyter Notebook 설정
설정파일 생성
~~~
$ jupyter notebook --generate-config   --> 설정파일 생성 ~/.jupyter/jupyter_notebook_config.py
~~~
서비스 등록
~~~
$ sudo vi /etc/systemd/system/jupyter.service
~~~
jupyter.service 파일내용
~~~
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
~~~

***

# Google Chrome 설치
참고  
https://www.tecmint.com/install-google-chrome-on-redhat-centos-fedora-linux/  
Google Chrome YUM repository 설정
~~~
$ sudo vi /etc/yum.repos.d/google-chrome.repo
~~~
내용 추가
~~~
[google-chrome]
name=google-chrome
baseurl=http://dl.google.com/linux/chrome/rpm/stable/$basearch
enabled=1
gpgcheck=1
gpgkey=https://dl-ssl.google.com/linux/linux_signing_key.pub
~~~
Google Chrome 설치
~~~
$ sudo yum install -y google-chrome-stable
~~~
Google Chrome 버전 확인
~~~
$ google-chrome --version
~~~

# Google Chrome 및 ChromeDriver 설치
아래 URL에서 설치된 chromium-browser와 호환되는 chromedriver를 확인  
http://chromedriver.chromium.org/downloads  

아래 URL에서 호환되는 chromedriver를 다운로드  
http://chromedriver.storage.googleapis.com/index.html  
~~~
$ cd ~/Download
$ wget https://chromedriver.storage.googleapis.com/84.0.4147.30/chromedriver_linux64.zip
~~~

chromedriver.zip 파일을 압축해제  
압축해제한 파일을 /usr/bin으로 이동  
~~~
$ sudo yum install -y unzip
$ unzip chromedriver_linux64.zip
$ sudo mv chromedriver /usr/bin
$ chromedriver -version
$ sudo chmod a+x /usr/bin/chromedriver  --> 전체 사용자 실행 권한 부여
~~~

***

CentOS에 chromium-browser 오프라인 설치를 위한 rmp 다운로드
~~~
$ sudo yum install epel-release -y
$ mkdir rpm
$ cd rpm
$ sudo yum install chromium -y --downloadonly --downloaddir=. -> 설치하지 않고 rpm 다운로드
$ sudo yum install -y *.rpm -> 다운로드한 rpm 설치
~~~

CentOS에 chromium-browser 온라인 설치
~~~
$ sudo yum install epel-release -y
$ sudo yum install chromium -y
~~~

Ubuntu에 chromium-browser 설치
~~~
$ sudo apt-get install chromium-browser
~~~

chromedriver와 chromium의 호환되는 버전을 확인해야 한다. 
~~~
$ chromium-browser -version
$ chromedriver -version
~~~

.  
.  

# PhantomJS 설치
PhantomJS 다운로드  
http://phantomjs.org/download.html  
 
phantomjs-2.1.1-linux-x86_64.tar.bz2 압축풀기  
/usr/bin 폴더에 복사
