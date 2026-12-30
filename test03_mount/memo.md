
```bash
# 미리준비된 폴더를 mount 해서 사용하도록 한다
docker run -d -p 8080:80 -v ./nginx-index:/usr/share/nginx/html --name my-nginx-app  nginx:latest


```