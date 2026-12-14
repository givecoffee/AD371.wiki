# Week 09: FinOps cost modeling

A cost model and live calculator for a three-tier web app on AWS. Every unit price comes from the AWS Price List; five optimizations halve the monthly bill without giving up Multi-AZ or spare capacity.

## Links

| | |
| --- | --- |
| Write-up | [week09-finops](https://github.com/givecoffee/AD371/tree/main/week09-finops) |
| Pages | [FinOps cost modeling](https://givecoffee.github.io/AD371/week09-finops/) |
| Live calculator | [Open](https://givecoffee.github.io/AD371/week09-finops/calculator/) |
| Optimization strategy, QA and AI disclosure | [Open](https://github.com/givecoffee/AD371/tree/main/week09-finops#readme) |
| Pull requests | [AD371 PR #87](https://github.com/givecoffee/AD371/pull/87) (calculator), [AD371 PR #128](https://github.com/givecoffee/AD371/pull/128) (pricing audit and prompts) |

## Run it

The calculator is a static site in the AD371 repo. It needs Node 22.12 or newer and pnpm.

```sh
cd week09-finops
pnpm install --frozen-lockfile
pnpm dev     # http://localhost:5173
pnpm test
```

## Documentation changed

Added the `week09-finops` README with the bill of materials, optimization strategy table, price sources and QA summary, a CI workflow for the calculator, and a Pages build step that deploys it. PR #128 added my pricing audit (five line items checked in the AWS Pricing Calculator, all five matching), the build and review prompts, and removed the video button from the Pages write-up.

---

← [[Week 08: Telemetry, observability and alerting|Week-08]] · [[Home]] · [[Week 10: Strangler Fig migration|Week-10]] →
