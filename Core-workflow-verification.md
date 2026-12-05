# Core workflow verification

[Issue #52](https://github.com/AriTeilWork/Company_Brain/issues/52)

## Load the instructor pack into a fresh test database

Use the `ember-island-company-brain` folder supplied with the course. Its root
contains `data/`, `agreements/`, `guides/`, and `optional/`. Prepare the local
environment as described in [Local development](https://github.com/AriTeilWork/Company_Brain/blob/main/docs/local-development.md). Start a
new Compose project name so its PostgreSQL volume starts empty. The API port
8000 and the configured PostgreSQL host port must be free.

```sh
docker compose -p company-brain-core-check up --build -d --wait
docker compose -p company-brain-core-check exec -T backend python -m alembic upgrade head
docker compose -p company-brain-core-check exec -T backend python -m alembic current
docker compose -p company-brain-core-check exec -T backend python -m database.check
curl -fsS http://127.0.0.1:8000/api/v1/customers
docker compose -p company-brain-core-check cp /path/to/ember-island-company-brain backend:/tmp/core-pack
docker compose -p company-brain-core-check exec -T backend python -m commands.import_customers /tmp/core-pack/data/customers.csv
docker compose -p company-brain-core-check exec -T backend python -m commands.import_devices /tmp/core-pack/data/laptops.csv
docker compose -p company-brain-core-check exec -T backend python -m commands.import_agreements /tmp/core-pack
docker compose -p company-brain-core-check exec -T backend python -m commands.import_tickets /tmp/core-pack
docker compose -p company-brain-core-check exec -T backend python -m commands.import_guides /tmp/core-pack
```

In PowerShell, use `curl.exe` and a Windows path for the pack. Verify that
`alembic current` prints a revision ending with `(head)`, the database check
returns `1`, and the customer list is empty before the imports. The pack
creates 3 customers, 12 laptops, 4 agreements, 9 tickets, and 8 guide
revisions. Agreements and devices reference customers. Tickets can reference
both customers and devices. The optional inventory and shift handover are
reference material for interpreting the scenario.

Run the backend commands in [Local development](https://github.com/AriTeilWork/Company_Brain/blob/main/docs/local-development.md#start-and-verify-the-backend)
with `-p company-brain-core-check`, and run both desktop test commands in
[Desktop tests](https://github.com/AriTeilWork/Company_Brain/blob/main/desktop/README.md#tests). Set the desktop smoke test URL to
the local FastAPI root, `http://127.0.0.1:8000/`, which returns the JSON API
identity. The Nginx root serves its own text response.

## Verify the deployed workflow

Use the instructor's gateway URL. Check `/health` and `/api/v1/health`, then
launch the desktop with `COMPANY_BRAIN_API_BASE_URL` set to the gateway URL
ending in `/api/v1/`. The client setup is in [Desktop API configuration](https://github.com/AriTeilWork/Company_Brain/blob/main/desktop/README.md#api).
Record the desktop commit, deployed backend commit, Alembic revision, and
container checks from [Deployment](https://github.com/AriTeilWork/Company_Brain/blob/main/docs/deployment.md#verification).
Run `git rev-parse HEAD` from both checkouts. Run `alembic current` on the
application host with the service settings.

| Screen | What to check |
| --- | --- |
| Customers and Devices | Search by `CUST-002` and by West Quay Accounting. Open the customer and its four laptop entries (`LT-1041` through `LT-1044`). Look up `LT-1042` by exact ID and use its customer link to return to `CUST-002`. |
| Support agreements | Open `AGR-002-2026A` and `AGR-002-2026B` using **Open PDF**. Read the actual terms. Check the inclusive validity dates against 20 November 2026. |
| Tickets | Open `HD-218` and `HD-230` from the `LT-1042` history. Open `HD-210` from `CUST-003` and check for **No associated laptop**. |
| Support guides | Search for `loan`. Open `GUIDE-101` v2.0 and verify the formatted policy names Office B. Follow its after-hours link to `GUIDE-103`, then follow the links from `GUIDE-102` and `GUIDE-104` back to the current loan policy. |
| Errors and empty states | Look up `LT-52-MISSING` after opening an existing laptop. Expect a missing-record error and cleared details. Open `LT-1044` and expect an empty ticket history. For a network failure, disconnect the verification client or stop the upstream of an isolated local gateway, repeat the lookup, then restore connectivity and retry. |
| Ask | Open **Ask** and verify that **Sample answer** is visible before a question is submitted and after pressing **Ask**. |

## Results on 3 December 2026

Desktop and local backend source were at
`312120385eb94a6926720fafee8dca34c56b4599`. The fresh PostgreSQL 17 database
migrated to `0043_ticket_history_indexes (head)` and all five imports created
the expected counts.

| Check | Observation |
| --- | --- |
| Public gateway | Nginx returned HTTP 200 on `/health` and proxied a healthy FastAPI response on `/api/v1/health`. The client checks below used this gateway with the actual Avalonia views and view models in headless mode. |
| Customers and Devices | Both searches returned `CUST-002`. Opened `LT-1041` through `LT-1044` from the customer record, looked up `LT-1042` by ID, and followed its customer link back to `CUST-002`. |
| Support agreements | Both PDF buttons downloaded the corresponding pack PDFs byte for byte and handed the files to the headless viewer callback. See the Windows follow-up for the normal viewer check. `AGR-002-2026A` expired on 30 September 2026. `AGR-002-2026B` applies from 1 October 2026 through 30 September 2027. |
| Tickets | Opened `HD-218` and `HD-230` from `LT-1042`, and `HD-210` from `CUST-003` without a laptop. |
| Support guides | The live policy rendered headings and bold text and listed Office B. Followed its link to `GUIDE-103`, then followed links from the troubleshooting guide and replacement checklist back to the current loan policy. |
| Missing records and empty collections | The missing laptop produced a visible error and cleared the previous details. The `LT-1044` history displayed its empty state. |
| Failure and recovery | Simulated a workstation connection failure. The client showed an error and cleared the old record. Retrying in the same client through the public gateway loaded `LT-1042`. Separately, a lookup timed out while the isolated local upstream was stopped and returned HTTP 200 after restart. |
| Ask defect | On the baseline build, the initial screen labelled the static text **Answer**. The notice identified it as a sample after the user pressed **Ask**. See the Windows follow-up for the fix. |
| Automated checks | Backend: 261 passed, including the PostgreSQL checks. Windows desktop: 120 passed, with one Unix file-mode test skipped. One desktop smoke test also passed against the local FastAPI root. |

### Deployment check over SSH

- **Backend commit.** The deployed `main` checkout had no tracked changes
  and was at `3e666f5ce2373baef3aeaa74c9ff00747388f8ab`.
- **Database revision.** The running backend connected to PostgreSQL 17.12.
  The live `alembic_version` table reported `0043_ticket_history_indexes`,
  which matched the deployed migration head. A query from the data container
  confirmed the same revision.

| LXC | Verified role |
| --- | --- |
| Gateway | `nginx -t` passed. The gateway health check and the proxied FastAPI health check returned HTTP 200. |
| Application | The FastAPI service was active and could reach the database. |
| Data | The PostgreSQL cluster was active. Its remote access rule permitted the application container to connect. |

## Windows follow-up, 4–5 December 2026

- Ask displayed **Sample answer** as soon as the screen opened. Pressing
  **Ask** kept the label visible and displayed the existing preview notice.
- Opened both agreements from the West Quay Accounting record using
  **Open PDF** while the desktop used the deployed gateway. The Windows
  default handler, Adobe Acrobat for Chrome, rendered page 1 of each file
  with the expected agreement ID and support plan. Both gateway PDF responses
  matched their course-pack originals by SHA-256.
- `AGR-002-2026A` is the Business agreement and expired on 30 September. It
  lets the Service Desk request a loan during staffed hours, subject to
  approval and availability. `AGR-002-2026B` is the Premium agreement in force
  on 20 November. It covers an eligible failed company laptop and allows
  urgent after-hours handling by the duty technician.

### Support decision for HD-230

At 17:30 on Friday 20 November, `AGR-002-2026B` covered an eligible failed
company laptop and allowed the duty technician to handle an urgent failure
that left the employee without a usable work device. The shift handover
records that the duty queue accepted the case at 17:38. Continue with the
duty technician and record the impact, callback details, and checks already
completed. Have the technician confirm a suitable loan unit and arrange
pickup. The 15:45 inventory snapshot is historical. Office B is the published
pickup point, with standard weekday hours of 08:00–16:00 Helsinki time. The
ticket and handover show no assigned unit or agreed pickup time.
