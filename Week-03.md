# Week 03: Multi-subnet network and load balancer

FirstFrost stops being a single container. A Caddy load balancer is the only way in, API replicas sit on private networks with no published ports, and the database sits on a data network with no route to the internet. The code at submission is tagged [`w03-network`](https://github.com/givecoffee/firstfrost/tree/w03-network).

## Design decisions

- **Three network tiers** ([ADR-009](https://github.com/givecoffee/firstfrost/blob/main/docs/adr/0009-network-segmentation-and-load-balancer.md)). `edge` (172.31.10.0/24) holds only the load balancer. `app` (172.31.20.0/24) holds the load balancer and the API replicas. `data` (172.31.30.0/24) holds the replicas and Postgres. The load balancer is the only container on both a public and a private network, and it can't reach the database.
- **Private means unreachable.** `app` and `data` are `internal`, so they have no route to the internet, and they use Docker's isolated gateway mode, so the server itself can't reach a container by its address.
- **Discovery by name, not address.** Caddy asks Docker's DNS for `api` every 2 seconds, so adding a replica needs no config change.
- **Failover.** A 1-second dial timeout, retries for up to 5 seconds, and passive health that benches a replica after one failure.
- **Which replica answered.** Every API response carries `X-Instance`, and `/api/healthz` includes `instance`.

## What I verified

On my Windows PC (Git Bash on MSYS2 UCRT64, Docker Desktop with Engine 29.10.1), against main:

- 10 requests alternated between two replicas. With `API_REPLICAS=3`, 9 requests split 3/3/3 with no change to the Caddyfile.
- With requests running, I stopped a replica: 40 of 40 answered 200, and it rejoined after a restart.
- `docker port` showed no published ports on a replica. A replica's address timed out from my shell and from inside Docker's VM, and the name `api` doesn't resolve on the public network.
- `/lb/healthz` and `/api/healthz` both returned 200, and the browser Console was clean.
- `sh scripts/lb-qa.sh` printed "All checks passed."

My run found three problems, all fixed:

- The round-robin check expected strict turns. Docker's DNS shuffles the replica order, so an occasional back-to-back repeat is normal while the totals stay even ([FirstFrost PR #68](https://github.com/givecoffee/firstfrost/pull/68)).
- The isolation checks failed on my PC because Apache holds port 8080, and a curl from my shell proves little on Docker Desktop, where containers run in a VM ([PR #66](https://github.com/givecoffee/firstfrost/pull/66)).
- The Console showed a CSP error from zod testing eval ([PR #67](https://github.com/givecoffee/firstfrost/pull/67)). firstfrost.app now runs the fix as 1.0.1.

The full write-up is in [my flaws and fixes section](https://github.com/givecoffee/firstfrost/blob/main/docs/ai-disclosure/network-and-load-balancer.md#flaws-hallucinations-and-fixes-i-found).

## Run it

Start the stack as on [[Setup]], then:

```sh
sh scripts/lb-qa.sh
```

If another program uses port 8080 on your computer (Apache, for example), the script still passes, as long as that program's answer has no `X-Instance` header.

## Links

| | |
| --- | --- |
| Write-up | [week03-network-lb](https://github.com/givecoffee/AD371/tree/main/week03-network-lb) |
| Pages | [Multi-subnet network and load balancer](https://givecoffee.github.io/AD371/week03-network-lb/) |
| Decision record | [ADR-009](https://github.com/givecoffee/firstfrost/blob/main/docs/adr/0009-network-segmentation-and-load-balancer.md) |
| QA run sheet | [network-and-load-balancer](https://github.com/givecoffee/firstfrost/blob/main/docs/qa/network-and-load-balancer.md) |
| AI disclosure and my review | [network-and-load-balancer](https://github.com/givecoffee/firstfrost/blob/main/docs/ai-disclosure/network-and-load-balancer.md) |
| Code at submission | [Tag w03-network](https://github.com/givecoffee/firstfrost/tree/w03-network) |
| FirstFrost pull requests | [#41](https://github.com/givecoffee/firstfrost/pull/41), [#66](https://github.com/givecoffee/firstfrost/pull/66), [#67](https://github.com/givecoffee/firstfrost/pull/67), [#68](https://github.com/givecoffee/firstfrost/pull/68), [#69](https://github.com/givecoffee/firstfrost/pull/69), [#70](https://github.com/givecoffee/firstfrost/pull/70), [#71](https://github.com/givecoffee/firstfrost/pull/71) |
| AD371 pull requests | [#30](https://github.com/givecoffee/AD371/pull/30), [#119](https://github.com/givecoffee/AD371/pull/119), [#120](https://github.com/givecoffee/AD371/pull/120) |
| Issues | FirstFrost [#40](https://github.com/givecoffee/firstfrost/issues/40); AD371 [#22](https://github.com/givecoffee/AD371/issues/22) to [#29](https://github.com/givecoffee/AD371/issues/29) |

---

← [[Week 02: Authentication and RBAC|Week-02]] · [[Home]] · [[Week 04: Containerization and orchestration|Week-04]] →
