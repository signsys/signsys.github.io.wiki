# Elasticsearch 5.4 설치 on Ubuntu 16
Java 8 설치  
https://zetawiki.com/wiki/%EC%9A%B0%EB%B6%84%ED%88%AC_Java_8_%EC%84%A4%EC%B9%98  
~~~
$ sudo apt-get install software-properties-common
$ sudo add-apt-repository ppa:webupd8team/java
$ sudo apt-get update
$ sudo apt-get install oracle-java8-installer
~~~

Elasticsearch 5.4 설치  
https://www.elastic.co/guide/kr/elasticsearch/reference/current/gs-installation.html
~~~
$ curl -L -O https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-5.4.3.tar.gz
$ tar -xvf elasticsearch-5.4.3.tar.gz
$ cd elasticsearch-5.4.3/bin
$ ./elasticsearch -d
~~~
Elasticsearch API를 외부접속
~~~
$ cd elasticsearch-2.4.4/config
$ vi elasticsearch.yml
~~~
elasticsearch.yml 내용변경
~~~
network.host: 172.16.1.10     # 서버의 IP에 외부에서만 접속
network.host: 0.0.0.0         # 내부+외부 접속
~~~
  
# Elasticsearch 2.4 설치  
Elasticsearch 2.4.4 다운로드  
~~~
$ curl -L -O https://download.elastic.co/elasticsearch/release/org/elasticsearch/distribution/tar/elasticsearch/2.4.4/elasticsearch-2.4.4.tar.gz
~~~
설치 설명서 https://www.elastic.co/guide/kr/elasticsearch/reference/current/gs-installation.html  
다운로드 https://www.elastic.co/downloads/past-releases/elasticsearch-2-4-4  

압축해제
~~~
$ tar -xvf elasticsearch-2.4.4.tar.gz
~~~
실행
~~~
$ cd elasticsearch-2.4.4/bin
$ ./elasticsearch -d
~~~
포트확인
~~~
$ netstat -tnlp
~~~
Elasticsearch API를 외부접속
~~~
$ cd elasticsearch-2.4.4/config
$ vi elasticsearch.yml
~~~
elasticsearch.yml 내용변경
~~~
network.host: 111.222.333.444 # 외부만 접속
network.host: 0.0.0.0         # 내부+외부 접속
~~~  
  
# ElasticSearch 예제
~~~
http://localhost:9200/gware_bbs/_search?q=subject:서울시&pretty&from=0&size=4&sort=num:desc
~~~