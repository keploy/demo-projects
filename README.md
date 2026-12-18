# demo-projects

Demo applications shown in the Keploy UI playground. The repo is
deliberately small: one toy API implemented three times (Go, Node.js,
Python), a seeded MongoDB, and a single combined Docker image that
bundles all of them — so a visitor can pick a stack, run it, and
drive Keploy's record/replay flow against it without hunting for a
sample app first.

## The demos

All three apps serve the same two endpoints on port 5000:

| Demo | Stack | Shows |
| --- | --- | --- |
| `projects/goapp/` | Go + Gin (`server.go`) | Record/replay basics against a plain HTTP service |
| `projects/javaScript/` | Node.js + Express (`server.js`) | Record/replay plus the Keploy JS SDK's dedup middleware (`@keploy/sdk/dist/v2/dedup/middleware.js`) mounted ahead of the routes |
| `projects/python/` | Python + Flask (`main.py`) | Record/replay basics against a Flask service |

- `GET /` → `Welcome to the world of animals.`
- `GET /animals` → a small JSON payload naming an animal

Each app directory also carries an OpenAPI 3.0 `schema.json`
("Animal API", `http://localhost:5000/`) describing those endpoints.

Supporting pieces under `projects/`:

- `mongo/` — `init-db.js` seeds `animal_db.animal_tb` (Lion, Cow,
  Tiger) and `dockerfile-mongo` builds the seeded MongoDB image, for
  demos that capture database calls downstream of the HTTP layer.
- `Dockerfile` — multi-stage build (Go, Node, Python stages) that
  assembles one runtime image containing all three apps side by
  side (`/app/go-app`, `/app/js-app`, `/app/python-app`), the
  enterprise Keploy binary, and pre-seeded `~/.keploy/` session
  files (`cred.yaml`, `installation-id.yaml`) the UI flow expects.
  The container idles (`sleep infinity`) so a session can start
  whichever app it needs.
- `.github/workflows/docker-release-arm64.yml` — tag-triggered
  workflow that builds the image and publishes it to `ghcr.io`.

## Running a demo

### Inside the combined image (the UI/playground path)

```bash
docker build -t keploy-demo -f projects/Dockerfile projects
docker run -it --rm keploy-demo
# inside the container, start the app you want, e.g.:
cd /app/go-app && go run server.go
```

Note the build downloads the enterprise Keploy binary for arm64;
build on arm64 (or adjust the download URL in the Dockerfile).

### Locally, per stack

```bash
# Go
cd projects/goapp && go run server.go

# Node.js (installs Express + @keploy/sdk)
cd projects/javaScript && npm install && node server.js

# Python (Flask; pymongo/arrow/coverage are also in requirements)
cd projects/python && pip install -r requirements.txt && python main.py
```

Then visit `http://localhost:5000/` and `http://localhost:5000/animals`,
or record traffic against the running app with Keploy as usual:

```bash
keploy record -c "<your app start command>"
```

## Contributing

Keep demos minimal and self-contained: one small API per stack,
dependencies declared in the stack's own manifest (`go.mod`,
`package.json`, `requirements.txt`), and endpoints kept identical
across stacks so UI flows stay interchangeable. Sign off commits
(`git commit -s`) per the repository's DCO check.
