Welcome to the Wiki wiki!
### 업로드
```
docker login
 아이디
 비밀번호

docker tag 기존image:기존tag 아이디/image:태그 -- 기존image:기존tag를 아이디/image:태그로 바꿔 새로 생성
docker push 새로생긴 이미지(아이디/image:태그)
```

### 다운로드
```
docker login
 아이디
 비밀번호

docker pull 받을 이미지(아이디/image:태그)
```