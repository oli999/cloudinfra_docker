
## postgres db 컨테이너 만들기

```bash
# 컨테이너가 실행시에 주입되는 환경변수를 -e 옵션으로 주입해 줄수 있다.
# postgres:15 이미지를 만든 사람이 설정한대로 환경변수를 주입해주면 알아서 동작한다
# 컨테이너 실행시에 정해진 환경변수의 값이 존재한다면 그 값에 따라서 동작이 준비된다.
docker run -d \
    -p 5432:5432 \
    -e POSTGRES_USER=scott \
    -e POSTGRES_PASSWORD=tiger \
    -e POSTGRES_DB=scott_db \
    --name my-postgres \
    postgres:15

# 실행중인 container 에 -it 옵션과 함께 /bin/bash 로 접속하기
docker exec -it my-postgres /bin/bash

```

## 접속해서 sample 테이블을 만들고 sample 데이터를 넣는다

<img src="./images/image01.png">

```bash
# container 중지
docker container stop my-postgres

# container 다시 시작
docker container start my-postgres

# 접속해서 데이터가 유지 되는지 확인
docker exec -it my-postgres /bin/bash

root@2288b5e74ded:/# psql -U scott -d scott_db
psql (15.20 (Debian 15.20-1.pgdg13+1))
Type "help" for help.

scott_db=# select * from member;
 num | name | addr  
-----+------+-------
   1 | kim  | seoul
   2 | park | pusan
(2 rows)

# 빠져 나와서 
exit
exit

# container 를 삭제하면? 다시 시작해도 데이터가 유지 되지 않는다.
docker container rm -f my-postgres

# container 새로 시작
docker run -d \
    -p 5432:5432 \
    -e POSTGRES_USER=scott \
    -e POSTGRES_PASSWORD=tiger \
    -e POSTGRES_DB=scott_db \
    --name my-postgres \
    postgres:15

# container 에 다시 접속해서 
docker exec -it my-postgres /bin/bash

# 테이블을 확인해보면 데이터가 유지 되지 않는걸 확인할수 있다.
root@5f6b5decca80:/# psql -U scott -d scott_db
psql (15.20 (Debian 15.20-1.pgdg13+1))
Type "help" for help.

scott_db=# select * from member;
ERROR:  relation "member" does not exist
LINE 1: select * from member;
                      ^
scott_db=# 
```