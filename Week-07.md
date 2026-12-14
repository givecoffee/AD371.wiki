# Week 07: Caching and auto-scaling

Each FirstFrost garden now shows a seven-night forecast. Forecasts are cached in Valkey with cache-aside, shared by every API replica, and an autoscaler adds API replicas when CPU climbs and removes them after a cool-down. The code at submission is tagged [`w07-cache-scale`](https://github.com/givecoffee/firstfrost/tree/w07-cache-scale).

## Design decisions

- **One shared cache, outside the replicas** ([ADR-013](https://github.com/givecoffee/firstfrost/blob/main/docs/adr/0013-forecast-cache-and-autoscaling.md)). Every replica reads and writes the same Valkey, so they never disagree and a new replica doesn't start cold.
- **A key per area, not per garden.** `forecast:v1:{lat}:{lon}`, rounded to 0.1°, so nearby gardens share one entry and no exact address is stored.
- **Every entry expires.** 15 minutes plus up to 10% random jitter, so entries don't all expire at once.
- **The cache can fail without the page failing.** If Valkey is down the API goes straight to the source and answers `X-Cache: BYPASS`.
- **Least privilege.** The API's Valkey user can only touch `forecast:*` keys, and the API can reach only Open-Meteo through an egress proxy.
- **Scaling on a reservation.** Each replica reserves 0.5 CPU, and the autoscaler uses the Kubernetes HPA formula against it: target 50%, 2 to 6 replicas, at most double per step, and a 60-second window before scaling down.
- **The gap left open.** One Valkey. If it dies the app is slower, not broken; a replica with Sentinel would close it.

## What I verified

On my Windows PC (Git Bash with a UCRT64 prompt, Docker Desktop, the full stack on port 8081, Open-Meteo as the source):

- The forecast card named Open-Meteo, and the egress proxy logged `TCP_TUNNEL/200 CONNECT api.open-meteo.com:443`.
- A miss took 163 ms, 151 ms of it Open-Meteo. Hits took 7.5 to 9.1 ms, with Valkey answering in under half a millisecond.
- `SCAN` found one key, `forecast:v1:45.5:-122.7`, and its TTL counted down from about 942 seconds.
- `FLUSHALL` as the API's user was refused with `NOPERM`.
- Under 40 k6 users the average CPU reached 103% of the reservation. The autoscaler went to 4, then 6, all ready 25 seconds after the first scale-up, held through the window, and went back to 2. The API's log had 0 errors.
- With Valkey stopped the forecast answered `X-Cache: BYPASS` in 169 ms, and healthz showed Valkey as unavailable with everything else ok.
- Every forecast request in DevTools was a 200. `sh scripts/cache-qa.sh` and `sh scripts/scale-qa.sh` passed every check.

My run found five problems:

- The card said "Simulated forecast": my `.env`, made from `.env.example`, chose the simulated source and won over `compose.yaml`'s default. Fixed: the real source is now the default ([FirstFrost PR #80](https://github.com/givecoffee/firstfrost/pull/80)).
- The proxy's log line appears only when the connection closes. The QA walkthrough now says to wait.
- Scale-down sometimes steps 6, 3, 2. That's the window working as designed; the walkthrough now says so.
- An idle replica's health check briefly reads as about 27% of a core. Not fixed yet; averaging two readings would smooth it.
- `scale-qa.sh` printed nothing for three minutes. It now says what it's doing (PR #80).

The full write-up is in [my flaws and fixes section](https://github.com/givecoffee/firstfrost/blob/main/docs/ai-disclosure/forecast-cache-and-autoscaling.md#flaws-hallucinations-and-fixes-i-found).

## Run it

Start the full stack as on [[Setup]]. Check that `.env` picks the real source, then run the checks. They need `curl` and `jq`:

```sh
export GIT_SHA=$(git rev-parse --short HEAD)
export FF_TAG=$GIT_SHA APP_ORIGIN=http://localhost:8081 COOKIE_SECURE=true
grep '^FORECAST_SOURCE' .env          # open-meteo
docker compose build && docker compose up -d --wait --wait-timeout 180
sh scripts/cache-qa.sh
sh scripts/scale-qa.sh                # about 4 minutes
```

To watch it scale by hand, run `pnpm autoscale` in a second window with the same exports, then `sh scripts/spike.sh` in the first.

## Links

| | |
| --- | --- |
| Write-up | [week07-caching](https://github.com/givecoffee/AD371/tree/main/week07-caching) |
| Pages | [Caching and auto-scaling](https://givecoffee.github.io/AD371/week07-caching/) |
| Decision record | [ADR-013](https://github.com/givecoffee/firstfrost/blob/main/docs/adr/0013-forecast-cache-and-autoscaling.md) |
| QA run sheet | [forecast-cache-and-autoscaling](https://github.com/givecoffee/firstfrost/blob/main/docs/qa/forecast-cache-and-autoscaling.md) |
| AI disclosure and my review | [forecast-cache-and-autoscaling](https://github.com/givecoffee/firstfrost/blob/main/docs/ai-disclosure/forecast-cache-and-autoscaling.md) |
| Code at submission | [Tag w07-cache-scale](https://github.com/givecoffee/firstfrost/tree/w07-cache-scale) |
| FirstFrost pull requests | [#50](https://github.com/givecoffee/firstfrost/pull/50), [#80](https://github.com/givecoffee/firstfrost/pull/80) |
| AD371 pull requests | [#66](https://github.com/givecoffee/AD371/pull/66), [#124](https://github.com/givecoffee/AD371/pull/124) |
| Issues | FirstFrost [#49](https://github.com/givecoffee/firstfrost/issues/49); AD371 [#58](https://github.com/givecoffee/AD371/issues/58) to [#65](https://github.com/givecoffee/AD371/issues/65) |

---

← [[Week 06: Async integration: REST and a message queue|Week-06]] · [[Home]] · [[Week 08: Telemetry, observability and alerting|Week-08]] →
