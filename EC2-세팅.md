비용문제로 서버를 이관하는 과정에서 EBT를 권한 문제로 세팅하지 못하는 문제가 발생하여 EC2 인스턴스를 세팅하게 되었음

# apt update & java install
`
sudo apt update -y
sudo apt install openjdk-11-jre-headless
java -version
`

# 환경변수 세팅
`
sudo chmod 777 /etc/profile
`

/etc/profile 파일에서 다음 구문 추가 <br/>
export JAVA_HOME=/usr/lib/jvm/java-11-openjdk-amd64/bin/java <br/>
export PATH=$PATH:$JAVA_HOME/bin <br/>
export CLASSPATH=$JAVA_HOME/jre/lib:$JAVA_HOME/lib/tools.jar <br/>
export RDS_HOSTNAME=호스트IP <br/>
export RDS_PORT=포트번호 <br/>
export RDS_USERNAME=아이디 <br/>
export RDS_PASSWORD=비밀번호 <br/>

# 포트 리다이렉트
`
iptables -A PREROUTING -t nat -i eth0 -p tcp --dport 80 -j REDIRECT --to-port 5000
`

# 시간대 변경
`
sudo timedatectl set-timezone Asia/Seoul
`
이슈 #39 참고

# 애플리케이션 실행
`
nohup java -jar iroas-v.0.13.jar &
`

# 참고
권한 <br/>
- https://wotres.tistory.com/entry/Chmod-777-755-%EC%9D%98%EB%AF%B8-%EA%B6%8C%ED%95%9C-%EC%84%A4%EC%A0%95 <br/>

nohup <br/>
- https://rapil.tistory.com/2  <br/>
- https://blog.acronym.co.kr/555 <br/>
- https://joonyon.tistory.com/entry/%EC%89%BD%EA%B2%8C-%EC%84%A4%EB%AA%85%ED%95%9C-nohup-%EA%B3%BC-%EB%B0%B1%EA%B7%B8%EB%9D%BC%EC%9A%B4%EB%93%9C-%EB%AA%85%EB%A0%B9%EC%96%B4-%EC%82%AC%EC%9A%A9%EB%B2%95 <br/>
- https://blog.acronym.co.kr/555 <br/>

EC2 <br/>
- https://velog.io/@jonghyun3668/SpringBoot-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-EC2-%EB%B0%B0%ED%8F%AC%ED%95%98%EA%B8%B0 <br/>
- https://velog.io/@cws0718/EC2-%EC%84%A4%EC%B9%98%EC%84%A4%EC%A0%95-%EB%AA%A8%EC%9D%8C <br/>

JAVA <br/>
- https://gaemi606.tistory.com/entry/AWS-EC2%EC%97%90-JAVA%EC%84%A4%EC%B9%98-%EB%B0%8F-%ED%99%98%EA%B2%BD%EB%B3%80%EC%88%98-%EC%84%A4%EC%A0%95 <br/>
- https://davelogs.tistory.com/71

Linux PID 확인 명령어 <br/>
- https://codechacha.com/ko/linux-ps/ <br/>

.Xauthority does not exist
- https://seogilang.tistory.com/2163

yum:command not found
- https://investechnews.com/sudo-yum-command-not-found/

포트포워딩 & 포트 리다이렉트
- https://pgmjun.tistory.com/53