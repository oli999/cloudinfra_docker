
## Dockerfile 을 현재 경로에 만들어 두고 이미지를 build 하는 예제

```bash
# Dockerfile 이 존재하는 경로에서 실행한다
# python-app2:latest 이미지 만들기 (. 은 현재 경로의 Dockerfile 을 이용해서 만들겠다는 의미)
docker build -t python-app2 .

# 이미지 목록 확인
docker image ls

# host 의 8001 port 를 container 의 8000 port 에 연결해서 python-app2:latest 이미지를 실행해보기 
# 컨테이너의 이름은 python-app2 로 설정
docker run -d -p 8001:8000 --name python-app2 python-app2:latest

# 실행중인 container 조회
docker container ls

# container 안으로 들어가 보기
docker exec -it python-app2 /bin/bash

ls -al
exit

# container 정지
docker container stop python-app2

# container 제거 (정지된 container 를 제거 할수 있다)
docker container rm python-app2



```