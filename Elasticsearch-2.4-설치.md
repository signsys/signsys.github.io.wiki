Elasticsearch 2.4.4 다운로드  
```
$ curl -L -O https://download.elastic.co/elasticsearch/release/org/elasticsearch/distribution/tar/elasticsearch/2.4.4/elasticsearch-2.4.4.tar.gz
```
설치 설명서 https://www.elastic.co/guide/kr/elasticsearch/reference/current/gs-installation.html  
다운로드 https://www.elastic.co/downloads/past-releases/elasticsearch-2-4-4  

압축해제
```
$ tar -xvf elasticsearch-2.4.4.tar.gz
```
실행
```
$ cd elasticsearch-2.4.4/bin
$ ./elasticsearch -d
```
포트확인
```
$ netstat -tnlp
```
Elasticsearch API를 외부접속
```
$ cd elasticsearch-2.4.4/config
$ vi elasticsearch.yml
```
elasticsearch.yml 내용변경
```
network.host: 111.222.333.444 # 외부만 접속
network.host: 0.0.0.0         # 내부+외부 접속
```