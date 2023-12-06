## 주의사항
### 502 BAD GATEWAY
구성에서 SERVER_PORT를 애플리케이션의 PORT와 일치 시킬 것.

### 서버 로그확인
```
cd /var/log/
sudo chmod -R 775 web.stdout.log    // 읽기 권한 허용
tail -f web.stdout.log              // 서버 로그 확인
```

### SSH 접속
AWS에서 제공하는 기본 OS별 사용자 계정
![image](https://github.com/MTVSquad/IROAS-Server/assets/94158097/e1bb7221-a9d0-4ff6-b1c9-34a793316759)

### RDS

AWS에서 제공하는 ip, port, id, password 이용해서 연결.

![image](https://github.com/MTVSquad/IROAS-Server/assets/94158097/4c063fec-bfa7-4dc9-b5a6-36521640f506)

### 이슈
[[REFACTOR] AWS EB 로그 Timezone KST로 변경](https://github.com/MTVSquad/IROAS-Server/issues/39)

### 추가사항
https://shinsunyoung.tistory.com/114

### 참고

Elastic Beanstalk 개발자 안내서
https://docs.aws.amazon.com/ko_kr/elasticbeanstalk/latest/dg/environments-cfg-softwaresettings.html#environments-cfg-softwaresettings-console

AWS에서 제공하는 기본 OS별 사용자 계정 모음<br></br>
https://papababo.tistory.com/entry/EC2-Instance-%EC%9D%98-ssh-%EC%A0%91%EA%B7%BC%EC%8B%9C-OS%EB%B3%84-%EA%B8%B0%EB%B3%B8-username#google_vignette

Elasticbeanstalk 502 BAD GATEWAY <br></br>
https://icthuman.tistory.com/entry/AWS-Elastic-Beanstalk-%EB%B0%B0%ED%8F%AC-%ED%8A%B8%EB%9F%AC%EB%B8%94%EC%8A%88%ED%8C%85Azure-WebApp%EA%B3%BC-%EA%B0%84%EB%8B%A8%EB%B9%84%EA%B5%90

READ 권한 허용 <br></br>
https://velog.io/@jaehyeon23/open-for-write-permission-denied

RDS 환경설정 확인 <br></br>
https://docs.aws.amazon.com/ko_kr/elasticbeanstalk/latest/dg/java-rds.html