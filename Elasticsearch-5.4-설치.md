Java 8 설치  
https://zetawiki.com/wiki/%EC%9A%B0%EB%B6%84%ED%88%AC_Java_8_%EC%84%A4%EC%B9%98  
```
$ sudo apt-get install software-properties-common
$ sudo add-apt-repository ppa:webupd8team/java
$ sudo apt-get update
$ sudo apt-get install oracle-java8-installer
```

Elasticsearch 5.4 설치  
https://www.elastic.co/guide/kr/elasticsearch/reference/current/gs-installation.html
```
$ curl -L -O https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-5.4.3.tar.gz
$ tar -xvf elasticsearch-5.4.3.tar.gz
$ cd elasticsearch-5.4.3/bin
$ ./elasticsearch
```