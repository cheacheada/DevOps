# 11주차 — 쿠버네티스 설정과 상태 점검

교안 11 「쿠버네티스 설정과 상태 점검」의 ConfigMap, Secret, 자원 요청·제한과 probe를 방명록에 적용했다.

## 설정과 자원

- [ConfigMap](../guestbook/k8s/configmap.yaml)의 `APP_TITLE`, `THEME_COLOR`, `REDIS_HOST`, `REDIS_PORT`는 앱 시작 시 환경 변수로 들어간다. 제목이나 색을 바꿀 때 기존 Pod에도 새 값을 적용하려면 Pod를 교체해야 한다. GitOps에서는 ConfigMap 변경과 함께 Deployment의 Pod 템플릿 주석도 변경해 롤아웃을 일으킬 수 있다.
- Redis 암호는 `guestbook-secret`에 저장하고 방명록과 [Redis](../guestbook/k8s/redis.yaml)가 같은 값을 참조한다. Secret의 `data`에 사용되는 base64는 인코딩이다. 저장소에는 키와 형식만 보여 주는 [예제](../guestbook/k8s/secret.yaml.example)를 둔다.
- 방명록의 CPU 요청과 제한은 각각 `100m`, `500m`이고, 메모리는 `64Mi`, `128Mi`다. 스케줄러는 요청량을 배치에 사용한다. CPU 제한을 초과하려 하면 실행이 제한되고, 메모리 제한을 초과하면 OOM으로 종료될 수 있다.

## 상태 점검과 실제 장애

| 항목 | 경로 | 실패 시 동작 |
| --- | --- | --- |
| liveness | `/healthz` | 연속 실패가 기준에 이르면 컨테이너를 재시작한다. |
| readiness | `/readyz` | Pod를 Service의 준비된 엔드포인트에서 제외한다. |

1. `kubectl --context devops-project get pods`로 `READY`, `STATUS`, `RESTARTS`를 확인했다. 첫 배포에서 방명록 2개가 `Running`인 상태로 `0/1`이었다.
2. `kubectl describe pod <방명록-Pod>`에서 readiness HTTP 503을 확인했다. `kubectl logs <방명록-Pod> -c web`의 시작 로그에 Redis 연결 거부가 있었다.
3. Redis Pod의 인증을 거친 `PING`은 `PONG`을 반환했다. 방명록이 Redis보다 먼저 시작하면서 메모리 모드로 전환한 것이 원인이었다.
4. [Deployment](../guestbook/k8s/deployment.yaml)에 인증된 Redis `PING`이 성공할 때까지 대기하는 init container를 추가했다. 재배포 후 방명록 2개가 모두 준비됐으며 같은 글을 조회했다. [수정 PR](https://github.com/cheacheada/DevOps/pull/9)
