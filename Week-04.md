# Week 04: Containerization and orchestration

FirstFrost ships as production images. The API and worker run on an image with nothing but Node in it, every service has CPU and memory limits, crashed containers restart on their own, and a rolling update never sends traffic to a broken build. The code at submission is tagged [`w04-containers`](https://github.com/givecoffee/firstfrost/tree/w04-containers).

## Design decisions

- **Compose, not Kubernetes** ([ADR-010](https://github.com/givecoffee/firstfrost/blob/main/docs/adr/0010-production-images-and-compose.md)). One server, a handful of services and no need for a cluster, so Docker Compose covers limits, health checks, restarts and scaling without a control plane to run.
- **Nothing but Node in the API image.** The runtime stage starts `FROM scratch` and copies in only the `node` binary, the four libraries it needs and the app. There is no shell, npm or package manager, so `docker exec <api> sh` fails. It runs as user 1000.
- **One edge container.** The web image is Caddy with the built app inside. It serves the single-page app, load-balances `/api/*` as in Week 03, and sends a strict CSP. Hashed assets are cached for a year as `immutable`.
- **Secrets stay out of the build.** `.dockerignore` keeps `.env`, `secrets/`, every `node_modules` and `dist`, and curl cookie jars out of what Docker sees.
- **Pinned and traceable.** Every base image is pinned by digest, and images are tagged with the git commit, so a rollback names exactly which build to run.
- **Limits and self-healing.** Every service has CPU, memory and process limits and `restart: unless-stopped`, and everything but Postgres runs on a read-only filesystem.
- **Rolling updates.** `scripts/rolling-update.sh` starts new API replicas, waits until they're healthy, then removes the old ones. A build that never gets healthy is removed while the old replicas keep serving.

## What I verified

On my Windows PC (Git Bash on MSYS2 UCRT64, Docker Desktop with Engine 29.10.1), against main:

- With `.dockerignore`, the build context was 220 kB with no secrets. Without it, 180 MB went to Docker, including `.env` and every database password file.
- The images unpack to 192 MB (API), 59 MB (web) and 165 MB (worker). `docker exec` into the API found no `sh` and no `npm`, and `docker top` showed the API as user 1000 and the load balancer as 65534.
- `/api/healthz` reported the replica's name and its uptime, hashed assets came back `public, max-age=31536000, immutable`, and the Console showed no issues.
- A crashed replica restarted on its own and was healthy again in 5 seconds. During `docker kill`, 60 of 60 requests answered 200.
- A rollback to the previous commit and a roll forward again, with a request loop running the whole time, had no failed request.
- `sh scripts/container-qa.sh` passed every check.

My run found three problems. Two are fixed:

- The image size check read a number that means different things on Docker Desktop and in CI (267 MB against 60 MB for the same image). It now measures the unpacked filesystem ([FirstFrost PR #73](https://github.com/givecoffee/firstfrost/pull/73)).
- A curl cookie jar from the Week 02 login steps was in the build context ([PR #74](https://github.com/givecoffee/firstfrost/pull/74)).
- The egress proxy has no health check, though `docker compose up --wait` prints "Healthy" for it. Not fixed yet.

The AI's claim that the API image is smaller than `node:26-alpine` was also wrong: 192 MB against 182 MB unpacked. Most of it is the `node` binary itself (146 MB). The full write-up is in [my flaws and fixes section](https://github.com/givecoffee/firstfrost/blob/main/docs/ai-disclosure/production-images.md#flaws-hallucinations-and-fixes-i-found).

## Run it

Start the stack as on [[Setup]], then build images tagged with the current commit and run the checks:

```sh
export GIT_SHA=$(git rev-parse --short HEAD) && export FF_TAG=$GIT_SHA
docker compose build && docker compose up -d --wait
sh scripts/container-qa.sh
```

To roll the API to another build, name its commit every time, because the script uses whatever `FF_TAG` the terminal holds:

```sh
FF_TAG=<commit> sh scripts/rolling-update.sh
```

Afterwards, `docker builder prune -f` clears the build cache, which can hold a copy of local secrets from a build without `.dockerignore`.

## Links

| | |
| --- | --- |
| Write-up | [week04-containers](https://github.com/givecoffee/AD371/tree/main/week04-containers) |
| Pages | [Containerization and orchestration](https://givecoffee.github.io/AD371/week04-containers/) |
| Decision record | [ADR-010](https://github.com/givecoffee/firstfrost/blob/main/docs/adr/0010-production-images-and-compose.md) |
| QA run sheet | [production-images](https://github.com/givecoffee/firstfrost/blob/main/docs/qa/production-images.md) |
| AI disclosure and my review | [production-images](https://github.com/givecoffee/firstfrost/blob/main/docs/ai-disclosure/production-images.md) |
| Code at submission | [Tag w04-containers](https://github.com/givecoffee/firstfrost/tree/w04-containers) |
| FirstFrost pull requests | [#43](https://github.com/givecoffee/firstfrost/pull/43), [#72](https://github.com/givecoffee/firstfrost/pull/72), [#73](https://github.com/givecoffee/firstfrost/pull/73), [#74](https://github.com/givecoffee/firstfrost/pull/74) |
| AD371 pull requests | [#39](https://github.com/givecoffee/AD371/pull/39), [#121](https://github.com/givecoffee/AD371/pull/121) |
| Issues | FirstFrost [#42](https://github.com/givecoffee/firstfrost/issues/42); AD371 [#31](https://github.com/givecoffee/AD371/issues/31) to [#38](https://github.com/givecoffee/AD371/issues/38) |

---

← [[Week 03: Multi-subnet network and load balancer|Week-03]] · [[Home]] · [[Week 05: Polyglot persistence (SQL and NoSQL)|Week-05]] →
