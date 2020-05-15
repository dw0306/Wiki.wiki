### Gitlab User 찾기
```
 docker exec -it gitlab /bin/bash
 gitlab-rails console
 email로 검색 : User.find_by(email: 'admin@local.host')
 id 로 검색 : user = User.where(id: 1).first
 사용자 로그인 아이디로 검색 : user = User.find_by(username: 'root')
``` 
### Gitlab 패스워드 변경 
```
 user.password = 'reset_password'
=> "reset_password"
user.password_confirmation = 'reset_password'
=> "reset_password"
user.save
=> true
```