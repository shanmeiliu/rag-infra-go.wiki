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

