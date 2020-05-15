### 컨테이너
```
docker ps -- 도커 컨테이너 확인 
docker ps -a  --- 정지된 컨테이너 확인 
docker stop 컨테이너ID -- 컨테이너 정지
docker stop $(docker ps -a -q) -- 컨테이너 전체 정지 
docker rm 컨테이너ID -- 컨테이너 삭제 
docker rm $(docker ps -a -q) -- 컨테이너 전체 삭제 
docker rm $(docker ps --filter 'status=exited' -a -q)  --- Exit 상태의 모든 컨테이너 삭제하기
```

### 이미지
```
docker images --- 도커 이미지 확인 
docker rmi 이미지name --- 도커 이미지 삭제 
docker rmi $(docker images -q) -- 도커 이미지 전체 삭제 
```

### 빌드 및 실행
```
docker build --tag REPOSITORY:TAG .  --- 도커 이미지 빌드
docker run -p PORT REPOSITORY:TAG  --- 도커 이미지 실행
```

### 기타
```
docker-machine.exe ip default -- machine 기본 IP
docker network ls -- network 리스트
ssh user@ip -- ip에 user로 접속
docker search jdk -- jdk가 설치된 이미지 찾기
```