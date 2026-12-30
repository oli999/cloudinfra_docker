
```bash
# ubuntu 최신 이미지를 이용해서 container 실행하기
# -d 는 백그라운드 실행
# -it 인터렉티브하게 terminal 도 제공할수 있도록 하는 옵션
# --name lab-ubuntu 는 만들어진 container 이름을 지정 (생략하면 랜덤한 이름)
# ubuntu:latest 에서  ubuntu 는 이미지의 이름  latest 는 버전 
docker run -d -it --name lab-ubuntu ubuntu:latest

# 다운로드된 image 목록 확인
docker image ls

# 실행중인 container 목록 확인
docker container ls
CONTAINER ID   IMAGE           COMMAND       CREATED              STATUS              PORTS     NAMES
59ec075bc244   ubuntu:latest   "/bin/bash"   About a minute ago   Up About a minute           lab-ubuntu

# 컨테이너 내부 셀 접속
docker exec -it lab-ubuntu /bin/bash
# ----- [ 여기서 부터 컨테이너 내부 ] ------
# ubuntu  배포판 확인
cat /etc/os-release

# 격리된 프로세스 목록 확인
ps aux

# 계정 확인
whoami

# 빠져 나오기
exit

# ----- [ 여기서 부터는 rocky ] --------
docker rm -f lab-ubuntu

# 혹시 nginx 가 실행중이면 stop 및 disable
sudo systemctl stop nginx
sudo systemctl disable nginx

# nginx 이미지를 이용해서 container 실행하기 
# -p 8080:80  은 host 의 8080 port 를 container 의 80 port 로 연결하기 
docker run -d -p 8080:80 --name web-nginx nginx:latest

# docker 프로세스 확인
docker ps

# curl 로 테스트
curl localhost:8080
# 외부 웹 브라우저에서 
# http://172.16.8.200:8080 

# 컨테이너 내부 접속
docker exec -it web-nginx /bin/bash

# --- [여기서부터 컨테이너 내부] ---
# 1. 컨테이너 내부 OS 배포판 확인 (Debian 기반)
cat /etc/os-release

# 2. 설치된 Nginx 버전 확인
nginx -v

# 3. nginx html 파일 목록 확인
ls -al /usr/share/nginx/html/

# 4. index.html 파일의 내용 수정해 보기
echo '<h1>Hello from Docker Nginx Container!</h1>' > /usr/share/nginx/html/index.html

# 빠져나가서
exit

# 다른 내용이 응답되는지 확인해 보기 
curl localhost:8080

# 컨테이너 삭제
docker rm -f web-nginx
```