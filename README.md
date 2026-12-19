# Demo Projects

The demo projects shown in the Keploy UI playground: tiny "animals" APIs
in three languages, plus a ready-to-run MongoDB, assembled into one
container image by `projects/Dockerfile`.

| Project | Stack | What it is |
|---|---|---|
| [`projects/goapp/`](projects/goapp/) | Go + Gin | `GET /` and `GET /animals` on port 5000 |
| [`projects/javaScript/`](projects/javaScript/) | Node + Express (Keploy SDK dedup middleware) | Same two routes on port 5000 |
| [`projects/python/`](projects/python/) | Python + Flask | Same two routes on port 5000 |
| [`projects/mongo/`](projects/mongo/) | MongoDB 7-style image (`mongo:latest`) | Seeded `animal_db` for demos that need a real database |

The three apps intentionally serve slightly different `/animals`
payloads (an object, a string, a list) — each is a standalone
first-run demo for its language, not one API implemented three times.

## The combined image

`projects/Dockerfile` builds one image containing all three apps
(Go, Node 18, Python 3.12), the Keploy enterprise binary, and the
demo credentials under `projects/cred.yaml` /
`projects/installation-id.yaml`. It starts with `sleep infinity` as a
playground container: exec into it and run whichever app you want.

```bash
docker build -t keploy-demo -f projects/Dockerfile projects/
docker run -it --rm -p 127.0.0.1:5000:5000 keploy-demo
```

Note the Go builder stage pins `golang:1.18` and the Python stage
uses Ubuntu + Python 3.12 — the image is a frozen demo environment,
not a template for production Dockerfiles.

## Run one app without the combined image

Each project directory has its own README with the exact commands;
in short: `go run .` in `goapp/`, `npm install && node server.js` in
`javaScript/`, `pip install -r requirements.txt && python main.py` in
`python/`, and `docker build -f dockerfile-mongo .` in `mongo/`.
