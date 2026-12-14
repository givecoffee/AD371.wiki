# Week 10: Strangler Fig migration

A farm stand's monolith (users, orders and inventory in one Node process and one database) with inventory moved out into its own service and database. One Caddy gateway owns the address, a transactional outbox and sync worker keep stock in step, and the inventory route cuts over with a graceful reload while traffic keeps flowing.

## Links

| | |
| --- | --- |
| Write-up | [week10-modernization](https://github.com/givecoffee/AD371/tree/main/week10-modernization) |
| Pages | [Strangler Fig migration](https://givecoffee.github.io/AD371/week10-modernization/) |
| Roadmap, tools evaluated, QA and AI disclosure | [Open](https://github.com/givecoffee/AD371/tree/main/week10-modernization#readme) |
| Pull requests | [AD371 PR #98](https://github.com/givecoffee/AD371/pull/98), [AD371 PR #99](https://github.com/givecoffee/AD371/pull/99), [AD371 PR #127](https://github.com/givecoffee/AD371/pull/127) |

There's no hosted demo: the topology runs locally with Docker Compose.

## Run it

Needs Docker with Compose v2.

```sh
cd week10-modernization
sh scripts/init-secrets.sh          # once; writes secrets/, which git ignores
# port 8080 taken? export GATEWAY_PORT=8095 GATEWAY=http://127.0.0.1:8095
docker compose up -d --build --wait # dashboard at http://127.0.0.1:8080
sh scripts/cutover.sh modern        # move /api/inventory to the new service
sh scripts/cutover.sh legacy        # and back
sh scripts/strangler-qa.sh          # the 21 automated checks
docker compose down -v
```

## Documentation changed

Added the `week10-modernization` README with the architecture, migration roadmap, data sync design, tools evaluated, API, QA summary and decision log, a CI workflow that runs the QA script against the full stack, and the Week 10 Pages write-up. PR #127 added my AI audit against the brief's four checklist points, the build and review prompts, and the port override.

---

← [[Week 09: FinOps cost modeling|Week-09]] · [[Home]]
