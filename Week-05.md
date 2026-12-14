# Week 05: Polyglot persistence (SQL and NoSQL)

FirstFrost keeps gardens and plantings in Postgres and each planting's journal in MongoDB. The relational data is normalized with foreign keys and constraints, so the database itself refuses a planting with no garden. The journal is one document per planting, so its whole history comes back in one read. The code at submission is tagged [`w05-polyglot`](https://github.com/givecoffee/firstfrost/tree/w05-polyglot).

## Design decisions

- **Each kind of data where it fits** ([ADR-011](https://github.com/givecoffee/firstfrost/blob/main/docs/adr/0011-polyglot-persistence.md)). Gardens, plantings and crops are related and shared by later features, so they're relational. A journal is a growing history whose entries differ in shape (a harvest has grams, a frost night has a low temperature), read as one unit, so it's a document.
- **Postgres in third normal form.** A crop's frost tolerance lives once, in `crops`. Deleting a garden cascades to its plantings, and a crop still in use can't be deleted (`RESTRICT`). CHECK constraints repeat the API's limits, and every query is parameterized and scoped to the signed-in owner.
- **One journal document per planting.** Its `_id` is the planting's id, so there's no mapping table. Entries are embedded, adding one is a single atomic `$push`, and the document is capped at 500 entries.
- **The database checks too.** A strict `$jsonSchema` validator refuses a malformed document with code 121, even if the API has a bug.
- **Least privilege.** The API's MongoDB user can read and write journals but can't drop the collection, and its Postgres user can only read `crops`.
- **Postgres is the source of truth.** A rename or delete commits in Postgres first, then updates MongoDB. If MongoDB is down, the change still succeeds, and the next journal list repairs the copied names and removes orphaned journals.

## What I verified

On my Windows PC (Git Bash with a UCRT64 prompt, Docker Desktop, the full stack on port 8081):

- A join returned my gardens' plantings with each crop's frost tolerance from `crops`.
- Postgres refused a planting for a garden that doesn't exist and refused deleting a crop in use, and deleting a garden removed its plantings.
- With statement logging on, the Postgres log showed `$1`, `$2` placeholders with the values listed separately, so no input becomes part of the SQL.
- MongoDB refused a malformed document (121), the API's user couldn't drop the collection, and the journal list used the `owner_recent` index.
- A journal with 5 entries went to 4 after deleting one, and `entryCount` matched the array.
- In DevTools: 200 for the journal, 201 for a new entry, 400 for an empty name and 404 for a garden that doesn't exist.
- `sh scripts/data-qa.sh` passed all 45 checks after the fix.

My run found four problems. Three are fixed:

- With MongoDB stopped, journals failed with a 500 after 5 seconds, and renaming or deleting a garden answered 500 even though Postgres saved the change. The deleted garden's journal was left behind. Now journals answer 503 in plain words, rename and delete succeed, and the orphan is cleaned up ([FirstFrost PR #75](https://github.com/givecoffee/firstfrost/pull/75)).
- The garden page didn't fit a phone screen. Plantings are now stacked cards below 640 pixels ([PR #76](https://github.com/givecoffee/firstfrost/pull/76)).
- `scripts/data-qa.sh` gave 23 confusing failures when jq wasn't installed. It now stops at the start and names the missing tool (PR #75).
- The app has no way to rename a garden, so I renamed one from the DevTools Console. Not fixed yet.

The full write-up is in [my flaws and fixes section](https://github.com/givecoffee/firstfrost/blob/main/docs/ai-disclosure/gardens-and-journals.md#flaws-hallucinations-and-fixes-i-found).

## Run it

Start the full stack as on [[Setup]], then run the data checks. They need `curl` and `jq`:

```sh
export GIT_SHA=$(git rev-parse --short HEAD) && export FF_TAG=$GIT_SHA
docker compose build && docker compose up -d --wait
sh scripts/data-qa.sh
```

To look inside each database:

```sh
docker compose exec postgres psql -U postgres -d firstfrost
docker compose exec mongo sh -c 'mongosh --quiet -u ff_app -p "$(cat /run/secrets/mongo_app_password)" --authenticationDatabase admin firstfrost'
```

## Links

| | |
| --- | --- |
| Write-up | [week05-polyglot](https://github.com/givecoffee/AD371/tree/main/week05-polyglot) |
| Pages | [Polyglot persistence (SQL and NoSQL)](https://givecoffee.github.io/AD371/week05-polyglot/) |
| Decision record | [ADR-011](https://github.com/givecoffee/firstfrost/blob/main/docs/adr/0011-polyglot-persistence.md) |
| QA run sheet | [gardens-and-journals](https://github.com/givecoffee/firstfrost/blob/main/docs/qa/gardens-and-journals.md) |
| AI disclosure and my review | [gardens-and-journals](https://github.com/givecoffee/firstfrost/blob/main/docs/ai-disclosure/gardens-and-journals.md) |
| Code at submission | [Tag w05-polyglot](https://github.com/givecoffee/firstfrost/tree/w05-polyglot) |
| FirstFrost pull requests | [#46](https://github.com/givecoffee/firstfrost/pull/46), [#75](https://github.com/givecoffee/firstfrost/pull/75), [#76](https://github.com/givecoffee/firstfrost/pull/76), [#77](https://github.com/givecoffee/firstfrost/pull/77) |
| AD371 pull requests | [#48](https://github.com/givecoffee/AD371/pull/48), [#122](https://github.com/givecoffee/AD371/pull/122) |
| Issues | FirstFrost [#45](https://github.com/givecoffee/firstfrost/issues/45); AD371 [#40](https://github.com/givecoffee/AD371/issues/40) to [#47](https://github.com/givecoffee/AD371/issues/47) |

---

← [[Week 04: Containerization and orchestration|Week-04]] · [[Home]] · [[Week 06: Async integration: REST and a message queue|Week-06]] →
