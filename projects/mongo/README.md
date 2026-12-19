# MongoDB Demo Image

A ready-seeded MongoDB image for the demo-projects playgrounds: based
on `mongo:latest`, it creates the `animal_db` database and seeds the
`animal_tb` collection from `init-db.js` (for example Lion/wild and
Cow/domestic documents) on container start.

- Root credentials are baked into `dockerfile-mongo` for demo use
  only (`root` / `pass`) — never reuse them outside a disposable
  demo container.
- Port 27017.

## Run it

```bash
git clone https://github.com/keploy/demo-projects.git && cd demo-projects/projects/mongo
docker build -f dockerfile-mongo -t keploy-demo-mongo .
docker run -d --name keploy-demo-mongo -p 127.0.0.1:27017:27017 keploy-demo-mongo
```

Then apply it under your app with Keploy as usual, for example:

```bash
sudo keploy record -c "<your app command>"
```

This directory contains no application code — only the database
image — so there is nothing to `go run`/`node`/`python` here.
