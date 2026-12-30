
```bash
# Dockerfile 을 이용해서 이미지를 빌드하고
# 이미지 이름 : my-nginx
docker build -t my-nginx .

docker image ls

# 빌드된 이미지를 이용해서 container 를 실행해 보세요
# container 이름 : my-nginx-app
docker run -d -p 8080:80 --name my-nginx-app my-nginx:latest

```