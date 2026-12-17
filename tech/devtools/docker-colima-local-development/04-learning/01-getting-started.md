---
date: 2026-12-17
tags: [tech]
type: tech-tool-study
status: draft
---

# 시작하기

[[tech/devtools/docker-colima-local-development/README|학습 경로]]

## 1. Colima의 Docker Engine 연결

Homebrew를 사용하는 경우 Colima, Docker CLI, Compose 플러그인을 설치한다. `brew info docker-compose`의 Caveats를 따라 CLI가 플러그인 디렉터리를 찾도록 설정하고, `docker compose version`으로 확인한다. 지원되는 macOS 버전과 설치 조건은 Colima 공식 문서에서 확인한다.

```sh
brew install colima docker docker-compose
brew info docker-compose
colima start --runtime docker
colima status
docker context ls
docker context show
docker version
docker compose version
```

활성 context와 endpoint가 Colima를 가리키고 `docker version`에 Client와 Server가 모두 나오는지 확인한다. 기본 프로필의 context 이름이 `colima`로 표시되면 `docker context use colima`로 선택할 수 있다. 대상이 계속 다르면 `DOCKER_CONTEXT`와 `DOCKER_HOST` 설정을 확인한다.

## 2. 앱에서 Compose 서비스 이름으로 접속

빈 실습 디렉터리에 다음 두 파일을 만든다. 예제의 DB 자격 증명은 이 로컬 실습용이다.

`compose.yaml`

```yaml
name: colima-study
services:
  app:
    build: .
    environment:
      DATABASE_URL: postgresql://study:local-study@db:5432/study
    depends_on:
      db:
        condition: service_healthy
    ports:
      - "127.0.0.1:8080:8080"
  db:
    image: postgres:16
    environment:
      POSTGRES_USER: study
      POSTGRES_PASSWORD: local-study
      POSTGRES_DB: study
    healthcheck:
      test: ["CMD", "pg_isready", "-h", "127.0.0.1", "-U", "study", "-d", "study"]
      interval: 2s
      timeout: 3s
      retries: 15
    volumes:
      - db-data:/var/lib/postgresql/data
volumes:
  db-data:
```

`Dockerfile`

```dockerfile
FROM python:3.12-slim
RUN pip install --no-cache-dir "psycopg[binary]>=3.2,<4"
WORKDIR /app
COPY <<EOF /app/server.py
import os
from http.server import BaseHTTPRequestHandler, HTTPServer

import psycopg


class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        with psycopg.connect(os.environ["DATABASE_URL"]) as connection:
            database_name = connection.execute("SELECT current_database()").fetchone()[0]

        self.send_response(200)
        self.send_header("Content-Type", "text/plain; charset=utf-8")
        self.end_headers()
        self.wfile.write(f"database={database_name}\n".encode())


HTTPServer(("0.0.0.0", 8080), Handler).serve_forever()
EOF
CMD ["python", "server.py"]
```

```sh
docker compose config --quiet
docker compose up -d --build
docker compose ps
curl -fsS http://127.0.0.1:8080/
```

`database=study` 응답은 macOS에서 공개된 앱 포트에 닿고, 앱이 Compose 네트워크에서 `db:5432`로 접속했음을 보여 준다. 응답에 실패하면 `docker compose logs app db`로 연결 오류를 확인한다. 호스트에서 8080 포트를 이미 쓰고 있다면 포트 매핑의 호스트 쪽 숫자와 `curl` URL을 함께 바꾼다.

## 3. 데이터 수명 확인

```sh
docker compose exec -T db psql -v ON_ERROR_STOP=1 -U study -d study <<'SQL'
CREATE TABLE IF NOT EXISTS notes (id integer PRIMARY KEY, body text NOT NULL);
INSERT INTO notes VALUES (1, 'volume persists') ON CONFLICT (id) DO NOTHING;
SQL

docker compose down
docker compose up -d --wait
docker compose exec -T db psql -U study -d study -c 'TABLE notes;'
```

같은 context와 Compose 프로젝트에서 `volume persists`가 조회되면 재기동 뒤에도 named volume이 유지된 것이다. `docker compose down -v`는 이 예제의 named volume을 삭제한다. 다음 실습을 위해 DB를 켜 둔다.

## Sources

- Colima 설치와 시작 <https://github.com/abiosoft/colima>
- Homebrew Compose 패키지 <https://formulae.brew.sh/formula/docker-compose>
- Compose 시작 순서 <https://docs.docker.com/compose/how-tos/startup-order/>
- Compose 네트워크 <https://docs.docker.com/compose/how-tos/networking/>
- PostgreSQL 공식 이미지와 데이터 경로 <https://hub.docker.com/_/postgres>
