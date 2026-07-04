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

# Backend
Perfect, I have the files. I checked your current structure. We can do this cleanly with **very small backend changes**.

Your current flow is:

```text
cmd/api/main.go
        ↓
transport.NewHTTPHandler(...)
        ↓
internal/transport/http.go
        ↓
Routes()
```

so the best place for `/version` is the transport layer.  

Let's add it.

---

## 1. Update `cmd/api/main.go`

Near the imports, after imports before `loadEnv()`, add:

```go
var (
	version   = "dev"
	commit   = "unknown"
	buildTime = "unknown"
)
```

Example:

```go
import (
	"context"
	"log"
	"net/http"
	"os"

	"github.com/joho/godotenv"
	...
)

var (
	version   = "dev"
	commit   = "unknown"
	buildTime = "unknown"
)

func loadEnv() {
```

---

Now find:

```go
handler := transport.NewHTTPHandler(
	chatSvc,
	ingestionSvc,
	store,
	authCfg,
	authSvc,
	googleOAuth,
	sourcesSvc,
	missingQuestionsRepo,
	catProfileRepo,
)
```

Change to:

```go
handler := transport.NewHTTPHandler(
	chatSvc,
	ingestionSvc,
	store,
	authCfg,
	authSvc,
	googleOAuth,
	sourcesSvc,
	missingQuestionsRepo,
	catProfileRepo,
	transport.BuildInfo{
		Version:   version,
		Commit:    commit,
		BuildTime: buildTime,
	},
)
```

---

## 2. Update `internal/transport/http.go`

Add this struct:

```go
type BuildInfo struct {
	Version   string `json:"version"`
	Commit    string `json:"commit"`
	BuildTime string `json:"build_time"`
}
```

Put it above:

```go
type Handler struct {
```

---

Change `Handler`:

Current:

```go
type Handler struct {
	chatSvc              *chat.Service
	...
	catProfileRepo       *catprofile.Repository
}
```

Add:

```go
	buildInfo BuildInfo
```

So:

```go
type Handler struct {
	chatSvc              *chat.Service
	ingestionSvc         *ingestion.Service
	store                vectorstore.Store
	authCfg              auth.Config
	authSvc              *auth.Service
	googleOAuth          *auth.GoogleOAuthClient
	sourcesSvc           *sources.Service
	missingQuestionsRepo *missingquestions.Repository
	catProfileRepo       *catprofile.Repository

	buildInfo BuildInfo
}
```

---

Update constructor.

Current:

```go
func NewHTTPHandler(
	chatSvc *chat.Service,
	...
	catProfileRepo *catprofile.Repository,
) *Handler {
```

Change:

```go
func NewHTTPHandler(
	chatSvc *chat.Service,
	ingestionSvc *ingestion.Service,
	store vectorstore.Store,
	authCfg auth.Config,
	authSvc *auth.Service,
	googleOAuth *auth.GoogleOAuthClient,
	sourcesSvc *sources.Service,
	missingQuestionsRepo *missingquestions.Repository,
	catProfileRepo *catprofile.Repository,
	buildInfo BuildInfo,
) *Handler {
```

Then add:

```go
buildInfo: buildInfo,
```

Return becomes:

```go
return &Handler{
	chatSvc:              chatSvc,
	ingestionSvc:         ingestionSvc,
	store:                store,
	authCfg:              authCfg,
	authSvc:              authSvc,
	googleOAuth:          googleOAuth,
	sourcesSvc:           sourcesSvc,
	missingQuestionsRepo: missingQuestionsRepo,
	catProfileRepo:       catProfileRepo,
	buildInfo:            buildInfo,
}
```

---

## 3. Add route

In `Routes()` near:

```go
mux.HandleFunc("/healthz", h.health)
```

add:

```go
mux.HandleFunc("/version", h.version)
```

So:

```go
mux.HandleFunc("/healthz", h.health)
mux.HandleFunc("/version", h.version)
```

---

## 4. Add handler function

After `health()`:

```go
func (h *Handler) version(w http.ResponseWriter, r *http.Request) {
	w.Header().Set("Content-Type", "application/json")
	_ = json.NewEncoder(w).Encode(h.buildInfo)
}
```

---

## 5. Test local first

Normal:

```bash
go run ./cmd/api
```

Then:

```bash
curl localhost:8080/version
```

Expected:

```json
{
  "version":"dev",
  "commit":"unknown",
  "build_time":"unknown"
}
```

That is OK.

---

## 6. Test real build metadata

Run:

```bash
go build \
  -ldflags "\
-X main.version=0.1.0 \
-X main.commit=$(git rev-parse --short HEAD) \
-X main.buildTime=$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
  -o api ./cmd/api
```

Then:

```bash
./api
```

Now:

```bash
curl localhost:8080/version
```

should show:

```json
{
 "version":"0.1.0",
 "commit":"abc123",
 "build_time":"2026-07-04T..."
}
```

---

After this works, next step is Dockerfile:

```text
docker build
    ↓
inject commit
    ↓
/version shows deployed backend commit
```

Then update your frontend badge:

```text
Frontend v0.1.0 · aaa111
Backend  v0.1.0 · bbb222
```

This will solve your deployment tracking completely.
