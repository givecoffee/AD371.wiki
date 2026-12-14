# Week 08: Telemetry, observability and alerting

Every FirstFrost service now logs one JSON object per line with a request id, every API replica serves Prometheus metrics on a private port, three alerts watch what users would feel (errors, slow answers, a down API), and Grafana shows it on one dashboard. The code at submission is tagged [`w08-observability`](https://github.com/givecoffee/firstfrost/tree/w08-observability).

## Design decisions

- **One JSON line per request** ([ADR-014](https://github.com/givecoffee/firstfrost/blob/main/docs/adr/0014-logs-metrics-and-alerts.md)). Time in ISO UTC, the level as a word, service, request id, replica, method, route, status code and duration. A 5xx logs at error, and the error gets its own line with its type and a stack into the source.
- **A request id from the first hop.** A valid `X-Request-Id` from the caller is kept; anything else gets a new UUID. It goes back in the response header, so one id finds every line of a request.
- **Metrics on a private port.** Each replica serves `/metrics` on port 9464, which the load balancer never routes, so `/api/metrics` is a 404 from outside. Prometheus finds every replica by DNS.
- **Bounded labels.** The `route` label is the route template (`/api/gardens/:id`), never the real path, so a new garden never adds a series.
- **A histogram, not an average.** Request duration has fixed buckets with one at 500 ms, the latency target, and percentiles come from the buckets.
- **Alerts on symptoms only.** Over 5% errors for a minute, a p95 over 500 ms for two minutes, or no replica answering for a minute. The ratio alerts need more than 0.2 requests a second, and while the API is down Alertmanager holds back the other two. Nothing fires on CPU or memory.
- **Health checks aren't traffic.** They're left out of the alerts, and a passing one logs at debug so it doesn't crowd the log.

## What I verified

On my Windows PC (Git Bash with a UCRT64 prompt, Docker Desktop, the full stack with the observability profile, two API replicas on port 8081):

- Every request was one JSON line with time, level, service, request id, replica, method, route, status code and duration.
- A failing request gave the visitor only `{"error":"Something went wrong."}`. Its log line was at error with status 500, and the error's own line had `InjectedFailure` and a stack at `src/diag/routes.ts:46`, under the same request id.
- A request sent with `X-Request-Id: demo-123` got the same id back and on both of its log lines.
- The 800 ms route answered in 0.805 to 0.807 seconds.
- The metrics had HELP and TYPE lines for the counter, the histogram and the in-flight gauge, counted by route template and status. `/api/metrics` was a 404 through the load balancer.
- Every Grafana panel rendered, with 2 replicas answering.
- An error flood of about 37% at 1.4 requests a second took `ApiHighErrorRate` to firing about a minute and a half after it started. Alertmanager showed it with severity page, and it went back to inactive within about a minute of the errors stopping.
- `sh scripts/obs-qa.sh` passed every check, including the latency alert, `ApiDown` firing and clearing, Grafana's login, and the network checks.

My run found four problems:

- Each replica's own health check wrote a request line every 15 seconds, so a quiet log was mostly health checks. Fixed: a passing health check logs at debug ([FirstFrost PR #81](https://github.com/givecoffee/firstfrost/pull/81)).
- The QA walkthrough's setup was out of date: it put the app on the simulated forecast and printed the Grafana password. Fixed in PR #81.
- One replica's histogram looked empty, because the load balancer sent every slow request to the other replica. The walkthrough now checks both.
- Three slow requests on an idle app turned the dashboard's p95 tile red at 889.5 ms while the latency alert stayed quiet. That's the traffic floor working; not changed.

The full write-up is in [my flaws and fixes section](https://github.com/givecoffee/firstfrost/blob/main/docs/ai-disclosure/logs-metrics-and-alerts.md#flaws-hallucinations-and-fixes-i-found).

## Run it

Start the full stack as on [[Setup]], with the observability profile and the test routes, then run the checks. They need `curl` and `jq`:

```sh
export GIT_SHA=$(git rev-parse --short HEAD)
export FF_TAG=$GIT_SHA APP_ORIGIN=http://localhost:8081 COOKIE_SECURE=true DIAG_ROUTES=true
docker compose build
docker compose --profile observability up -d --wait --wait-timeout 300
sh scripts/obs-qa.sh                  # about 7 minutes; stops the API for 2 of them
```

Prometheus is on http://127.0.0.1:9090, Alertmanager on :9093 and Grafana on :3000, all on the local machine only. The Grafana password is in `secrets/grafana_admin_password`. Leave `DIAG_ROUTES` off anywhere real people use the app.

## Links

| | |
| --- | --- |
| Write-up | [week08-observability](https://github.com/givecoffee/AD371/tree/main/week08-observability) |
| Pages | [Telemetry, observability and alerting](https://givecoffee.github.io/AD371/week08-observability/) |
| Screenshots from my run | [Week 08 README](https://github.com/givecoffee/AD371/tree/main/week08-observability#screenshots-from-my-run) |
| Decision record | [ADR-014](https://github.com/givecoffee/firstfrost/blob/main/docs/adr/0014-logs-metrics-and-alerts.md) |
| Alert runbook | [api-alerts](https://github.com/givecoffee/firstfrost/blob/main/docs/runbooks/api-alerts.md) |
| QA run sheet | [logs-metrics-and-alerts](https://github.com/givecoffee/firstfrost/blob/main/docs/qa/logs-metrics-and-alerts.md) |
| AI disclosure and my review | [logs-metrics-and-alerts](https://github.com/givecoffee/firstfrost/blob/main/docs/ai-disclosure/logs-metrics-and-alerts.md) |
| Code at submission | [Tag w08-observability](https://github.com/givecoffee/firstfrost/tree/w08-observability) |
| FirstFrost pull requests | [#52](https://github.com/givecoffee/firstfrost/pull/52), [#81](https://github.com/givecoffee/firstfrost/pull/81) |
| AD371 pull requests | [#75](https://github.com/givecoffee/AD371/pull/75), [#125](https://github.com/givecoffee/AD371/pull/125), [#126](https://github.com/givecoffee/AD371/pull/126) |
| Issues | FirstFrost [#51](https://github.com/givecoffee/firstfrost/issues/51); AD371 [#67](https://github.com/givecoffee/AD371/issues/67) to [#74](https://github.com/givecoffee/AD371/issues/74) |

---

← [[Week 07: Caching and auto-scaling|Week-07]] · [[Home]] · [[Week 09: FinOps cost modeling|Week-09]] →
