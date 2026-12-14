# Week 06: Async integration: REST and a message queue

FirstFrost's frost check is now a queued job. The API records it, hands it to RabbitMQ and answers `202 Accepted` with the job's address straight away. A separate worker does the check and saves the result, and the page polls until it's done. The code at submission is tagged [`w06-async`](https://github.com/givecoffee/firstfrost/tree/w06-async).

## Design decisions

- **A real broker, not an in-memory list** ([ADR-012](https://github.com/givecoffee/firstfrost/blob/main/docs/adr/0012-queued-frost-checks.md)). RabbitMQ runs in its own container, so restarting the API or the worker loses nothing that was accepted.
- **Durable all the way down.** Quorum queues and persistent messages survive a broker restart, and the API answers 202 only after the broker confirms it has the message. If the broker refuses, the API answers 503 with `Retry-After` instead of losing the job.
- **Acknowledge after the work.** The worker takes one message at a time (prefetch 1) and acks it only after the result is in Postgres, so a worker that dies mid-job leaves the message to be delivered again.
- **Safe to run twice.** A job can only be claimed while it's queued or processing, so a second delivery of a finished job does nothing.
- **Retries with a pause, then a dead-letter queue.** A failing job is retried twice through a queue that waits 5 seconds, then marked failed and dead-lettered. An unreadable message goes straight to the dead-letter queue.
- **Each part gets only its key.** The API can only publish, the worker can only read jobs and send retries, and only the admin user can use the management UI.
- **The gap left open.** Saving the row and publishing aren't one transaction. An outbox table would close it.

## What I verified

On my Windows PC (Git Bash with a UCRT64 prompt, Docker Desktop, the full stack on port 8081, the management UI on 15673):

- A frost check answered 202 in 17 ms with curl and 37 ms in the app, with a `Location` header, then a 200 poll every second while the page stayed usable. The job completed with Basil at risk.
- A burst of eight got eight 202s in 12 to 85 ms, and the management UI showed the queue peak at 6 ready and 1 unacked as the worker took one at a time.
- With the worker stopped, two checks still got 202 and waited as Ready 2, Consumers 0. Both completed when it started again.
- A worker killed mid-job left its message unacked, and the job finished with attempts 2.
- Both waiting jobs survived a RabbitMQ restart.
- With RabbitMQ stopped, healthz still answered and showed it as unavailable, and a new check got 503 with `Retry-After: 30`.
- `sh scripts/mq-qa.sh` passed every check.

My run found one problem, and it's fixed:

- The management UI refused the admin login with "not authorized" until I rebuilt the broker's users file. Most likely a file from an earlier setup kept old password hashes, and `init-secrets.sh` never checked it. It now checks every stored hash and rebuilds a file that doesn't match ([FirstFrost PR #79](https://github.com/givecoffee/firstfrost/pull/79)). The same PR fixes the frost panel's polling, which never slowed down while no worker was running.

The full write-up is in [my flaws and fixes section](https://github.com/givecoffee/firstfrost/blob/main/docs/ai-disclosure/frost-check-queue.md#flaws-hallucinations-and-fixes-i-found).

## Run it

Start the full stack as on [[Setup]], open the management UI, then run the queue checks. They need `curl` and `jq`:

```sh
export GIT_SHA=$(git rev-parse --short HEAD) && export FF_TAG=$GIT_SHA
docker compose build && docker compose up -d --wait
docker compose -f compose.yaml -f compose.dev.yaml up -d --wait rabbitmq   # management UI on 127.0.0.1:15673
sh scripts/mq-qa.sh
docker compose up -d --wait rabbitmq                                       # back to the plain broker
```

If the management UI says "not authorized", run `sh scripts/init-secrets.sh`, then `docker compose -f compose.yaml -f compose.dev.yaml up -d --force-recreate --wait rabbitmq`.

## Links

| | |
| --- | --- |
| Write-up | [week06-async](https://github.com/givecoffee/AD371/tree/main/week06-async) |
| Pages | [Async integration: REST and a message queue](https://givecoffee.github.io/AD371/week06-async/) |
| Decision record | [ADR-012](https://github.com/givecoffee/firstfrost/blob/main/docs/adr/0012-queued-frost-checks.md) |
| QA run sheet | [frost-check-queue](https://github.com/givecoffee/firstfrost/blob/main/docs/qa/frost-check-queue.md) |
| AI disclosure and my review | [frost-check-queue](https://github.com/givecoffee/firstfrost/blob/main/docs/ai-disclosure/frost-check-queue.md) |
| Code at submission | [Tag w06-async](https://github.com/givecoffee/firstfrost/tree/w06-async) |
| FirstFrost pull requests | [#48](https://github.com/givecoffee/firstfrost/pull/48), [#79](https://github.com/givecoffee/firstfrost/pull/79) |
| AD371 pull requests | [#57](https://github.com/givecoffee/AD371/pull/57), [#123](https://github.com/givecoffee/AD371/pull/123) |
| Issues | FirstFrost [#47](https://github.com/givecoffee/firstfrost/issues/47); AD371 [#49](https://github.com/givecoffee/AD371/issues/49) to [#56](https://github.com/givecoffee/AD371/issues/56) |

---

← [[Week 05: Polyglot persistence (SQL and NoSQL)|Week-05]] · [[Home]] · [[Week 07: Caching and auto-scaling|Week-07]] →
