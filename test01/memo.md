# memo.md

## fastapi 를 실행하는 custom 이미지 만들어 보기

```bash
# python3.11 이 설치되어 있는 이미지를 이용해서 container 실행하기
docker run -d -it --name python-app python:3.11-slim bash

# /app 디렉토리 생성
docker exec python-app mkdir -p /app

# requirements.txt 파일 복사
docker cp requirements.txt python-app:/app/requirements.txt

# requirements.txt 파일의 내용을 이용해서 페키지 설치
docker exec -it -w /app python-app pip install --no-cache-dir -r requirements.txt

# src 폴더안에 있는 python application 파일 복사  
docker cp src/. python-app:/app/

# container 가 실행될때 실행할 명령어를 넣어서 이미지를 만든다 
docker  commit \
-c 'WORKDIR /app' \
-c 'CMD ["uvicorn","main:app","--host","0.0.0.0","--port","8000"]' \
python-app \
python-app:v1.0

# 생성된 이미지 확인하기 
docker image ls
REPOSITORY    TAG         IMAGE ID       CREATED          SIZE
python-app    v1.0        6a113376344f   18 seconds ago   153MB

# 이미지를 만들기 위해서 실행했던 container 삭제
docker container rm -f python-app

# 새로만든 이미지를 이용해서 container 실행하기
docker run -d -p 8000:8000 --name python-app python-app:v1.0

# 테스트
curl localhost:8000

# 컨테이너 중지
docker container stop python-app

# 실행중인 container 목록 확인
docker container ls

# 중지된 container 도 확인
docker container ls -a

# 중지된 container 삭제  (-f 옵션은 실행중인 container 를 강제 삭제할때)
docker container rm python-app 
```
