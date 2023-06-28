# Tibero 6 설치 on CentOS 7

데모 라이선스: https://technet.tmaxsoft.com/

다운로드: https://technet.tmaxsoft.com/ko/front/download/findDownloadList.do?cmProductCode=0301

참조: [Tibero 온라인매뉴얼>설치 전 준비사항](https://technet.tmaxsoft.com/upload/download/online/tibero/pver-20150504-000001/tibero_install/chapter_preinstall.html)

참조: [Tibero 온라인매뉴얼>데이터베이스 설치>수동 설치>UNIX환경](https://technet.tmaxsoft.com/upload/download/online/tibero/pver-20150504-000001/tibero_install/chapter_database_install.html#sect_install_manual_unix)

참조: https://goldsony.tistory.com/4

참조: https://blog.opendocs.co.kr/?cat=2&paged=2

선행작업: [OpenJDK 1.8 설치](https://github.com/signsys/signsys.github.io/wiki/JDK-%EC%84%A4%EC%B9%98#openjdk-%EC%84%A4%EC%B9%98-on-centos-7)

user 추가 / sudo group에 추가

    # adduser tibero
    # passwd tibero
    # usermod -aG wheel tibero
    # su - tibero

파일 다운로드

경로: /home/tibero/


