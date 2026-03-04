# Airflow + Traefik + Keycloak + Git-Sync

Apache Airflow stack with:
- `CeleryExecutor` (scheduler, worker, triggerer, dag-processor, and api-server)
- authentication/authorization via Keycloak (`apache-airflow-providers-keycloak`)
- HTTPS publishing through Traefik
- DAG synchronization from a GitHub repository using `git-sync`

## Overview

Main services:
- `airflow-apiserver`
- `airflow-scheduler`
- `airflow-dag-processor`
- `airflow-worker`
- `airflow-triggerer`
- `postgres`
- `redis`
- `git-sync`

Authentication:
- `AIRFLOW__CORE__AUTH_MANAGER=airflow.providers.keycloak.auth_manager.keycloak_auth_manager.KeycloakAuthManager`

Routing:
- public host: `airflow.dattaflow.com`
- Traefik entrypoint: `websecure`
- TLS: enabled

## Project Structure

- `docker-compose.yml`: service definitions
- `Dockerfile`: custom Airflow image build
- `requirements.txt`: extra providers/libraries
- `dags/`: local DAGs and GitHub DAG symlink (`dags/github`)
- `git-sync/`: synchronized repository checkout
- `logs/`: Airflow logs
- `config/`: local configuration
- `.env`: stack environment variables

## Prerequisites

- Docker and Docker Compose installed
- Existing external Traefik Docker network (example: `traefik-net`)
- Existing external internal Docker network for app-to-app communication (example: `internal-net`)
- Keycloak instance reachable at `https://auth.dattaflow.com`
- DNS configured for `airflow.dattaflow.com`

## Configuration

Fill `.env` with:
- domain settings (`AIRFLOW_HOST`, `AIRFLOW_BASE_URL`)
- network settings (`TRAEFIK_NETWORK`, `INTERNAL_NET`)
- Keycloak integration (`AIRFLOW_KEYCLOAK_*`)
- database settings (`POSTGRES_*`)
- GitHub sync settings (`GIT_SYNC_*`)

Important variables:
- `AIRFLOW_BASE_URL=https://airflow.dattaflow.com`
- `INTERNAL_NET=internal-net`
- `AIRFLOW_KEYCLOAK_SERVER_URL=https://auth.dattaflow.com`
- `GIT_SYNC_REPO=https://github.com/<org>/<repo>.git`
- `GIT_SYNC_BRANCH=main`

## Start the Stack

```bash
docker compose up -d
```

Check service status:

```bash
docker compose ps
```

Follow key logs:

```bash
docker compose logs -f airflow-apiserver
docker compose logs -f airflow-dag-processor
docker compose logs -f git-sync
```

## DAG Flow

Local source:
- place DAG files directly in `dags/*.py`

GitHub source:
- `git-sync` syncs into `git-sync/repo/dags`
- `airflow-init` creates symlink: `dags/github -> ../git-sync/repo/dags`
- Airflow reads `/opt/airflow/dags`, so GitHub DAGs show up as:
  - `/opt/airflow/dags/github/<file>.py`

## Keycloak (Summary)

In Keycloak realm `dattaflow`:
- OIDC client: `airflow` (confidential)
- valid redirect URI for Airflow callback:
  - `https://airflow.dattaflow.com/auth/login_callback`
- create default resources/permissions with provider CLI:

```bash
docker compose exec airflow-apiserver \
  airflow keycloak-auth-manager create-all \
  --username <admin-user> \
  --password <admin-pass> \
  --user-realm master \
  --client-id admin-cli
```

Then bind authorization policies/roles to users to avoid `403` responses.

## Troubleshooting

`Invalid parameter: redirect_uri`
- confirm `AIRFLOW_BASE_URL` uses `https://`
- keep `--proxy-headers` on `airflow-apiserver`
- keep Traefik request header `X-Forwarded-Proto=https`

`403 Forbidden` after login
- authentication works, but Keycloak policies are missing on `airflow` client permissions
- verify policy/role association for `Admin`, `ReadOnly`, `User`, and `Op`

GitHub DAG is not visible
- check `docker compose logs -f git-sync`
- validate `GIT_SYNC_USERNAME` and `GIT_SYNC_PASSWORD`
- confirm valid `.py` files exist in `git-sync/repo/dags`
- restart `airflow-dag-processor` and `airflow-scheduler` to force refresh

## Security

- do not commit `.env` with secrets
- use least-privilege GitHub tokens (read-only content access)
- if any token was exposed, revoke it and create a new one immediately
