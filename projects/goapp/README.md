# Go Animals API (Gin)

The Go variant of the demo-projects playground apps: a two-route Gin
server (port 5000) with an OpenAPI schema (`schema.json`, "Animal API").

| Route | Response |
|---|---|
| `GET /` | `Welcome to the world of animals.` (plain text) |
| `GET /animals` | `{"animals": {"animals": "apple"}}` |

## Run it

```bash
git clone https://github.com/keploy/demo-projects.git && cd demo-projects/projects/goapp
go mod download
go run .
# in another terminal:
curl http://localhost:5000/animals
```

## Record and replay with Keploy

```bash
sudo keploy record -c "go run ."
curl http://localhost:5000/animals   # in another terminal, while recording
# Ctrl+C in the recording terminal to stop recording, then:
sudo keploy test -c "go run ." --delay 10
```

There are no external dependencies to mock; this app is the
zero-dependency first-run demo.
