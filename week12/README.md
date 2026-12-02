# 12주차 — GitHub Actions

교안 12 「깃허브 액션」을 바탕으로 방명록의 린트, 테스트, 이미지 빌드와 GHCR 게시를 자동화했다.

## 워크플로

[Build and Push Image](../.github/workflows/build.yml)는 GitHub 러너에서 다음 순서로 실행된다.

1. 코드 체크아웃과 Python 환경 준비
2. `ruff check . --select=E9,F`로 문법 관련 오류와 정의되지 않은 이름 등 검사
3. [unittest](../guestbook/tests/test_app.py)로 `/healthz` 및 글 작성·조회 확인
4. QEMU·Buildx 준비, 게시 조건을 충족하면 `GITHUB_TOKEN`으로 GHCR 로그인
5. 커밋 해시 등 태그를 결정한 뒤 `linux/amd64`와 `linux/arm64` 이미지 빌드 및 조건부 게시

| 실행 계기 | 동작 |
| --- | --- |
| `main` 대상 PR | 린트·테스트·빌드 |
| `main`에 앱이나 워크플로 변경 반영 | 린트·테스트·빌드·게시 |
| `main`에서 수동 실행 | 린트·테스트·빌드·게시 |

이미지를 다시 만들 필요가 없는 Kubernetes 매니페스트 변경은 `main`의 push 트리거에서 제외했다. 교안의 실패 실습에서는 정의되지 않은 변수로 Ruff 실패를, `/healthz`가 HTTP 500을 반환하도록 바꿔 테스트 실패를 관찰한다. 해당 실행에서 첫 실패 단계의 로그와 종료 코드를 확인한다. 브랜치 보호 규칙을 설정하면 특정 검사 통과를 머지 조건으로 지정할 수 있다.

## 확인한 결과

CI 설정 PR의 빌드가 통과했다. 머지 커밋의 Actions 실행에서는 GHCR 로그인과 빌드·게시 단계가 성공했고, `ghcr.io/cheacheada/guestbook:de52b89`를 내려받아 태그를 확인했다. 배포 매니페스트는 추적할 수 있도록 이 커밋 태그를 사용한다. [CI PR](https://github.com/cheacheada/DevOps/pull/7) · [게시 실행 기록](https://github.com/cheacheada/DevOps/actions/runs/46906171661)
