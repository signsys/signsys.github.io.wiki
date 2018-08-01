PyInstaller 설치  
참고: http://cafe.daum.net/_c21_/bbs_search_read?grpid=1V0Ky&fldid=eEPA&datanum=5&q=exe&_referer=V7kfJwkeLEGMZxGlgqZEmYVHqBrX2OhS  

spec 파일 얻기
```
$ pyinstaller --onefile test.py
```

spec 파일 편집(Analysis 내부 datas 변경)
```
datas=[("/home/sigadmin/anaconda3/lib/python3.6/site-packages/konlpy/", "./konlpy"),("/home/sigadmin/anaconda3/lib/python3.6/site-packages/konlpy/java/", "./konlpy/java"),("/home/sigadmin/anaconda3/lib/python3.6/site-packages/konlpy/data/tagset/*", "./konlpy/data/tagset"),],
```

실행 파일 만들기
```
$ pyinstaller test.spec
```

