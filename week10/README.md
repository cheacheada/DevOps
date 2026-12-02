# 10주차 — 쿠버네티스 배포와 서비스

교안 09 「쿠버네티스 배포와 서비스」와 교안 10 「왜 굳이」를 바탕으로 방명록 배포 구성을 정리했다.

## 배포와 접속

[Deployment](../guestbook/k8s/deployment.yaml)는 방명록 이미지, 복제본 수 2개, 컨테이너 포트 5000을 선언한다. [Service](../guestbook/k8s/service.yaml)는 `app: guestbook` 레이블로 Pod를 찾아 포트 80의 요청을 컨테이너 포트 5000으로 전달한다. NodePort 값은 30080이다. Service 이름과 포트가 유지되므로 Pod가 교체돼도 같은 주소를 사용한다.

```bash
kubectl --context devops-project apply --dry-run=server -f guestbook/k8s/
kubectl --context devops-project get deploy,rs,pods,svc
kubectl --context devops-project get endpointslice -l kubernetes.io/service-name=guestbook
kubectl --context devops-project rollout status deployment/guestbook
# 다른 터미널에서 curl -fsS http://localhost:18080/healthz
kubectl --context devops-project port-forward svc/guestbook 18080:80
```

Service는 있는데 접속이 안 되면 셀렉터, EndpointSlice의 준비 상태, `targetPort`와 앱이 실제로 듣는 포트를 차례로 확인한다. `port-forward`는 이번 로컬 확인에 사용했다. Service의 요청 분산은 클러스터 내부에서 Service 주소로 여러 요청을 보내고 응답의 Pod 이름을 비교해 관찰할 수 있다.

## 스케일링과 롤링 업데이트

`replicas`를 바꾸면 ReplicaSet이 Pod 수를 맞춘다. 이미지처럼 Pod 템플릿을 바꾸면 Deployment는 새 ReplicaSet을 만들고, 새 Pod가 준비되는 동안 기존 Pod를 점차 줄인다. `kubectl rollout history deployment/guestbook`으로 이력을 볼 수 있다. 현재 배포는 Argo CD가 관리하므로 변경이나 롤백은 Git에 기록한다.

Compose는 한 환경에서 Flask·Redis·nginx를 묶어 실행하는 데 사용했다. 이번 Kubernetes 실습에서는 Deployment가 Pod 수를 관리하고 Service가 접속 주소를 제공한다. Git은 두 환경의 설정 변경을 추적한다.

## 확인한 결과

매니페스트가 Kubernetes 서버 검증을 통과했고, 최종 배포에서 방명록 Deployment는 `2/2` 준비 상태였다. Windows에서 Service로 포트 포워딩한 뒤 방명록에 접속했다. [배포 PR](https://github.com/cheacheada/DevOps/pull/8)
