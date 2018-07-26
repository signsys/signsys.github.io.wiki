* 플러그인의 소스를 git 이나 서브버전 저장소로부터 체크 아웃
* 또는 zip 이나 tar.gz 로 제공되는 패키지를 다운로드
* plugins 디렉터리에 압축을 해제
* 레드마인 설치 디렉터리에서 번들 명령어로 데이타 이관을 실행
```
bundle exec rake redmine:plugins:migrate RAILS_ENV=production
```
