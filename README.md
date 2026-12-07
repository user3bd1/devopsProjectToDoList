# DevOps To-Do App

A containerised deployment of a to-do application, built as a DevOps project. The stack runs a static front end behind an **Nginx reverse proxy**, a **Node.js API**, and **MySQL** for persistent storage — all orchestrated with **Docker Compose** and routed with Traefik labels.

![Architecture](./architectuur.png)

## Architecture

| Service | Image / build | Role |
| --- | --- | --- |
| `reverse-proxy` | `nginx:1.27` | Serves the front end and proxies `/api` traffic |
| `api` | Built from `./backend` | Node.js API listening on port 3000 |
| `db` | `mysql` | Database with persistent volume and `init.sql` seed |

- The front end calls the API over AJAX on the same host under `/api`.
- The API can run in-memory or against MySQL (`STORAGE=mysql`).
- Services share an external Traefik network; the reverse proxy carries the host routing label.

## Run with Docker Compose

### Prerequisites

- Docker with Docker Compose
- An external Docker network named `traefik` (as defined in `docker-compose.yml`), or adjust the network section for a standalone run

### Steps

```bash
cp .env.example .env   # set MYSQL credentials and database name
docker compose up --build
```

Then open the front end through the reverse proxy (port 80 on the configured host).

### Environment variables

| Variable | Used by | Purpose |
| --- | --- | --- |
| `USER` | api, db | MySQL user |
| `PASS` | api | MySQL password for the API user |
| `DB` | api, db | MySQL database name |

Set MySQL root/user passwords only in your local `.env`. Never commit real passwords — see `.env.example` for the variable names.

## Project structure

```text
backend/          Node.js API
frontend/         Static HTML/CSS/JS front end
default.conf      Nginx server configuration
nginx.conf        Nginx configuration
init.sql          Database initialisation
docker-compose.yml
architectuur.png  Architecture diagram
```

## What this project demonstrates

- Building custom Docker images for front end and back end
- Service networking, volumes and environment-based configuration in Compose
- Reverse-proxy routing so the browser talks to one host
- Database initialisation and persistence across restarts

## Original assignment

The original school assignment brief is preserved in `docs/assignment.md` for reference. This README describes the delivered solution.
