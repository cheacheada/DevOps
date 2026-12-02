# 9주차 — 쿠버네티스

교안 08 「쿠버네티스」의 설치, 클러스터 탐색, Pod 및 자가 치유 실습을 정리했다.

## 핵심 개념

- Minikube는 로컬에 Kubernetes 클러스터를 띄운다. `kubectl`은 API 서버에 조회와 변경을 요청한다.
- 스케줄러가 Pod를 실행할 노드를 결정하고, 노드의 kubelet이 컨테이너를 관리한다. 컨트롤러는 선언된 상태와 현재 상태를 계속 비교한다.
- Pod는 배포의 기본 단위다. Deployment가 만든 ReplicaSet은 목표 복제본 수를 유지한다. Deployment가 관리하는 Pod가 삭제되면 ReplicaSet이 새 Pod를 생성한다.

## 실습 순서

Windows의 WSL2 Ubuntu에서 Docker가 동작하는지 확인하고, 설치한 Minikube와 kubectl로 과제용 클러스터를 조회한다.

```bash
export PATH="$HOME/.local/bin:$PATH"
docker info --format '{{.ServerVersion}}'
minikube start -p devops-project --driver=docker
kubectl --context devops-project get nodes
kubectl --context devops-project get pods -A
```

단독 Pod와 Deployment의 자가 치유를 비교할 때는 별도의 실습 네임스페이스에서 같은 이미지를 실행한다. Pod를 하나 삭제한 뒤 `kubectl get pods -w`에서 Deployment의 새 Pod 이름과 상태 전이를 관찰한다. 시작이 지연되면 `kubectl describe pod`에서 Events를 보고, 앱 로그는 `kubectl logs`로 확인한다.

## 확인한 결과

Ubuntu 24.04 WSL2에서 Docker 서버 29.1.3과 Minikube v1.39.0을 사용했다. Kubernetes v1.37.3의 `devops-project` 노드가 `Ready`가 됐고, 같은 클러스터에 방명록을 배포했다. [방명록 Deployment](../guestbook/k8s/deployment.yaml)
