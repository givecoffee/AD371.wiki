# Week 02: Authentication and RBAC

FirstFrost gets accounts: Argon2id password hashes, server-side sessions stored in Postgres, and User and Admin roles enforced by the API. The code at submission is tagged [`w02-auth`](https://github.com/givecoffee/firstfrost/tree/w02-auth), and the app runs live at [firstfrost.app](https://firstfrost.app).

## Design decisions

- **Sessions, not JWTs** ([ADR-005](https://github.com/givecoffee/firstfrost/blob/main/docs/adr/0005-own-server-side-sessions.md)). A session is a row in Postgres, so revoking it or changing a role takes effect at once. The browser holds only a random 32-byte token, and the database stores only its SHA-256.
- **Argon2id at the OWASP baseline.** 19 MiB of memory, 2 passes, 1 lane, and a random salt in every hash.
- **A cookie the page can't read.** `__Host-ff_session` is HttpOnly, Secure and SameSite=Lax.
- **Least privilege in the database.** The API's database role can't change `users.role`. Promoting an account goes through the migrator role (`pnpm admin:promote`).
- **Accepted risk:** signup says when an email is already registered, until FirstFrost can send email ([ADR-008](https://github.com/givecoffee/firstfrost/blob/main/docs/adr/0008-signup-reveals-existing-email.md)).

## Order of checks on every API request

1. **JSON only for writes.** Any write that isn't `application/json` gets **415**. A browser can't send cross-site JSON without a CORS preflight, and the API answers none.
2. **Same-site writes only.** A write whose `Origin` isn't the app, or that the browser marks `cross-site`, gets **403**.
3. **Load the session.** The cookie's token is looked up together with its user in one query, so the role is read fresh on every request. An expired or revoked session clears the cookie.
4. **Signed in?** A route that needs an account answers **401** with no valid session.
5. **Allowed?** `/api/admin/*` needs the Admin role, or it answers **403**.

Login also answers a wrong password and an unknown email with the same 401, and both sign-up and login are rate-limited per IP.

## Roles

| Role  | Can do                                         |
| ----- | ---------------------------------------------- |
| User  | Their own account and data                     |
| Admin | Everything a User can, plus `/api/admin/users` |

Every account starts as a User. Promoting or demoting is a command on the server, never an API call.

## What I verified

On my Windows PC (Git Bash on MSYS2 UCRT64, Docker Desktop), against main:

- A User gets 403 on `/api/admin/users`, 200 after `pnpm admin:promote`, and 403 on the very next request after `--demote`.
- No cookie gets 401, and a forged session cookie gets 401.
- A login from another site's `Origin` gets 403, and a form-encoded login gets 415.
- Typing `' OR '1'='1' --` as the login email gets a clean error and no login. The input fails email validation first, and every query sends its values as bound parameters, so it could never become SQL.
- `pnpm test` passes 159 of 159.

On the live site: the session cookie is `__Host-ff_session` with HttpOnly, Secure and SameSite=Lax, and the debug route returns 404.

My run found two bugs, both fixed in [FirstFrost PR #63](https://github.com/givecoffee/firstfrost/pull/63): Windows line endings in the secrets files broke the database password, and a worker test ran overlapping queries on one connection. The full write-up is in [my flaws and fixes section](https://github.com/givecoffee/firstfrost/blob/main/docs/ai-disclosure/accounts-and-roles.md).

## Deployment

FirstFrost main runs on my own server behind a Cloudflare Tunnel, so the server opens no web ports. The databases are backed up every night, with 14 days kept.

## Run it

Start the stack as on [[Setup]], then register an account at http://localhost:8081. For the dev setup (`pnpm dev`), follow the [FirstFrost README](https://github.com/givecoffee/firstfrost#readme). It starts Postgres, MongoDB, RabbitMQ and Valkey before `pnpm migrate`.

If port 8080 is taken on your computer, setting `PORT` moves the API but not yet the web dev proxy ([FirstFrost #65](https://github.com/givecoffee/firstfrost/issues/65)).

## Links

| | |
| --- | --- |
| Write-up | [week02-auth-rbac](https://github.com/givecoffee/AD371/tree/main/week02-auth-rbac) |
| Pages | [Authentication and RBAC](https://givecoffee.github.io/AD371/week02-auth-rbac/) |
| QA run sheet | [accounts-and-roles](https://github.com/givecoffee/firstfrost/blob/main/docs/qa/accounts-and-roles.md) |
| AI disclosure and my review | [accounts-and-roles](https://github.com/givecoffee/firstfrost/blob/main/docs/ai-disclosure/accounts-and-roles.md) |
| Code at submission | [Tag w02-auth](https://github.com/givecoffee/firstfrost/tree/w02-auth) |
| FirstFrost pull requests | [#31](https://github.com/givecoffee/firstfrost/pull/31), [#32](https://github.com/givecoffee/firstfrost/pull/32), [#38](https://github.com/givecoffee/firstfrost/pull/38), [#39](https://github.com/givecoffee/firstfrost/pull/39), [#63](https://github.com/givecoffee/firstfrost/pull/63), [#64](https://github.com/givecoffee/firstfrost/pull/64), [#71](https://github.com/givecoffee/firstfrost/pull/71) |
| AD371 pull requests | [#21](https://github.com/givecoffee/AD371/pull/21), [#117](https://github.com/givecoffee/AD371/pull/117), [#118](https://github.com/givecoffee/AD371/pull/118), [#120](https://github.com/givecoffee/AD371/pull/120) |
| Issues | FirstFrost [#13](https://github.com/givecoffee/firstfrost/issues/13), [#34](https://github.com/givecoffee/firstfrost/issues/34) to [#37](https://github.com/givecoffee/firstfrost/issues/37), [#65](https://github.com/givecoffee/firstfrost/issues/65); AD371 [#13](https://github.com/givecoffee/AD371/issues/13) to [#20](https://github.com/givecoffee/AD371/issues/20) |

---

← [[Week 01: FarmBot teardown and rootzone prototype|Week-01]] · [[Home]] · [[Week 03: Multi-subnet network and load balancer|Week-03]] →
