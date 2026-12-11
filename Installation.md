# Installation

## Build from source

Clone [the repository](https://github.com/ahmershahdev/archivell), open its directory, and run:

```sh
docker compose up --build -d --wait --wait-timeout 600
```

Use [the workspace](http://localhost:8080/workspace/) or check [API health](http://localhost:8080/api/health). Initial ClamAV signature setup can take several minutes. See the [README demo accounts](https://github.com/ahmershahdev/archivell#quick-start) for local evaluation.

## Use a release

Choose a tagged version on [GitHub Releases](https://github.com/ahmershahdev/archivell/releases). Follow its install commands to pull the matching API, processor, and web images or import the Docker archives. Compose also starts PostgreSQL and ClamAV.

## Run a real installation

Copy `.env.example` to `.env`. Set `DMS_DEMO=false`, configure a unique database password, a random signing key of at least 32 bytes, and an initial administrator password for a fresh database. The default port binds to loopback. Terminate HTTPS on a configured reverse proxy and set `ARCHIVELL_SITE_URL` before building for public discovery metadata.

`docker compose down` stops services and retains the database and signature volumes. Back up PostgreSQL before upgrading. The API reference is available under [API docs](http://localhost:8080/api-docs/).

<p align="center"><img src="https://raw.githubusercontent.com/ahmershahdev/archivell/main/docs/screenshots/mobile.png" alt="Archivell workspace on a phone" width="300"></p>
