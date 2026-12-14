# Setup

FirstFrost runs as one Docker Compose stack. You need Docker 28 or newer, and Node 26 with pnpm for the tooling.

```sh
git clone https://github.com/givecoffee/firstfrost.git && cd firstfrost
pnpm install
sh scripts/init-secrets.sh            # writes local passwords to secrets/, never committed
export FF_TAG=1.0.0 GIT_SHA=$(git rev-parse --short HEAD)
export APP_ORIGIN=http://localhost:8081 COOKIE_SECURE=true
docker compose build
docker compose up -d --wait
```

Open **http://localhost:8081**.

| Task | Command |
| --- | --- |
| Format, lint, type check and unit tests | `pnpm check` |
| More API replicas | `docker compose up -d --scale api=3 --wait` |
| Add Prometheus, Alertmanager and Grafana | `docker compose --profile observability up -d --wait` |
| Stop | `docker compose down` (add `-v` to delete the data too) |

For development without containers (Vite on port 5173), follow the local development steps in the [FirstFrost README](https://github.com/givecoffee/firstfrost#readme).

Week 01 and Week 09 run from the AD371 repo instead; their pages have the steps.

Back to [[Home]].
