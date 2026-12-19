# Python Animals API (Flask)

The Python variant of the demo-projects playground apps: a two-route
Flask server (port 5000) with an OpenAPI `schema.json` ("Animal API").

| Route | Response |
|---|---|
| `GET /` | `Welcome to the world of animals.` (plain text) |
| `GET /animals` | `{"animals": [{"id": "animals"}]}` |

## Run it

```bash
git clone https://github.com/keploy/demo-projects.git && cd demo-projects/projects/python
pip install -r requirements.txt
python main.py
# in another terminal:
curl http://localhost:5000/animals
```

## Record and replay with Keploy

```bash
sudo keploy record -c "python main.py"
curl http://localhost:5000/animals   # in another terminal, while recording
# Ctrl+C in the recording terminal to stop recording, then:
sudo keploy test -c "python main.py" --delay 10
```

No external dependencies — this is the zero-dependency first-run demo
for Python.
