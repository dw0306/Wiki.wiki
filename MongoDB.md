### mongoDB USER
```
db.createUser({
user: "test",
pwd: "test1234!@",
roles:["readWrite", "userAdmin"]
})
```

### mongoDB 접속테스트
```
mongo -u USER -p PW --authenticationDatabase DB명
mongo -u USER -p PW --host IP --authenticationDatabase DB명
```

### mongoDB Import
```
mongoimport --db DB명 --collection collection명 --type csv --file 파일명.csv --headerline
mongoimport -h 192.168.0.81 --port 27017-db DB명 --collection collection명 --type csv --file 파일명.csv --headerline
```

### mongoDB 명령어
```
show dbs-- 전체 DB 리스트 출력
db -- 사용중인 DB 출력
use db명 -- db명 사용(생성)
db.dropDatabase() -- 사용중인 DB를 삭제

show collections -- db 내의 collection 리스트 출력
db.createCollection(“book”) -- book Collection 생성
db.Collection .insert([{“key”:”field”},{“key”:”field”}]) -- Collection key/field 입력
db.Collection.drop() -- Collection 제거
db.Collection.find() -- Document 리스트를 확인
db.Collection.remove({“key”:”field”}) -- Document 리스트 삭제
```
### 비교 연산자
```
$eq : (equals) 주어진 값과 일치하는 값
$gt : (greater than) 주어진 값보다 큰 값
$gte : (greather than or equals) 주어진 값보다 크거나 같은 값
$lt : (less than) 주어진 값보다 작은 값
$lte : (less than or equals) 주어진 값보다 작거나 같은 값
$ne : (not equal) 주어진 값과 일치하지 않는 값
$in : 주어진 배열 안에 속하는 값
$nin : 주어빈 배열 안에 속하지 않는 값
ex. > db.articles.find( { “likes”: { $gt: 10, $lt: 30 } } )
```

### 논리 연산자
```
$or
$and
$not
$nor
ex. > db.articles.find({ $or: [ { “title”: “article01” }, { “writer”: “Alpha” } ] })
```

### where 연산자
```
where 연산자를 통하여 javascript expression 을 사용 할 수 있다.
ex. > db.articles.find({$where: "this.comments.length==0"})
```
