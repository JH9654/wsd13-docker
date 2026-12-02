# 웹서비스설계 13주차 Docker 실습 (한국어 분반)

Nginx 기반의 간단한 웹페이지를 Docker 이미지로 빌드하고 컨테이너로 실행하는 실습입니다.

## 파일 구성
- `Dockerfile` : `nginx:1.28-alpine` 기본 이미지에 `index.html`을 복사
- `.dockerignore` : 빌드에 불필요한 파일 제외
- `index.html` : 웹페이지 (v1 → v2로 제목 문구 수정)

## 실행 방법
Docker Desktop(Linux 컨테이너)을 실행한 뒤, 이 폴더에서 아래 명령을 실행합니다.

```bash
docker build -t wsd13ko:v2 .
docker run -d --name wsd13ko-v2 -p 127.0.0.1:18383:80 wsd13ko:v2
```

브라우저에서 http://127.0.0.1:18383 접속 → `Release v2 is online.` 확인

## v1 → v2 변경 내용
| 버전 | `index.html`의 `<h1>` 문구 | 이미지 태그 | 사용 포트 |
|---|---|---|---|
| v1 | Release v1 is online. | `wsd13ko:v1` | 18381 (A), 18382 (B) |
| v2 | Release v2 is online. | `wsd13ko:v2` | 18383 |

로컬 파일을 수정한 뒤 이미지를 다시 빌드하고 새 컨테이너를 실행해야 변경 내용이 반영됩니다.
기존 v1 컨테이너는 자동으로 바뀌지 않습니다. 변경 이력은 커밋 기록에서도 확인할 수 있습니다.

## 정리
```bash
docker stop wsd13ko-v2
docker rm wsd13ko-v2
docker image rm wsd13ko:v2
```