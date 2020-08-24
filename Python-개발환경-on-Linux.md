# Anaconda 설치
Anaconda Installer 다운로드: https://repo.anaconda.com/archive/
~~~
$ sudo yum install -y wget
$ sudo yum install -y bzip2   --> bzip2 설치
$ mkdir Downloads
$ cd Downloads
$ wget https://repo.anaconda.com/archive/Anaconda3-2020.07-Linux-x86_64.sh
$ bash Anaconda3-2020.07-Linux-x86_64.sh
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

# Google Chrome 설치 on CentOS 7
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
$ google-chrome --version
~~~

***
# Google Chrome 설치 on Ubuntu 14.04
참고: https://gist.github.com/yancyn/114903abed7f1051bca97d3e64991cf2#file-chrome-ubuntu-md
~~~
$ wget -q -O - https://dl-ssl.google.com/linux/linux_signing_key.pub | sudo apt-key add -
$ sudo sh -c 'echo "deb [arch=amd64] http://dl.google.com/linux/chrome/deb/ stable main" >> /etc/apt/sources.list.d/google-chrome.list'
$ sudo apt-get update
$ sudo apt-get install google-chrome-stable
$ google-chrome --version
~~~
# Google Chrome 설치 on Ubuntu 16.04
참고: https://gist.github.com/yancyn/114903abed7f1051bca97d3e64991cf2#file-chrome-ubuntu-md
~~~
$ mkdir Downloads
$ cd Downloads
$ wget https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb
$ sudo dpkg -i --force-depends google-chrome-stable_current_amd64.deb
$ google-chrome --version
~~~
  
***

# ChromeDriver 설치
아래 URL에서 설치된 chromium-browser와 호환되는 chromedriver를 확인  
http://chromedriver.chromium.org/downloads  

아래 URL에서 호환되는 chromedriver를 다운로드  
http://chromedriver.storage.googleapis.com/index.html  
~~~
$ cd ~/Downloads
$ wget https://chromedriver.storage.googleapis.com/84.0.4147.30/chromedriver_linux64.zip
~~~
chromedriver.zip 파일을 압축해제 -> 압축해제한 파일을 /usr/bin으로 이동  
~~~
$ sudo yum install -y unzip
$ unzip chromedriver_linux64.zip
$ sudo mv chromedriver /usr/bin
$ sudo chmod a+x /usr/bin/chromedriver  --> 전체 사용자 실행 권한 부여
$ chromedriver -version
~~~

***
# Anaconda에서 KoNLPy (한글 형태소 분석기) 설치
conda-forge에서 jPype 설치
~~~
$ conda install -c conda-forge jpype1
~~~
pip에서 KoNLPy 설치
~~~
$ pip install konlpy
~~~

***
# Oracle Instant Client 설치
##  Zip Files on Ubuntu 14.04
~~~
~~~

***

# PyInstaller 설치  
참고: http://cafe.daum.net/_c21_/bbs_search_read?grpid=1V0Ky&fldid=eEPA&datanum=5&q=exe&_referer=V7kfJwkeLEGMZxGlgqZEmYVHqBrX2OhS  

spec 파일 얻기
~~~
$ pyinstaller --onefile test.py
~~~

spec 파일 편집(Analysis 내부 datas 변경)
~~~
datas=[("/home/sigadmin/anaconda3/lib/python3.6/site-packages/konlpy/", "./konlpy"),("/home/sigadmin/anaconda3/lib/python3.6/site-packages/konlpy/java/", "./konlpy/java"),("/home/sigadmin/anaconda3/lib/python3.6/site-packages/konlpy/data/tagset/*", "./konlpy/data/tagset"),],
~~~

실행 파일 만들기
~~~
$ pyinstaller test.spec
~~~
