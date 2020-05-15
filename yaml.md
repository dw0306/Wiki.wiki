### test.yaml
pod만 생성됨
```
apiVersion: v1 #스크립트를 실행하기 위한 쿠버네티스 API 버전
kind: Pod #리소스의 종류를 정의
metadata: #리소스의 각종 메타 데이타
  name: test-pod-go
spec: #리소스에 대한 상세한 스펙
  containers: #Container 정의
  - name: test-pod
    image: lj502kr/test:0.1 #pod를 생성할 이미지를 지정
    ports:
    - containerPort: 9000 #Container를 기동한 포트를 지정
```

### test2.yaml
Deployment ,Pod ,Replica Sets 생성
```
apiVersion: apps/v1 #API Server에서 관리되는 API 버전
kind: Deployment #현재 yaml이 어떤 object를 생성하기 위함인지 kind에 설정
metadata: #Deployment object 자신의 고유 정보를 입력
  name: test-pod #Deployment object에 대한 Unique-key를 입력
spec: #Deployment object가 수행하는 내용에 대한 설정
  selector:
    matchLabels: #Deployment object가 관리해야할 Pod이 어떤 것인지 찾기 위해 selector 정보로 Pod의 label 정보를 비교하고 매칭되는 label을 갖는 Pod들만 관리 대상으로 생각함
      app: test
  replicas: 1 #pod 복제 개수를 지정
  template: #Deployment object가 생성할 Pod 관련 설정
    metadata: #리소스의 각종 메타 데이타
      labels:
        app: test
    spec:
      containers: #Container 정의
      - name: test
        image: lj502kr/test123:latest #pod를 생성할 이미지를 지정
        ports:
        - containerPort: 9001 #Container를 기동한 포트를 지정
```
### Service.yaml(LoadBalancer 타입) 안됨
```
kind: Service
apiVersion: v1
metadata:
  name: test-pod
spec:
  type: LoadBalancer
  ports:
    - port: 9001
      targetPort: 9001
  selector:
    component: test-pod
```
### ser.yaml
```
apiVersion: v1
kind: Service
metadata:
  name: test-pod2
spec:
  selector:
    app: test-docker
  type: NodePort
  ports:
    - protocol: TCP
      port: 9001
      targetPort: 9001
      nodePort: 30001
```
### yaml 파일 실행방법
kubectl creat -f yaml명.yaml