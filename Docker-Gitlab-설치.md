### Gitlab 설치
```
docker pull gitlab/gitlab-ce:latest

docker run --detach 
--hostname 127.0.0.1 
--publish 4443:443 --publish 8080:80 --publish 222:22 
--name gitlab 
--restart always 
--volume /srv/gitlab/config:/etc/gitlab 
--volume /srv/gitlab/logs:/var/log/gitlab 
--volume /srv/gitlab/data:/var/opt/gitlab 
gitlab/gitlab-ce:latest
```
### docker run 명령어
```
detach -- 데몬모드로 실행.
publish -- 깃 이미지 내부에서 사용될 포트번호와 실제 머신의 포트번호를 맵핑해주는 옵션
name  -- 깃 이미지 생성시 부여할 이름
restart always -- 도커 실행시 항상 시작되도록 설정 하는 옵션
volume -- 호스트 OS와 컨테이너의 디렉터리를 공유한다.
```
