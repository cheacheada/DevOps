# DevOps 프로젝트 — 방명록 배포와 장애 복구

기존 Flask·Redis 방명록을 Windows의 WSL2 Ubuntu 24.04에서 Minikube에 배포했다. GitHub Actions로 이미지를 게시하고, Argo CD로 Git의 배포 설정을 클러스터에 동기화했다.

## 1. 환경과 기준 배포

- Minikube `devops-project`의 Kubernetes v1.37.3 노드가 `Ready`가 됐다.
- 기준 이미지 `ghcr.io/cheacheada/guestbook:de52b89`로 방명록 Pod 2개와 Redis 1개를 배포했다. Argo CD는 `Synced / Healthy`였고, Service로 쓴 글을 방명록 Pod 두 곳에서 읽었다. [기준 이미지 게시](https://github.com/cheacheada/DevOps/actions/runs/46906171661) · [기준 배포](https://github.com/cheacheada/DevOps/commit/493f963e8b01b7b52869f76ec897ac401390100d)
- GHCR은 비공개 패키지다. 게시된 태그를 인증된 Docker로 가져와 `minikube -p devops-project image load <이미지>`로 넣은 다음 배포했다. Redis 비밀번호는 클러스터 Secret에 있다.

## 2. 설정과 배포 실험

| 바꾼 항목 | 확인한 결과 |
| --- | --- |
| `APP_TITLE` | HTTP 200 응답의 HTML에 **안채림의 방명록** 표시 |
| `THEME_COLOR` | 렌더링된 CSS에서 `#2563EB` 확인. Pod 템플릿의 `config-version`을 올려 새 Pod에 ConfigMap 적용 |
| 복제본 `2 → 3` | 방명록 Deployment `READY 3/3`, `AVAILABLE 3` |
| 앱 포트 `5000 → 8000` | 앱 환경 변수, 컨테이너 포트, Service의 `targetPort`, 두 probe 포트를 같이 변경. EndpointSlice에서 8000, Service에서 `/readyz` HTTP 200 확인 |
| probe 경로 오류 및 원복 | 잘못된 두 경로에서 HTTP 404. 새 Pod `0/1`, 재시작 1회. 기존 Pod를 통해 Service HTTP 200. 정상 경로 복구 후 `Synced / Healthy`, `3/3` |
| 템플릿 코드 변경 및 이미지 교체 | 페이지 하단 문구 추가 후 `52cdbd4` 태그 게시. 새 이미지로 롤아웃한 뒤 페이지에서 문구를 확인하고, Service로 쓴 글을 방명록 Pod 3개에서 각각 조회 |

[설정 변경 PR](https://github.com/cheacheada/DevOps/pull/11) · [probe 오류 PR](https://github.com/cheacheada/DevOps/pull/12) · [probe 복구 PR](https://github.com/cheacheada/DevOps/pull/13) · [코드 변경 PR](https://github.com/cheacheada/DevOps/pull/14) · [이미지 배포 PR](https://github.com/cheacheada/DevOps/pull/15) · [새 이미지 게시 기록](https://github.com/cheacheada/DevOps/actions/runs/46909586075)

## 3. 실패와 복구

**Redis 시작 순서.** 첫 배포에서 방명록 Pod가 `Running`인데 `READY 0/1`이었다. `kubectl describe pod`에서 readiness의 HTTP 503을, 컨테이너 시작 로그에서 Redis 연결 거부를 확인했다. Redis가 응답하기 전에 앱이 시작해 메모리 모드로 들어갔다. 인증된 Redis `PING`이 `PONG`을 반환할 때까지 기다리는 init container를 추가했고, 재배포 후 두 복제본에서 같은 글을 읽었다. [수정 PR](https://github.com/cheacheada/DevOps/pull/9)

**의도적인 probe 경로 오류.** 정상 경로 `/readyz`, `/healthz`에 각각 `-intentional-error`를 붙였다. `kubectl get pod`에서 새 Pod의 `0/1`과 재시작 1회를 확인했고, `kubectl describe pod`에서 두 probe의 HTTP 404를 확인했다. readiness 실패로 새 Pod는 요청 대상에서 빠졌고, liveness 실패로 컨테이너가 재시작됐다. 정상 경로를 Git으로 복구한 뒤 세 복제본이 준비 상태가 됐다.

## 최종 확인

- Argo CD 리비전 `db9c8d3`에서 `Synced / Healthy`
- 방명록 `3/3`, Redis `1/1`, 이미지 `ghcr.io/cheacheada/guestbook:52cdbd4`
- 방명록 `GET /` 200, `POST /add` 302, `GET /api/entries` 200
- 세 복제본이 Redis에서 같은 테스트 글 `project-ci-cd-52cdbd4`를 읽음

[검증 명령과 출력](evidence.txt) · [Argo CD 설정](../argocd-application.yaml) · [워크플로](../.github/workflows/build.yml)

## 3분 발표 메모

1. **0:00–0:40 · 구성** — Compose에서는 Flask와 Redis를 함께 실행했다. Kubernetes에서는 복제본과 접속 주소를 관리하고, Actions는 이미지를 게시하며, Argo CD는 Git의 매니페스트를 적용한다.
2. **0:40–1:30 · 변경 결과** — 제목과 색, 복제본 3개, 앱 포트 8000을 보여 준다. 코드에 추가한 하단 문구가 새 커밋 태그 배포 후 보이는 것도 시연한다.
3. **1:30–2:30 · 실패와 복구** — 실제 Redis 시작 순서 문제의 503부터 보여 준다. 이어 의도적으로 발생시킨 404에서 readiness와 liveness의 차이, 정상 경로로 복구한 결과를 설명한다.
4. **2:30–3:00 · 다음에 먼저 확인할 것** — 이미지 태그, 앱 포트, Service 연결, Redis 준비 순서를 확인한다. 변경마다 Git 리비전과 rollout 결과를 함께 기록한다.
