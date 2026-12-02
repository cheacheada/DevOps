# 13주차 — GitOps와 Argo CD

교안 13 「깃옵스」를 바탕으로 GitHub Actions에서 게시한 방명록 이미지를 Minikube에 배포했다.

## 배포 흐름

1. 앱 변경을 `main`에 머지하면 Actions가 커밋 태그 이미지를 GHCR에 게시한다.
2. 배포할 태그를 [Deployment](../guestbook/k8s/deployment.yaml)의 `image`에 기록하고 PR을 머지한다. 이 실습은 비공개 GHCR 이미지를 인증된 Docker로 내려받아 `minikube -p devops-project image load`로 미리 넣었다. 새 태그를 배포할 때도 이 단계가 필요하다.
3. [Argo CD Application](../argocd-application.yaml)은 `cheacheada/DevOps`의 `main`에서 `guestbook/k8s`를 읽어 `default` 네임스페이스에 적용한다.

`Synced`는 라이브 설정이 Git 선언과 일치한다는 뜻이다. `Healthy`는 배포된 리소스의 상태가 정상이라는 뜻이다. `selfHeal`은 클러스터에서 직접 수정해 생긴 차이를 Git 선언대로 되돌린다. `prune`은 관리 중인 리소스가 Git에서 삭제되면 클러스터에도 반영한다. 롤백 시에는 배포 선언을 바꾼 커밋을 되돌려 변경 이력을 남긴다.

```bash
kubectl --context devops-project -n argocd get application guestbook
kubectl --context devops-project -n argocd get application guestbook \
  -o jsonpath='{.status.sync.revision}{"\n"}'
kubectl --context devops-project -n default rollout status deployment/guestbook
kubectl --context devops-project -n default get deploy,pods
# 별도 터미널에서 Argo CD 접속을 열려면 HTTPS 포트를 포워딩한다.
kubectl --context devops-project -n argocd port-forward svc/argocd-server 18443:443
```

Recreate는 기존 Pod를 종료한 뒤 새 Pod를 시작한다. RollingUpdate는 Pod를 점진적으로 교체한다. Blue/Green은 두 환경을 준비한 뒤 트래픽을 전환하고, Canary는 새 버전에 보내는 트래픽을 소량부터 늘린다. 교안에서는 Prometheus로 메트릭을 수집하고 Grafana로 시각화한다. 응답 시간, 요청 수, 오류율, 자원 사용을 관찰하면 새 버전의 영향을 파악할 수 있다.

## 확인한 결과

Argo CD가 배포 리비전 `493f963`을 `Synced / Healthy`로 표시했다. 배포 이미지 태그는 `de52b89`였고, 방명록 2개와 Redis 1개가 준비됐다. Service를 통해 쓴 테스트 글을 두 방명록 Pod에서 각각 확인했다. [배포 PR](https://github.com/cheacheada/DevOps/pull/8) · [검증한 리비전](https://github.com/cheacheada/DevOps/commit/493f963e8b01b7b52869f76ec897ac401390100d)
