# Oracle 10g 설치(Docker)

Oracle 10g Docker 이미지

    $ docker pull dragonbest520/oracle-xe-10g

실행 스크립트

    $ cat << EOF | ora10g_dstart.sh
    #!/bin/sh
    
    docker run --name oracle10g -d -p 1521:1521 -p 10022:22 -p 18080:8080 --mount source=oracle_xe_10g_vol,target=/usr/lib/oracle -e ORACLE_ALLOW_REMOTE=true --restart=always dragonbest520/oracle-xe-10g
    EOF