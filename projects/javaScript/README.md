# JavaScript Animals API (Express + Keploy SDK)

The Node.js variant of the demo-projects playground apps: an Express
server (port 5000) wired with the Keploy SDK's dedup middleware
(`@keploy/sdk/dist/v2/dedup/middleware.js`), plus an OpenAPI
`schema.json` ("Animal API").

| Route | Response |
|---|---|
| `GET /` | `Welcome to the world of animals.` |
| `GET /animals` | `{"animals": "tiger"}` |

## Run it

```bash
git clone https://github.com/keploy/demo-projects.git && cd demo-projects/projects/javaScript
npm install
node server.js
# in another terminal:
curl http://localhost:5000/animals
```

## Record and replay with Keploy

```bash
sudo keploy record -c "node server.js"
curl http://localhost:5000/animals   # in another terminal, while recording
# Ctrl+C in the recording terminal to stop recording, then:
sudo keploy test -c "node server.js" --delay 10
```

The SDK middleware is what this variant demonstrates: responses are
deduplicated by the SDK before they reach Keploy's recording.
