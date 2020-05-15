docker run --name database -d -p 27017:27017 mongo --noauth --bind_ip=0.0.0.0

27017 포트에 0.0.0.0 으로 바인딩하는 문구이다.
-noauth 는 아이디랑 비번없이 들어갈 수 있다.


docker run --name database -v /home/test/mongodb/db:/data/db -d -p 27017:27017 mongo --noauth --bind_ip=0.0.0.0