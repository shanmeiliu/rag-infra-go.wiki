Then make it **both frontend + backend**.

Best setup:

```text
Frontend shows:
UI: 8af31c2 · built 2026-06-11
API: 3d92ab7 · built 2026-06-11
```

Backend change:

```text
GET /version
```

returns:

```json
{
  "version": "0.1.0",
  "commit": "3d92ab7",
  "build_time": "2026-06-11T18:30:00Z"
}
```

Frontend change:

```text
VersionBadge fetches /version
and displays both frontend + backend versions.
```

For backend Go build, inject values using ldflags:

```bash
go build \
  -ldflags "\
    -X main.version=0.1.0 \
    -X main.commit=$(git rev-parse --short HEAD) \
    -X main.buildTime=$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
  -o api ./cmd/api
```

Then in `cmd/api/main.go` add:

```go
var (
	version = "dev"
	commit = "unknown"
	buildTime = "unknown"
)
```

and expose it through `/version` or `/healthz`.

That way even if only backend changes, the UI will show the backend commit changed.



Yes — for Docker, the cleanest way is **not** to manually run those commands. Make Docker run the build-info script automatically.

## Frontend changes needed

### 1. Add script

Create:

```text
scripts/write-build-info.sh
```

```bash
#!/usr/bin/env sh
set -eu

VERSION="${APP_VERSION:-0.1.0}"
COMMIT="${GIT_COMMIT:-$(git rev-parse --short HEAD 2>/dev/null || echo unknown)}"
BUILD_TIME="${BUILD_TIME:-$(date -u +"%Y-%m-%dT%H:%M:%SZ")}"

cat > .env.production.local <<EOF
VITE_APP_VERSION=$VERSION
VITE_GIT_COMMIT=$COMMIT
VITE_BUILD_TIME=$BUILD_TIME
EOF

echo "Generated frontend build info:"
cat .env.production.local
```

Then once locally:

```bash
chmod +x scripts/write-build-info.sh
```

Commit the executable file.

---

### 2. Update `package.json`

Add `prebuild`:

```json
{
  "scripts": {
    "prebuild": "./scripts/write-build-info.sh",
    "build": "tsc -b && vite build"
  }
}
```

Now this automatically happens:

```bash
npm run build
```

runs:

```bash
./scripts/write-build-info.sh
```

first.

So you do **not** need to manually run it every time.

---

## Dockerfile changes

In your frontend Dockerfile builder stage, add build args/env before `npm run build`:

```dockerfile
ARG APP_VERSION=0.1.0
ARG GIT_COMMIT=unknown
ARG BUILD_TIME=unknown

ENV APP_VERSION=${APP_VERSION}
ENV GIT_COMMIT=${GIT_COMMIT}
ENV BUILD_TIME=${BUILD_TIME}
```

Keep:

```dockerfile
RUN npm run build
```

Because `prebuild` now generates `.env.production.local`.

---

## Docker compose build command

When deploying frontend:

```bash
docker compose build frontend \
  --build-arg APP_VERSION=0.1.0 \
  --build-arg GIT_COMMIT=$(git rev-parse --short HEAD) \
  --build-arg BUILD_TIME=$(date -u +"%Y-%m-%dT%H:%M:%SZ")

docker compose up -d frontend
```

If you want no cache:

```bash
docker compose build --no-cache frontend \
  --build-arg APP_VERSION=0.1.0 \
  --build-arg GIT_COMMIT=$(git rev-parse --short HEAD) \
  --build-arg BUILD_TIME=$(date -u +"%Y-%m-%dT%H:%M:%SZ")

docker compose up -d frontend
```

---

## Add `.gitignore`

Because the script generates this file:

```text
.env.production.local
```

add:

```gitignore
.env.production.local
```

---

## Summary

You do **not** manually run this in production:

```bash
chmod +x scripts/write-build-info.sh
./scripts/write-build-info.sh
npm run build
```

You only do `chmod +x` once, commit the file, and Docker will run:

```bash
npm run build
```

which triggers `prebuild` automatically.

Yes — backend next.

Goal:

```text
GET /version
```

returns:

```json
{
  "version": "0.1.0",
  "commit": "abc123",
  "build_time": "2026-06-11T18:30:00Z"
}
```

Then frontend `VersionBadge` can show:

```text
UI  v0.1.0 · abc123
API v0.1.0 · def456
```

Backend files likely changed:

```text
cmd/api/main.go
internal/transport/http.go
Dockerfile / docker-compose build args
```

Build command later:

```bash
go build \
  -ldflags "-X main.version=0.1.0 -X main.commit=$(git rev-parse --short HEAD) -X main.buildTime=$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
  -o api ./cmd/api
```

Next step: add backend `/version`, then update frontend badge to fetch it.
