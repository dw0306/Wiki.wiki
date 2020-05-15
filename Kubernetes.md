### Pod
```
쿠버네티스에서 가장 기본적인 배포 단위로, 컨테이너를 포함하는 단위
컨테이너를 개별적으로 하나씩 배포하는 것이 아니라 Pod라는 단위로 배포
하나 이상의 컨테이너를 포함한다.
```

### Volume
```
컨테이너 리스타트에 상관 없이 파일을 영속적으로 저장 
데이타 베이스와 같이 영구적으로 파일을 저장해야 하는 경우에 사용 
볼륨은 컨테이너의 외장 디스크로 생각하면 된다. 
Pod가 기동할때 컨테이너에 마운트해서 사용

```

### 컨트롤러
```
애플리케이션을 설정하고 배포하는 것을 조금 더 편리하게 관리하기 위해서 사용하는 개념
기본 오브젝트들을 생성하고 이를 관리하는 역할
Replication Controller (aka RC), Replication Set, DaemonSet, Job, StatefulSet, Deployment가 있음
```
##### Replication Controller
```
Pod를 관리해주는 역할(지정된 숫자로 Pod를 기동, 관리)
Replica의 수, Pod Selector, Pod Template 3가지로 구성
  ● Pod Selector : 라벨을 기반으로 하여, RC가 관리한 Pod를 가지고 오는데 사용
  ● Replica 수 : RC에 의해서 관리되는 Pod의 수만큼 Pod의 수를 유지하는 역활
  ● Pod Template : Pod에 대한 정보(도커이미지,포트, 라벨)등에 대한 정보를 정의하는 곳.
```
##### ReplicaSet
```
Replication Controllerd와 비슷
Replication Controller 는 Equality 기반 Selector를 이용하는데 반해, Replica Set은 Set 기반의 Selector를 이용
```
##### Deployment
```
Replication controller와 Replica Set의 좀더 상위 추상화 개념
```

### Pod 내부 접속(수정이 안됨)
```
kubectl exec pod명 -it bash
```
