Company Brain is an IT support application for Ember Island IT Services. It brings customer and laptop lookup, ticket history, agreements, and support guides into one place. Web and Desktop use the same backend. Ask answers questions from project records and documents and links to the sources it used.

This reference covers the architecture, code, data, operations, and project history. Paths without a leading slash are relative to the repository. Paths beginning with `/opt/` refer to Linux, and `%LOCALAPPDATA%` refers to the current Windows user. Server events use UTC unless another time zone is shown. Examples use the course dataset.

### Version baseline

| Component | Verified version |
| --- | --- |
| Source | GitHub `main` at `398d574`, the 14 December 2026 merge of PR #142. |
| Deployed Web | Build `2d46052` on LXC 1. |
| Deployed backend | `a29017a` on LXC 2. The database is at `0048_operational_evidence`. |
| Desktop 0.1.2 | Release packages built from `3f7b727`. |

[Pinned source tree](https://github.com/AriTeilWork/Company_Brain/tree/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2) · [Desktop 0.1.2 release](https://github.com/AriTeilWork/Company_Brain/releases/tag/v0.1.2)

### Contents

- [01–07. Stack, repository, three containers, and failure behaviour](#01-technology-stack)
- [08–15. FastAPI, REST operations, schema, imports, Web, and Desktop](#08-fastapi-request-lifecycle)
- [16–23. Ask, retrieval, Redis, worker, Ollama, and integration checks](#16-ask-contract-and-request-flow)
- [24–30. TLS, settings, CI/CD, operations, and deployment history](#24-network-protocols-tls-and-authentication)
- [Appendix A. File and function index](#appendix-a-file-and-function-index)
- [Appendix B. Complete main history](#appendix-b-complete-main-history)

## 01. Technology stack

| Technology | Role in Company Brain |
| --- | --- |
| FastAPI, Pydantic, Uvicorn | HTTP routing and OpenAPI, validated JSON contracts, and the ASGI server. A single API gives both clients the same data rules. |
| PostgreSQL, SQLAlchemy, psycopg, Alembic | Relational data, transactions, PDF storage, and full-text search. The ORM maps Python objects to tables, psycopg connects to the database, and migrations reproduce the schema. |
| Redis and Lua | Short-lived Ask jobs, worker leases, and expiration. Claim and completion each run as an atomic operation. |
| React, TypeScript, Vite | The Web interface, typed HTTP code, SPA routing, and the static build served by Nginx. |
| Avalonia, C#, .NET 11, MVVM | One Desktop codebase for Windows and Linux. XAML describes views, view models manage state, and the HTTP client calls FastAPI. |
| Mistune, pypdf, Markdig, react-markdown | Mistune parses Markdown structure and rewrites guide links. pypdf extracts page text. Markdig and react-markdown render guides in the respective clients. |
| Ollama and Qwen2.5 3B | Local model runtime and model weights. The worker requests structured JSON from `/api/chat`, and inference runs on a team computer. |
| Proxmox LXC, systemd, Nginx | Isolate deployment roles, keep services running, and provide a shared entry point. |
| Docker Compose, GitHub Actions | Reproduce local and test services. Actions checks and deploys each applicable component. |

FastAPI is a modular monolith. Customers, Devices, Tickets, and Ask share one application process and one database. PostgreSQL already stores both records and document passages, so its lexical search avoids an additional indexing service. The core technician workflow remains usable when the local inference worker is offline.

[Backend dependencies](https://github.com/AriTeilWork/Company_Brain/blob/main/backend/requirements.txt) · [Web dependencies](https://github.com/AriTeilWork/Company_Brain/blob/main/web/package.json) · [Desktop project](https://github.com/AriTeilWork/Company_Brain/blob/main/desktop/CompanyBrain.Client.csproj)

## 02. Repository structure

| Path | Contents |
| --- | --- |
| `backend/main.py`, `backend/api/v1/` | ASGI entry point and HTTP routers. The application registers each router with `include_router()`. |
| `backend/services/`, `backend/schemas/` | Data queries, import rules, retrieval, and the queue. Schemas describe input, output, and serialization. |
| `backend/models/`, `backend/database/`, `backend/migrations/` | ORM tables, connections and sessions, and Alembic revisions. |
| `backend/commands/`, `backend/tests/` | CLI entry points and tests for local, PostgreSQL, and Redis scenarios. |
| `worker/` | Python worker, setup instructions, and unit tests. |
| `web/src/`, `web/package.json` | React Router, screens, Fetch-based API client, CSS, and commands for Vite, TypeScript, Oxlint, and Vitest. |
| `desktop/` | Avalonia app, C# contracts, view models, XAML, tests, and Windows/Linux packaging. |
| `deploy/`, `.github/workflows/` | Nginx files, systemd unit, backend rollout script, and CI/CD. |
| `docker-compose.yml`, `.env.example`, `docs/` | Local environment, example settings, operating instructions, and the RAG verification report. |

An endpoint change generally touches the router, request or response schema, service function, and test. A schema change adds an Alembic revision. API contract changes should be checked against the Web HTTP code and C# DTOs. Ask spans request handling, PostgreSQL retrieval, Lua, and the separate Python worker.

The pinned `main` tree contains **282 files** and has **181 reachable commits**, including **65 on the first-parent history**. The appendices link to the pinned source and individual commits. Some introductory READMEs still describe the early Web scaffold, static Ask, or Desktop mockup. Current behaviour is documented against the source, released clients, and observed deployment.

[Repository structure notes](https://github.com/AriTeilWork/Company_Brain/blob/main/docs/repository-structure.md)

## 03. Topology and the path of a regular request

| Component | Host and role |
| --- | --- |
| LXC 1 — Gateway | `harri-lamp-22`, `10.0.3.122`. Nginx handles incoming traffic, TLS, and the built Web app. |
| LXC 2 — Application | `harri-lamp-23`, `10.0.3.123`. Uvicorn runs FastAPI on TCP 8000. Redis listens on loopback TCP 6379. |
| LXC 3 — Data | `harri-lamp-24`, `10.0.3.124`. PostgreSQL 17 holds application records and documents on TCP 5432. |
| Inference computer | The Python worker and local Ollama. A manual Ollama instance normally uses `127.0.0.1:11434`. The Windows launcher can select a free loopback port. |

```mermaid
flowchart LR
  Browser["Web browser"] -->|"HTTP :33022"| Gateway
  Desktop["Desktop 0.1.2"] -->|"HTTPS :33022"| Gateway
  subgraph L1["LXC 1 · Gateway"]
    Gateway["Nginx · public ingress"]
    Static["React build"]
    PrivateTLS["Private HTTPS :443"]
    Gateway --> Static
  end
  subgraph L2["LXC 2 · Application"]
    API["Uvicorn / FastAPI :8000"]
    Redis[("Redis · loopback :6379")]
    API -->|"Redis protocol"| Redis
  end
  subgraph L3["LXC 3 · Data"]
    DB[("PostgreSQL :5432")]
  end
  subgraph PC["Team computer"]
    Worker["Python worker"]
    Ollama["Ollama / Qwen2.5 3B"]
    Worker -->|"Loopback HTTP"| Ollama
  end
  Gateway -->|"HTTP /api/"| API
  PrivateTLS -->|"HTTP worker routes"| API
  API -->|"PostgreSQL protocol / SQL"| DB
  Worker -->|"HTTPS over SSH"| PrivateTLS
```

### Looking up LT-1042

1. The Web client sends `GET /api/v1/devices/LT-1042` to its own origin. Desktop appends the relative route to its configured API base URL.
2. The request reaches `vamk.net:33022`. Nginx forwards the `/api/` path over HTTP to `10.0.3.123:8000`.
3. Uvicorn passes the request to FastAPI. The router selects `get_device_by_id()` and `Depends(get_session)` supplies a SQLAlchemy session.
4. `device_service.get_device()` queries PostgreSQL for the laptop and its customer over TCP 5432.
5. The backend builds a `DeviceResponse`. The JSON returns through Nginx, and the client shows the device and a link to `CUST-002`.

Proxmox VE manages the LXC containers. They share the host kernel and have their own processes, filesystems, and networking. The instructor supplied the containers, and the team deployed the services inside them. Docker Compose reproduces the local and test environment.

[Proxmox VE Administration Guide](https://pve.proxmox.com/pve-docs/pve-admin-guide.pdf#page=23)

## 04. LXC 1 — Gateway and Web artifacts

- `/etc/nginx/nginx.conf` is the base Nginx configuration. It includes HTTP sites and the stream configuration.
- `/etc/nginx/company-brain-stream.conf` handles the shared public port. `/etc/nginx/sites-available/company-brain` and its `sites-enabled` link define the HTTP site. Desktop and worker have separate TLS site configurations.
- `/var/www/company-brain` points to the active build in `/var/www/company-brain-releases/<commit>`. The release contains `index.html` and `assets/` from `web/dist`. Node.js is used to build the assets; Nginx serves the output.
- `/etc/nginx/tls/company-brain-desktop/` holds the Desktop HTTPS server certificate and key. `/etc/nginx/tls/company-brain/` holds the separate certificate and key for the private worker listener.

| Request | Behaviour |
| --- | --- |
| `/health` | Nginx responds with `gateway ok`. |
| `/api/v1/devices/LT-1042` | Nginx proxies the unchanged path to FastAPI. |
| `/api/v1/worker/…` | Both public listeners return 403. |
| `/assets/…` | The HTTP site serves the content-hashed file with cache headers, or 404 if it is missing. |
| `/devices/LT-1042` | The HTTP site serves `index.html`. React Router opens the device screen and calls the API. |

The course's external port 33022 forwards to port 80 on LXC 1. Nginx stream inspects the TLS ClientHello and sends plaintext HTTP to `127.0.0.1:8080` and TLS to `127.0.0.1:8443`. PROXY protocol carries the original peer address to the internal listeners. TLS terminates at the gateway; proxy traffic to FastAPI uses HTTP. The worker has a separate HTTPS listener at `127.0.0.1:443`.

[Base HTTP site](https://github.com/AriTeilWork/Company_Brain/blob/main/deploy/nginx/company-brain.conf) · [Stream configuration](https://github.com/AriTeilWork/Company_Brain/blob/v0.1.2/deploy/nginx/company-brain-stream.conf.example)

## 05. LXC 2 — Application and Redis

| Path or endpoint | Purpose |
| --- | --- |
| `/opt/company-brain` | Git checkout; the service works from the `backend` subdirectory. |
| `/opt/company-brain/.venv` | Python runtime and installed backend dependencies. |
| `/etc/systemd/system/company-brain-backend.service` | Launch command, service account, environment file, and restart policy. |
| `/etc/company-brain/backend.env` | Database connection, Ask settings, and worker credentials. The deployment uses a root-owned file with mode 600. |
| `127.0.0.1:6379` | Local Redis for Ask jobs, leases, and results. |

The unit runs `python -m uvicorn main:app --host 10.0.3.123 --port 8000`. `main` comes from `backend/main.py` in the working directory. `app` is the FastAPI object. The service runs as `companybrain`, trusts forwarded headers from gateway `10.0.3.122`, and uses `Restart=on-failure`.

Routers in `backend/api/v1/` handle HTTP. Services implement business operations and SQLAlchemy queries, models map the tables, and schemas define and validate JSON. `backend/database/session.py` creates and closes request sessions. `backend/core/config.py` loads environment variables and masks the database connection secret in settings errors.

`/health` checks Nginx. `/api/v1/health` confirms FastAPI is alive without running SQL. A request such as `/api/v1/devices/LT-1042` exercises PostgreSQL. `redis-cli PING` tests Redis independently.

[systemd unit](https://github.com/AriTeilWork/Company_Brain/blob/main/deploy/systemd/company-brain-backend.service) · [Backend entry point](https://github.com/AriTeilWork/Company_Brain/blob/main/backend/main.py)

## 06. LXC 3 — PostgreSQL

| Data | Use |
| --- | --- |
| Customers and laptops | A customer can have several devices. The device detail includes the owner. |
| Tickets | Each ticket belongs to a customer; its device link can be absent, as with `HD-210`. |
| Agreements | Validity dates and metadata, plus the original PDF stored as `BYTEA` and served through a dedicated endpoint. |
| Guides | Markdown revisions keyed by guide ID and version, with publication status and effective dates. |
| Searchable passages | Guide sections and PDF pages for Ask retrieval. |
| Operational records | Timestamped inventory observations and shift handovers. |

Debian stores PostgreSQL configuration in `/etc/postgresql/17/main/`. `postgresql.conf` sets the listener addresses, and `pg_hba.conf` sets client authentication. The server listens on localhost and `10.0.3.124`. A PostgreSQL rule permits `company_brain` to reach its database from `10.0.3.123/32` using SCRAM-SHA-256.

On the running `17/main` cluster, the verified data directory was `/var/lib/postgresql/17/main`, the log path was `/var/log/postgresql/postgresql-17-main.log`, and the server was PostgreSQL **17.12**. PostgreSQL is the persistent store. Web assets and release packages have no copy of that working database. Redis holds temporary Ask jobs.

`backend/migrations/versions/` is the schema history. The deployed revision is `0048_operational_evidence`. `alembic upgrade head` runs during deployment from LXC 2 against LXC 3. PostgreSQL provides the full-text indexes; ticket history indexes support filtering by customer or device.

[LXC 3 deployment and access verification](https://github.com/AriTeilWork/Company_Brain/blob/main/docs/deployment.md#lxc-3-data-postgresql)

## 07. Dependencies and failure behaviour

Each container can run its own service. Serving a full database-backed user request requires all three roles.

| Unavailable component | Remaining services and user-visible effect |
| --- | --- |
| LXC 1 | FastAPI and PostgreSQL can still work inside the network. The public Web and Desktop entry point is unavailable, and the worker tunnel loses its endpoint. |
| LXC 2 | Nginx can still serve the built Web app and `/health`. PostgreSQL stays up. API requests through the gateway typically return 502. |
| LXC 3 | Nginx and FastAPI liveness can still respond. Cards, history, agreements, guides, and Ask retrieval lose access to their records. |
| Redis | The regular database-backed routes remain available. Ask and worker endpoints return 503 when the queue is unavailable. |
| Worker or SSH tunnel | Core operations continue. A status-only ticket query or a retrieval rejection can finish without inference. Generative jobs wait until a worker claims them or the deadline passes. |
| Ollama on the PC | The worker can reach the API. Model requests fail, with bounded retries for transient errors. The core application remains available. |

To locate a failure, test in order: gateway `/health`, FastAPI `/api/v1/health`, a real device endpoint, Redis, and then Ask. Each step adds a dependency. A public 403 on a worker path is the expected gateway rule.

## 08. FastAPI request lifecycle

Uvicorn imports `main:app`. FastAPI registers the routers from `backend/api/v1/` and matches the HTTP method and path. The routers use synchronous handlers with SQLAlchemy sessions. `get_session()` supplies a new session, rolls it back on an exception, and closes it when the context exits.

### Reading a single ticket

```python
router = APIRouter(prefix="/api/v1", tags=["tickets"])

@router.get(
    "/tickets/{ticket_id:path}",
    response_model=TicketDetail,
    responses=_not_found("Ticket not found"),
)
def get_ticket_by_id(
    ticket_id: Annotated[str, Path(pattern=r"^[^\x00]+$")],
    session: Annotated[Session, Depends(get_session)],
) -> TicketDetail:
    ticket = get_ticket(session, ticket_id)
    if ticket is None:
        raise HTTPException(status_code=404, detail="Ticket not found")
    return TicketDetail.model_validate(ticket)
```

1. `APIRouter` groups endpoints. `main.py` registers the router, and `tags` groups the operations in OpenAPI.
2. The decorator binds GET to the path. `{ticket_id:path}` captures the URL value, including any slashes. `Path(...)` applies path-parameter validation.
3. `Depends(get_session)` supplies the server-side SQLAlchemy session. The client sends the identifier.
4. `services/ticket_service.py::get_ticket()` calls `session.get(SupportTicket, ticket_id)` to look up the primary key.
5. The handler raises HTTP 404 if the row is absent. `responses` documents the error, and `TicketDetail.model_validate()` builds the response FastAPI serializes.

Nginx uses the path to choose an upstream or a file. FastAPI uses the method and path to choose a Python handler.

[Ticket router source](https://github.com/AriTeilWork/Company_Brain/blob/main/backend/api/v1/tickets.py)

## 09. Record and list endpoints

Paths in the first column are relative to `backend/`. HTTP routes share the `/api/v1` prefix.

| File and functions | Purpose |
| --- | --- |
| `api/v1/devices.py` — `get_device_by_id` | `GET /devices/{id}` returns a device and a customer summary. `services/device_service.py` loads the rows. |
| `api/v1/customers.py` — `list_customers`, `get_customer_by_id`, `list_customer_devices_by_id` | Search by identifier or name, read one customer, and list the customer's laptops. Lists include `limit`, `offset`, and `total`. |
| `api/v1/tickets.py` — `list_tickets_for_customer`, `list_tickets_for_device`, `get_ticket_by_id` | Returns the two history views and detailed tickets. `_ticket_page` sorts by opening date and then ID. |
| `api/v1/agreements.py` — `list_agreements_for_customer`, `get_agreement_pdf_by_id` | Agreement lists contain validity dates and PDF links without loading every binary. The separate `application/pdf` response serves the original bytes. |
| `api/v1/guides.py` — `list_guides`, `get_guide_by_id` | Full-text search over current guides, with exact versions available for published or previously published articles. `guide_markdown.py` processes links. |
| `api/v1/operational_evidence.py` — `get_inventory_observation`, `get_shift_handover` | Returns the source observation or note as text, addressed by ID and timestamp `at` with a timezone. |
| `api/v1/ask.py` — `submit_question`, `poll_question`, `claim_job`, `complete_job` | Submits questions, returns job status, issues worker leases, and accepts outcomes. |

A known customer or device with no tickets produces HTTP 200 and an empty list. An unknown parent produces 404. FastAPI can reject invalid parameters with 422 before invoking the handler. FastAPI exposes the OpenAPI contract; Swagger's `/docs` is available on FastAPI itself, subject to the gateway routing rules.

[Repository structure notes](https://github.com/AriTeilWork/Company_Brain/blob/main/docs/repository-structure.md)

## 10. Data model and transactions

| Table | Identity and relationships |
| --- | --- |
| `customers` | Primary key `customer_id`. Stores the organisation, site, and support contact. |
| `devices` | Primary key `device_id` and required customer reference. Records the manufacturer, model, serial number, OS, site, and status. |
| `support_tickets` | Primary key `ticket_id`, required customer ID, optional device ID, and optional resolution. History sorts by `opened_at DESC` and then ticket ID. |
| `support_agreements` | Primary key `agreement_id`, customer, support plan, validity dates, original PDF, and text extraction status. |
| `support_guide_revisions` | Composite key `guide_id, version`. Effective dates, publication status, `source_path`, and Markdown body. |
| `guide_passages`, `agreement_passages` | A section of a guide revision or a page of an agreement, linked back to its source with searchable text and an ordinal. |
| `loan_inventory_observations`, `shift_handovers` | Composite keys use an entity ID and time. Rows preserve observations and handover history. |

`database/session.py` creates the Engine lazily using `postgresql+psycopg` and `pool_pre_ping`. The process shares the Engine and the session factory. Each operation gets its own Session. Most HTTP handlers perform reads. Import commands commit explicitly and roll back unfinished work if an exception occurs.

Models define primary and foreign keys, required fields, and SQL CHECK constraints. Agreement applicability includes both validity dates. A second matching agreement lets retrieval detect the overlap instead of selecting an arbitrary one. Ticket import checks that any linked device belongs to the ticket's customer in addition to validating both foreign references.

[ORM models](https://github.com/AriTeilWork/Company_Brain/tree/main/backend/models) · [Session management](https://github.com/AriTeilWork/Company_Brain/blob/main/backend/database/session.py)

## 11. Alembic and schema history

Alembic uses `backend/alembic.ini`, `migrations/env.py`, and the revisions in `migrations/versions/`. The order follows `down_revision`.

| Revision chain | Change |
| --- | --- |
| `0001 → 0044_support_guide_revisions` | Initial migration entry point, then guide revisions and publication metadata. |
| `0044 → 0036_customers → 0045_devices` | Customers and their linked laptops. |
| `0045 → 0046_guide_search` | Whole-guide full-text index for the regular guide search. |
| `0046 → 0038_support_agreements → 0040_agreement_customer_index` | Contracts with PDF storage and the customer/validity index. |
| `0040 → 0041_support_tickets → 0043_ticket_history_indexes` | Tickets and history indexes for customer and device lookups. |
| `0043 → 0047_source_passages → 0048_operational_evidence` | Extracted passage tables, then inventory observations and handovers. |

`alembic upgrade head` runs from LXC 2 with the same connection settings as FastAPI and applies DDL on LXC 3. Starting Uvicorn does not apply schema changes. `alembic current` reports the connected database's revision, and `alembic heads` lists the heads in the checkout. The deployed database's `alembic_version` was verified as `0048_operational_evidence`.

Schema and data preparation happen separately. Existing guide and agreement rows need a backfill after the passage tables are created. A code rollback after a migration needs a schema compatibility check; the code rollback itself leaves the database revision in place.

[Migration files](https://github.com/AriTeilWork/Company_Brain/tree/main/backend/migrations/versions)

## 12. Data loading and repeat imports

The CLI commands in `backend/commands` parse arguments and manage transactions. Services in `backend/services` parse and validate their inputs and write through the current session. A pack can be loaded again using the same stable identifiers. The usual order is customers, devices, agreements, tickets, guides, then optional records.

| Command from `backend/` | Input and behaviour |
| --- | --- |
| `python -m commands.import_customers` | Customer CSV. Validates headers and duplicate IDs, then upserts by `customer_id`. |
| `python -m commands.import_devices` | Laptop CSV. Upserts by `device_id` and rejects unknown customers. |
| `python -m commands.import_agreements` | Course pack root, agreement index, and original PDFs. The agreement and its passages update in one transaction. |
| `python -m commands.import_tickets` | Pack folder or JSON file. Checks ID uniqueness, timezone-aware opening time, customer, and device ownership. |
| `python -m commands.import_guides` | Markdown directory. Front matter supplies ID, version, status and dates. Duplicate or ambiguous published revisions are rejected. Unresolved internal links produce warnings. |
| `python -m commands.import_operational_evidence` | Pack root containing loan inventory CSV and handover TXT. Replaying a row with the same key and timestamp keeps the original row. |
| `python -m commands.backfill_source_passages` | Builds searchable passages for Markdown and PDFs that were previously imported. |

Regular upserts report created, changed, and unchanged items. The CLI reports counts and diagnostics. Agreement and guide imports refresh their passage rows. An input read error before a write leaves database contents intact. PDFs without extractable text remain downloadable, while their extraction status limits what retrieval can use.

[CLI commands and source formats](https://github.com/AriTeilWork/Company_Brain/blob/main/backend/README.md)

## 13. Markdown, TXT, HTML, and PDF

| Format | Project use |
| --- | --- |
| TXT | Plain characters that can be shown as written. A handover note is imported as timestamped text. |
| Markdown | Readable text with conventions such as `# Heading`, `- Item`, and links. Useful for versioned support guides rendered in both clients. |
| HTML | Delimits webpage elements with tags. The browser builds a DOM; Markdown `# Heading` can render as `<h1>Heading</h1>`. Styles control appearance. |
| PDF | Preserves a fixed page layout. It may contain text or images and is used here for original agreement documents. |

1. `import_guides` stores text and metadata in `support_guide_revisions`, with a separate body per revision.
2. `backend/services/guide_markdown.py` uses Mistune to process links and returns Markdown. `get_guide_by_id()` includes the result in the JSON `markdown_body`. Cross-guide links reference stable IDs.
3. Web uses `react-markdown` in `web/src/features/guides/GuideMarkdown.tsx` to render headings, text, and links as React components. It restricts external URL schemes and does not execute raw HTML.
4. Desktop uses Markdig in `desktop/Views/GuideMarkdownRenderer.cs`. It renders parsed Markdown as Avalonia controls and registers heading anchors.
5. Ask indexes the same guide by heading. Agreements keep their original PDF and have extracted page text for search. Guide citations identify a section; PDF citations identify a page.

The `version` query parameter selects a revision, and a URL fragment selects a section in the client. A guide's availability and the position of its referenced heading can be verified separately.

[Backend Markdown processing](https://github.com/AriTeilWork/Company_Brain/blob/main/backend/services/guide_markdown.py) · [Web renderer](https://github.com/AriTeilWork/Company_Brain/blob/main/web/src/features/guides/GuideMarkdown.tsx)

## 14. Web: routes, requests, and state

### Entry points

`web/index.html` is the Vite shell. `src/main.tsx` mounts React. `src/App.tsx` connects React Router, navigation, and the pages for Devices, Customers, Support guides, and Ask. Public HTTP navigation to an application route loads `index.html` through Nginx. `VITE_API_BASE_URL` is read at build time; its default, `/api/v1/`, uses the browser's origin.

### HTTP client

`createApiClient()` in `src/api/client.ts` handles Fetch, base-relative URLs, query parameters, JSON or binary responses, errors, and cancellation. The per-request timeout is 30 seconds. Domain requests live in `src/api/customers.ts`, `devices.ts`, `tickets.ts`, `agreements.ts`, `guides.ts`, and `ask.ts`. `pathSegment()` escapes user-facing identifiers. `useLatestRequest()` cancels a replaced request or a request for an unmounted component, preventing older data from overwriting the current card.

### Screens

- **Records.** `DeviceLookupPage.tsx` shows the owner. `CustomerDetailPage.tsx` shows laptops, agreements, and tickets. `TicketHistory.tsx` works with a customer or device scope; Web shows the first page of up to 100 tickets and reports the total. `TicketCitationPage.tsx` opens a ticket from a direct link.
- **Guides.** `GuideSearchPage.tsx` searches by keywords and offers a Devices shortcut for an exact laptop ID. `GuideDetailPage.tsx` reads `version` and the fragment, loads the revision, and scrolls the rendered heading into view.
- **Ask.** `AskPage.tsx` submits the question, displays pending states, and polls about once per second with a five-minute deadline. `ask.ts` validates the job identity and result fields. The guide link combines the exact ID, version, and anchor and opens separately. Starting a new question cancels the previous poll.

[Web entry point](https://github.com/AriTeilWork/Company_Brain/blob/main/web/src/main.tsx) · [HTTP client](https://github.com/AriTeilWork/Company_Brain/blob/main/web/src/api/client.ts) · [Ask screen](https://github.com/AriTeilWork/Company_Brain/blob/main/web/src/features/ask/AskPage.tsx)

## 15. Desktop: Avalonia, MVVM, and release packaging

### From the process to the API

`desktop/Program.cs` configures and starts Avalonia. `App.axaml.cs` connects the main window to its view model. `Views/*.axaml` defines the views. `MainViewModel.cs` and its partials manage navigation, records, agreements, and Ask. Bindings connect the visible controls to view-model properties and commands.

`desktop/Api/ApiClient.cs` serializes requests, reads JSON or binary responses, and translates transport failures into `ApiException`. `ApiSettings.cs` reads `COMPANY_BRAIN_API_BASE_URL`, optional `COMPANY_BRAIN_API_CA_FILE`, and published assembly metadata. The private-CA release uses `SocketsHttpHandler` with `CustomRootTrust`. The embedded CA applies to the expected base address.

### State, citations, and local files

`TicketHistoryViewModel` loads history using `limit` and `offset` and cancels outdated requests. A separate command opens ticket details. `MainViewModel.Ask.cs` uses a job-specific polling token, a one-second poll interval, a five-minute overall budget, and cancellation when the operation changes. Opening a citation validates the path, ID, and revision as applicable. Guides open in the built-in guide view, tickets open in the detail panel, and agreement files are downloaded for the system PDF viewer.

`AgreementDocumentStore.cs` creates safe, unique filenames in a separate directory and uses restrictive Unix permissions. Old files are cleaned up by age. DTOs in `Api/*Models.cs` keep the network response separate from visual state.

### Release packaging

`desktop/Packaging/build-release.ps1` publishes the app and can embed the API base URL and public CA certificate. `CompanyBrain.iss` defines the Windows installer; `build-linux-package.sh` packages Linux. Release 0.1.2 contains a Windows installer, a Linux standalone executable, a Debian package, and `SHA256SUMS.txt`. It was built from `3f7b727`, and `main` picked up the changes in merge `398d574`.

[Desktop README](https://github.com/AriTeilWork/Company_Brain/blob/main/desktop/README.md) · [Desktop Ask view model](https://github.com/AriTeilWork/Company_Brain/blob/main/desktop/ViewModels/MainViewModel.Ask.cs)

## 16. Ask contract and request flow

**Retrieval-Augmented Generation (RAG)** combines source retrieval with response generation. The backend finds supporting records first; the model then generates text from those records. New documents become searchable after import and indexing, without retraining Qwen.

1. Desktop or Web sends JSON to `POST /api/v1/ask`. `question` is required and limited to 4,000 characters; `device_id`, `customer_id`, and `incident_at` are optional.
2. `submit_question()` in `backend/api/v1/ask.py` calls `retrieve_evidence()`. It extracts IDs, dates, and intent and checks that references are consistent.
3. `backend/services/evidence_retrieval.py` chooses records and passages using SQL and PostgreSQL full-text search: `tsvector`, `tsquery`, ranking, and GIN indexes. The English search configuration affects how wording matches indexed documents.
4. Agreement retrieval uses the incident date in Europe/Helsinki. Guide retrieval uses the currently effective published revision. When the question requires both a contract and instructions, retrieval attempts to cover both topics.
5. `AskQueue.submit()` creates a job in Redis. A successful submission returns 202, `job_id`, `poll_token`, and a `Location` header.
6. The client polls `GET /api/v1/ask/{job_id}` with the job's polling token in the Authorization header until a terminal status arrives.

```mermaid
sequenceDiagram
    participant UI as Web / Desktop
    participant API as FastAPI
    participant DB as PostgreSQL
    participant Q as Redis
    participant W as Python worker
    participant O as Local Ollama
    UI->>API: POST /api/v1/ask
    API->>DB: Resolve identifiers and retrieve evidence
    DB-->>API: Selected records and passages
    API->>Q: Create job or store a direct outcome
    API-->>UI: 202 + job ID + polling token
    alt Generation required
        W->>API: Claim job using worker token
        API->>Q: Atomically lease available job
        API-->>W: Question, passages, lease token and expiry
        W->>O: POST /api/chat with JSON schema
        O-->>W: Structured outcome with passage IDs
        W->>API: Submit outcome with worker and lease tokens
        API->>Q: Validate lease and source IDs, store result
    else Direct status or insufficient evidence
        Note over API,Q: Store a terminal outcome without a worker lease
    end
    UI->>API: Poll using the job token
    API-->>UI: Result and citations
```

### Outcomes without inference

If retrieval cannot support the question, the backend can store `insufficient_evidence` without a lease. A question limited to the current ticket status can be answered directly from the row. A combined status-and-resolution question supplies both facts as evidence, then goes to the worker. The live `HD-230` status question returned “Ticket HD-230 has status open.” with `attempt=0` and a ticket citation.

[Ask and worker API](https://github.com/AriTeilWork/Company_Brain/blob/main/docs/ask-api.md)

## 17. Retrieval: connecting a question to data

`retrieve_evidence()` receives a SQLAlchemy session, the question, and optional context. Internal callers can also pass `ticket_id`. Without an explicit parameter, the code recognises identifiers such as `LT-`, `CUST-`, `HD-`, and `LOAN-` in the text. Regular expressions and ownership checks establish context. `_search_parts()` identifies the topics. Lexical search covers the remaining wording, and recognised intents add known search terms.

- **Agreements.** Use the resolved customer and the incident date. A timestamped incident is interpreted as a local day in Europe/Helsinki. The query checks up to two matching agreements to distinguish a unique match from an overlap. Missing PDF text is tracked as a retrieval issue.
- **Guides.** Automatic retrieval selects current, published, effective revisions. A previously published archived version can be opened by its exact version. Drafts and archives are excluded from current-policy retrieval.
- **Tickets.** The current row supplies status and resolution. A current row does not establish historical changes to that status. A status-only question can complete immediately; a mixed question includes both relevant fields.
- **Inventory and handovers.** An observation is a timestamped snapshot. A handover is linked to a ticket and time. Those sources can establish what was recorded and which actions were pending.

`guide_passage_matches()` and `agreement_passage_matches()` use PostgreSQL full-text ranks. `_select_passages()` interleaves groups and removes duplicates. The agreement limit is two passages and the guide limit is six; structured record passages can reduce the remaining guide allowance. A topic that remains unsupported, or conflicting identifiers, can lead to `insufficient_evidence` before generation.

[Evidence retrieval implementation](https://github.com/AriTeilWork/Company_Brain/blob/main/backend/services/evidence_retrieval.py)

## 18. Indexing, operational records, and links

### Searchable passage creation

`passage_extraction.py` parses Markdown into a Mistune block tree. `split_guide_passages()` collects text by heading, normalizes anchors, and resolves naming collisions. pypdf's `PdfReader` extracts text one page at a time, with numbering starting at 1. A page without a text layer is not indexed. The extraction outcome is `available`, `partial`, or `unavailable`; `pending` represents a PDF awaiting processing. The original PDF is still stored and can be served.

`source_passage_service.py` replaces passages for a guide revision or agreement and backfills existing records in batches. `guide_passages` and `agreement_passages` have full-text expressions and GIN indexes. The regular guide list searches an entire revision's title and body; Ask searches passages. The current implementation uses lexical retrieval.

| Source | Citation identity and destination |
| --- | --- |
| Guide | Stable guide ID, exact version, section position, heading, and heading fragment. |
| Agreement | Agreement ID and PDF page, returned as a relative API URL with `#page=N`. |
| Ticket | Ticket ID and a link to the existing detail endpoint. |
| Inventory | Loan device ID and exact observation timestamp, addressed through `at`. |
| Handover | Ticket ID and exact handover timestamp, addressed through `at`. |

The backend creates the metadata during retrieval. The worker receives only `passage_id` and `text` for each passage. The model selects IDs from that evidence and the backend resolves those IDs to trusted URLs. The reader can open a citation and check that the cited section or PDF page supports the conclusion.

[PDF and Markdown parsing](https://github.com/AriTeilWork/Company_Brain/blob/main/backend/services/passage_extraction.py) · [Passage storage](https://github.com/AriTeilWork/Company_Brain/blob/main/backend/models/source_passage.py)

## 19. Redis: lifecycle and atomic operations

| Operation | Effect |
| --- | --- |
| `submit` | Python creates a UUID and a random poll token. Lua stores the job, deadline, and status. A queued job is added to the ready index. |
| `claim` | The worker sends its bearer token. An empty queue returns 204. Redis assigns an available job atomically, marks it running, increments `attempt`, and issues a lease. |
| `complete` | The worker sends the worker token and the active lease token. Redis checks the lease and citations before storing the outcome. An accepted completion returns 204. |
| `poll` | The user presents the job's polling token and receives `queued`, `running`, `answered`, `insufficient_evidence`, or `failed`. |

```mermaid
stateDiagram-v2
    [*] --> Queued: generation needed
    [*] --> Answered: direct ticket status
    [*] --> Insufficient: retrieval has no supporting evidence
    Queued --> Running: worker claims lease
    Running --> Queued: retryable failure or expired lease, attempts remain
    Running --> Answered: validated result and citations
    Running --> Insufficient: model reports insufficient evidence
    Running --> Failed: terminal error or deadline
    Queued --> Failed: deadline without claim
    Answered --> [*]: TTL
    Insufficient --> [*]: TTL
    Failed --> [*]: TTL
```

Three timers govern the lifecycle:

- **Lease:** one worker's temporary right to finish one attempt. The default is up to 90 seconds, capped by the job deadline. An expired lease can be retried if attempts remain; the default maximum is three.
- **Job timeout:** time for both waiting and inference. The code defaults to 300 seconds; the running deployment was checked at 120 seconds. Reaching it produces `job_timeout`.
- **Result TTL:** the retention period for polling. The default is 300 seconds, bounded by the job's total lifetime. Completion clears the temporary question and evidence fields.

`ask_queue.py` passes Python structures to Redis and hashes generated polling and lease tokens. `ask_queue.lua` performs each transition atomically. The ready index uses the job deadline, and the leased index uses the lease expiry. A stale completion is 409, an invalid or expired poll target is 404, and a citation outside the evidence is 422.

[Python queue interface](https://github.com/AriTeilWork/Company_Brain/blob/main/backend/services/ask_queue.py) · [Lua operations](https://github.com/AriTeilWork/Company_Brain/blob/main/backend/services/ask_queue.lua)

## 20. Worker HTTP interface

| Operation | Contract |
| --- | --- |
| `POST /api/v1/ask` | Submits a question and optional context. Returns 202, the polling token, and `Location`. |
| `GET /api/v1/ask/{job_id}` | Requires the job's bearer token. Returns 200 with a state or outcome, 401 without a token, or 404 for an unknown job, an expired job, or the wrong token. |
| `POST /api/v1/worker/jobs/claim` | Requires a dedicated worker bearer token. Returns 200 with `job_id`, `lease_token`, `lease_expires_at` in UTC, `attempt`, `question`, and `evidence`. Returns 204 when nothing is available. |
| `POST /api/v1/worker/jobs/{job_id}/result` | Requires the worker bearer token and `X-Worker-Lease-Token`. Returns 204 on acceptance, 409 for a stale lease, or 422 for a malformed payload or unknown citation. |

`backend/api/v1/ask.py` has separate `ask_router` and `worker_router` instances. `_require_enabled()` checks the flag and settings; `get_ask_queue()` supplies Redis; `_require_worker()` compares the token hash with the configured worker identity. Ask returns 503 when disabled or when a required service or configuration is unavailable. Responses containing job credentials or results use `Cache-Control: no-store` where applicable.

`schemas/ask.py` describes `Citation`, `WorkerJob`, the limits on input, and accepted outcomes. An answered job must include text and one to eight distinct IDs from its assigned evidence. `insufficient_evidence` can originate from retrieval or from the worker. A worker failure reports `error_code` and `retryable`. The model never supplies the destination URL.

A lease governs the right to publish a result. A disconnected worker can keep computing after expiry, but its old completion cannot overwrite a result from a later lease. Lua can requeue a transient failure before the deadline if attempts remain. The client's request does not need to stay open during inference.

[Contract and JSON examples](https://github.com/AriTeilWork/Company_Brain/blob/main/docs/ask-api.md)

## 21. Python worker and local model

`worker/ollama_worker.py` runs on Python 3.11+ and uses the standard library. `Settings.from_env()` validates the worker's HTTPS origin, Ollama's loopback HTTP address, timeouts, and model name. `Worker()` creates a TLS context, disables proxies for these clients, and rejects redirects. `run_once()` combines claim, inference, and completion. `--once` makes one claim attempt; the continuous worker waits two seconds by default when the queue is empty.

`Worker.infer()` sends a system instruction, the question, passage ID/text pairs, the model name, and a JSON response schema to `POST /api/chat`. Streaming is disabled and temperature is zero. Its time budget is the lower of the configured inference timeout and the remaining lease time after reserving time for result submission. `_validated_answer()` checks the nested JSON, expected fields, and passage IDs. `complete()` submits the validated outcome or a recognised failure with the lease token.

**Ollama** is the local HTTP runtime. **Qwen2.5 3B** is the model loaded by that runtime. The `qwen2.5:3b` tag is about 1.9 GB in the registry and uses Q4_K_M quantization. Download size is different from RAM or VRAM use. Locally it produced structured answers from the compact supplied evidence. The model name is configurable, so the data model is independent of the selected weights.

The checked PC had Ollama **0.40.21** and `qwen2.5:3b` with a digest beginning `357c53fb659c`. Changing the document corpus uses import and retrieval. The application does not fine-tune the model.

[Worker source](https://github.com/AriTeilWork/Company_Brain/blob/main/worker/ollama_worker.py) · [Qwen2.5 Ollama registry entry](https://ollama.com/library/qwen2.5:3b) · [Ollama Chat API](https://docs.ollama.com/api/chat)

## 22. Windows launcher and manual setup

### Configured launcher

`Company Brain Worker.exe` sits beside the checkout. The local packaging source is `Company_Brain/.local/worker-english-build/launcher.py`. It uses Tk for the interface, Paramiko for SSH, and the shared `Worker` implementation. The package includes SSH host-key and worker CA material for verification. Connection credentials are stored with Windows DPAPI in `%LOCALAPPDATA%/CompanyBrainWorker/connection.dat`. With saved settings, opening the launcher starts the session automatically.

`run_session()` opens a verified SSH session and maps a free PC loopback port to `127.0.0.1:443` on the gateway. It checks API health over HTTPS. The launcher finds the model runtime in `Company_Brain/.local/ollama/bin`. It can reuse a ready Ollama on port 11434 or start its own process on a free loopback port with `OLLAMA_NO_CLOUD=1`. The latter was used in the 14 December check, so the port 11434 probe alone did not reflect launcher status.

The UI and logs report Ollama Ready and Worker Running. Stopping the launcher closes its tunnel and stops the Ollama process it started. `worker.log` and `ollama.log` are under `%LOCALAPPDATA%/CompanyBrainWorker`.

### Manual worker from Git

Use separate terminals for the server, tunnel, and worker. Configure Ollama in PowerShell, start it, and pull the model on the first run:

```powershell
$env:OLLAMA_HOST = '127.0.0.1:11434'
$env:OLLAMA_NO_CLOUD = '1'
ollama serve
```

```powershell
ollama pull qwen2.5:3b
```

With the expected SSH host key recorded, open the assigned tunnel. Replace the three placeholders with the assigned values:

```text
ssh -NT -L 127.0.0.1:18443:127.0.0.1:443 -p <SSH_PORT> <USER>@<HOST>
```

Set `COMPANY_BRAIN_WORKER_URL=https://127.0.0.1:18443`, `COMPANY_BRAIN_WORKER_CA_FILE`, `COMPANY_BRAIN_WORKER_TOKEN`, and `OLLAMA_MODEL=qwen2.5:3b` in the worker's environment, then run `python -m worker.ollama_worker` from the repository root. Pulling the model initially requires access to the Ollama registry.

[Manual worker setup](https://github.com/AriTeilWork/Company_Brain/blob/main/worker/README.md)

## 23. Integration checks on 14 December 2026

### Web

| Observation | Evidence |
| --- | --- |
| Launcher | Worker Running, Ollama Ready, successful SSH and HTTPS health checks. Both processes were left running. |
| Model | `qwen2.5:3b` on Ollama `0.40.21`, verified through the loopback API. |
| Inference | Web displayed “Waiting for a worker” and then “Preparing an answer.” The worker logged job `e5993b29-8ac4-4b02-8f5d-cb30d4ca08a1` as `answered`. Ollama recorded a local `POST /api/chat` returning HTTP 200 in 17.35 seconds. |
| Answer | **Office B.** |
| Citation | **GUIDE-101 · v2.0 · Pickup and return**. Clicking it opened a new tab at `#pickup-and-return` with the heading visible. |

**Exact question**

> What location does the Pickup and return section of the current Loan device policy give for loan laptops?

The source gives Office B as the standard weekday pickup location between 08:00 and 16:00 Europe/Helsinki. A duty technician can confirm a separate handover where the agreement permits it. The policy does not confirm that a particular unit is in stock or reserved.

### Desktop 0.1.2

**Exact question**

> What location does the Pickup and return section of the current Loan device policy give for loan laptops?

**Qwen's answer:** Office B.

**Citation behaviour:** Clicking **GUIDE-101 · v2.0 · Pickup and return** in Ask opened **Loan device policy**, version **2.0**, in Desktop's **Support guides** view. The heading **Pickup and return** and the line “The current pickup point is Office B.” were visible immediately.

![Desktop 0.1.2 after opening the Ask citation, showing GUIDE-101 version 2.0, Pickup and return, and Office B](https://github.com/user-attachments/assets/5043c0ba-b570-4732-acbd-c609c7752b10)

### Other checks

The published report links the evening LT-1042 incident on 20 November to agreement `AGR-002-2026B`, page 1, and the after-hours guide `GUIDE-103`. Asking for an available loan laptop's serial number produced `insufficient_evidence`. The direct answer for the current `HD-230` status completed with `attempt=0`. These scenarios exercise a sourced model answer, a fact read directly from the database, and a refusal due to insufficient evidence.

[Pickup and return in the Web guide](http://vamk.net:33022/guides/GUIDE-101?version=2.0#pickup-and-return) · [11 December RAG verification report](https://github.com/AriTeilWork/Company_Brain/blob/main/docs/rag-workflow-verification.md)

## 24. Network protocols, TLS, and authentication

### Public and private connections

- **Public Web:** `http://vamk.net:33022/` serves the SPA and the regular API. `/devices/LT-1042` returned 200 over HTTP.
- **Desktop 0.1.2:** The release uses `https://vamk.net:33022/api/v1/`. The HTTPS listener serves the API; the Web device route returned 404 there. Desktop trusts its embedded public CA certificate and checks the certificate chain, hostname, and validity period. The Desktop package contains the public certificate.
- **Worker:** SSH forwards a PC loopback endpoint to `127.0.0.1:443` on LXC 1. The manual configuration binds `127.0.0.1:18443`; the launcher can use a dynamic local port. The worker verifies the HTTPS certificate using its dedicated CA and the loopback IP SAN, and SSH verifies the gateway host key. Nginx forwards requests from the private TLS listener to FastAPI over internal HTTP.

### Tokens and network boundaries

- **Worker token:** matches a worker ID through `_require_worker()`. The public Nginx site rejects worker routes before they reach FastAPI.
- **Poll token:** permits reading the status and result of one specific job. Knowing its UUID is insufficient.
- **Lease token:** identifies the current processing attempt and accompanies the worker token on completion. A stale attempt cannot overwrite an accepted outcome.
- **Isolation:** Redis binds to LXC 2 loopback, and Ollama binds to PC loopback. Backend connections reach PostgreSQL under the `pg_hba` rule. SCRAM authenticates the password. The checks did not establish that the database connection enforces TLS.
- **Demo access:** the public API allows reading course sample records. TLS protects the Desktop connection and worker tokens protect worker routes. Application-wide sign-in and RBAC are outside the verified access controls. Screen captures and operating notes omit actual secret values.

[Desktop TLS and Nginx changes](https://github.com/AriTeilWork/Company_Brain/pull/142)

## 25. LLM settings and credential storage

| Location | Contents |
| --- | --- |
| `.env.example` | Local backend and Compose template. Ask is disabled by default, the token mapping is empty, and queue settings are documented. |
| `worker/README.md`, `worker/ollama_worker.py` | Example `qwen2.5:3b`, worker environment variables, TLS settings, system prompt, and result schema. Secrets are supplied at runtime. |
| `backend/core/config.py` | `DATABASE_URL`, `ASK_ENABLED`, `ASK_REDIS_URL`, `ASK_WORKER_TOKENS`, `ASK_LEASE_SECONDS`, `ASK_MAX_ATTEMPTS`, `ASK_JOB_TIMEOUT_SECONDS`, and `ASK_RESULT_TTL_SECONDS`. |
| Local workspace `.env` | Manual launch settings. It can hold actual SSH and worker credentials and is kept out of public documentation. |
| `/etc/company-brain/backend.env` | Live FastAPI settings, loaded by systemd from a root-owned file. |
| `%LOCALAPPDATA%/CompanyBrainWorker/connection.dat` | DPAPI-protected Windows launcher settings. The launcher can use these independently of the manual `.env`. |
| `.local/ollama/models` | Local model manifests and weights. |
| `deploy/nginx/company-brain-desktop-ca.pem` | Desktop CA's public certificate. Private keys are stored separately. |

Git contains the integration code, prompt, schema, example model tag, default network settings, and queue settings. The checked origin history contained no committed `.env`, `.key`, `.pfx`, or `privkey` matching the paths checked. The text scan of **703 reachable Git blobs** found no match for the current worker token, current SSH password, or a private-key block. That scope covers the checked refs and values. It cannot establish the content of deleted refs, binary attachments, or old credentials.

[Environment template](https://github.com/AriTeilWork/Company_Brain/blob/main/.env.example) · [FastAPI settings](https://github.com/AriTeilWork/Company_Brain/blob/main/backend/core/config.py)

## 26. CI/CD and deployment

| Workflow | Checks and deployment target |
| --- | --- |
| `.github/workflows/backend.yml` | Pytest with PostgreSQL 17 and Redis, plus a Docker build and container tests. A passing applicable `main` run deploys the tested revision to LXC 2. |
| `.github/workflows/web.yml` | `npm ci`, lint, TypeScript checks, tests, and Vite build. Deploys the checked Web artifact to LXC 1. |
| `.github/workflows/worker.yml` | Python unittest checks. The workflow tests the worker; runtime stays on the team PC. |

Deployments follow eligible pushes to `main` through path filters, or manual dispatch on `main`. The `production` environment is restricted to that branch. The two LXC targets use separate SSH credentials and pinned host keys. Web and backend versions can differ because their code and path filters are independent.

```mermaid
flowchart TD
    PR["Pull request"] --> Checks["Component CI"]
    Checks --> Merge["Merge into main"]
    Merge --> Paths{"Changed paths"}
    Paths -->|"backend"| B["pytest + Docker tests"]
    Paths -->|"web"| W["npm checks + Vite build"]
    Paths -->|"worker"| P["Python unit tests"]
    B --> L2["LXC 2: fast-forward, dependencies, Alembic, restart"]
    W --> L1["LXC 1: stage archive, swap active symlink, smoke test"]
    L2 --> Health["Verify FastAPI health through Nginx"]
    L1 --> Smoke["Verify homepage, SPA route, and API health"]
    Smoke -->|"failure"| Rollback["Restore previous Web symlink"]
```

**Backend rollout.** `deploy/backend/deploy.sh` takes a full SHA, verifies a clean `main` checkout, confirms that the revision is on remote `main` and that the update can fast-forward, and uses `flock` to serialize deployment. It installs dependencies, invokes Alembic as the backend account with the backend environment, restarts the unit, and checks health through the gateway. Backend rollback requires verifying compatibility with the current schema; the script does not automatically roll back the backend.

**Web rollout.** The workflow copies the archive over SSH/SCP, stages it in a new release directory, checks `index.html`, and atomically replaces the live symlink. It then checks the homepage, an SPA route, and proxied backend health. On a failed smoke test it restores the prior pointer. A regular Web rollout leaves Nginx routing rules alone.

**Verified runs.** Backend run [48990322959](https://github.com/AriTeilWork/Company_Brain/actions/runs/48990322959) deployed `a29017a`. Web run [49012707352](https://github.com/AriTeilWork/Company_Brain/actions/runs/49012707352) deployed `2d46052`. The later Desktop HTTPS merge did not match the backend or Web deployment filters.

[PR #131 — deploy changed components from main](https://github.com/AriTeilWork/Company_Brain/pull/131)

## 27. Operations and service checks

| Location | Check |
| --- | --- |
| Public ingress | `GET /health` checks Nginx. HTTP `GET /devices/LT-1042` checks the SPA fallback. |
| FastAPI | `GET /api/v1/health` checks liveness; `GET /api/v1/devices/LT-1042` also exercises PostgreSQL. |
| LXC 1 | `nginx -t`, `ss -ltn`, `journalctl -u nginx -n 25`, and `readlink -f /var/www/company-brain`. |
| LXC 2 | `systemctl status company-brain-backend`, `journalctl -u company-brain-backend`, `redis-cli PING`, and `git rev-parse HEAD` under the service account. |
| LXC 3 | `pg_lsclusters`, `systemctl status postgresql@17-main`, `SHOW data_directory`, `SHOW listen_addresses`, and `SELECT version_num FROM alembic_version`. |
| Windows worker | The launcher shows Ready/Running. `worker.log` records job completion; `ollama.log` shows startup, model state, and `POST /api/chat`. Use the actual listener if the launcher chose a dynamic port. |

For a gateway 502, verify the upstream app and listener. For Ask 503, check `ASK_ENABLED`, Redis, and SQL retrieval. A 403 on the public worker route is the access rule working; a 401 over the private route indicates a worker authentication issue. For TLS failures, check host time, validity, SAN, CA, and the SSH host key. For inference failures, check model availability, logs, and the lease budget.

The Web rollback switches the symlink back and reruns the health checks. Backend rollback coordinates the Git revision, dependencies, and Alembic schema. The original Nginx settings were backed up before enabling shared HTTP/TLS; validate changes with `nginx -t` before reload. PostgreSQL is the persistent state store, whereas Redis holds transient jobs.

[Deployment procedures](https://github.com/AriTeilWork/Company_Brain/blob/main/docs/deployment.md)

## 28. Local development and tests

1. Copy `.env.example` to a local `.env` and set development database credentials. Compose reaches `db:5432`. Native FastAPI uses the host address, typically localhost.
2. Run `docker compose up --build -d`. For Ask use the `ask` profile, enable `ASK_ENABLED`, and set dedicated worker tokens. Compose does not publish Redis to the host.
3. Run `docker compose exec backend python -m alembic upgrade head`. Check `alembic current` and `python -m database.check`. Import the course pack and passages when testing RAG.
4. For Web, run `npm ci` and `npm run dev` from `web/`. Vite's dev proxy points API calls to the backend. `npm run build` writes `dist`.
5. For Desktop, run `dotnet run --project desktop/CompanyBrain.Client.csproj` with the SDK selected by `desktop/global.json`. The default local endpoint is `http://127.0.0.1:8000/api/v1/`. The worker still needs trusted HTTPS as described in [section 22](#22-windows-launcher-and-manual-setup).

- **Backend:** pytest covers contracts, import, SQL schema, and Redis. PostgreSQL integration tests use environment flags and temporary schemas. Docker testing checks the packaged code.
- **Web:** `npm run lint`, `npm run typecheck`, `npm test`, and `npm run build`. Vitest covers HTTP, guides, Ask, and an integrated technician flow.
- **Desktop:** `dotnet test` covers API, view models, UI and agreements. Smoke tests exercise the backend at the selected base URL.
- **Worker:** `python -m unittest discover -s worker/tests -v` covers the contract, errors, TLS configuration, citations, and time reserved for result submission. A real model is checked through a separate live request.

[Local development environment](https://github.com/AriTeilWork/Company_Brain/blob/main/docs/local-development.md) · [Backend CI](https://github.com/AriTeilWork/Company_Brain/blob/main/.github/workflows/backend.yml)

## 29. Architecture and feature history

| Period | Changes |
| --- | --- |
| 19–26 November | Repository structure, Avalonia prototype, FastAPI foundation, Docker Compose, Nginx gateway, and Debian LXCs. PRs #10, #12, #18, #17, #16, #19, #37, and #53–55. |
| 27 November–3 December | Alembic, models, imports, ticket history, agreements, and guide revisions. The core technician workflow came together. PRs #57–74, #79–84, and #117. |
| 5–9 December | Searchable passages and retrieval, private worker TLS, the Web scaffold, and Web API client. Redis, asynchronous Ask, and leasing followed. PRs #114, #115, #118, #119, #116, and #120–129. |
| 10–11 December | Web/backend auto-deploy, optional operational records, Web history and Markdown, the Ollama worker, Desktop Ask, worker CI, and published verification. PRs #131, #123, #130, #132–135, and issue #99. |
| 12–14 December | Direct ticket status and support for mixed status-and-resolution questions, Web Ask, technician workflow, packaging, branding, and direct Desktop HTTPS in PR #142. |

- #93 created searchable passages, #94 resolved questions against the passages and record context, #95 put inference behind an asynchronous API, #96 added the worker and completion time reservation, and #97/#140 connected Desktop/Web.
- The first worker HTTPS change was `79bb6c0`, reverted in `ee1ce1c` and merged through PR #119. The gateway later gained a separate public Desktop TLS entry point and kept the private worker listener.
- Early backend updates were manual. PR #131 connected passing checks to rollout, checkout update, and Alembic. Deployed revisions for backend and Web can differ.

The appendices cover the whole pinned `main` history, including commits brought in by merges. Wiki notes, Actions, and server journals cover operational events that are separate from source commits.

[History of main](https://github.com/AriTeilWork/Company_Brain/commits/main/) · [PR #119](https://github.com/AriTeilWork/Company_Brain/pull/119) · [PR #137](https://github.com/AriTeilWork/Company_Brain/pull/137)

## 30. Deployment log and verified outcomes

| Date | Verified event |
| --- | --- |
| 26 November | PostgreSQL on LXC 3 started at 09:54 UTC and restarted about a minute later. The project checkout was created on LXC 2. |
| 2 December | The LXC 2 reflog records manual fast-forwards, ending that day at `3e666f5`. The original verification checked all three LXCs. |
| 5–6 December | The gateway gained its private worker TLS site, with tracked configuration in PR #119. |
| 10 December | Backend automation advanced LXC 2 from `3e666f5` to `74b3eb4` and `a3b90e5`. Actions records schema revisions 0047 and 0048 and a passing backend health check. |
| 11 December | Loopback Redis 8.0.2 started. Ask was enabled with a 120-second deadline. Backfill and optional imports prepared evidence. The team checked model inference and recovery after stopping the worker. |
| 12 December | LXC 2 advanced to `a29017a`. Web Ask was merged in `db1ac5c`; the later Web build was deployed from `2d46052`. |
| 13 December | Nginx stream and Desktop TLS went live on the gateway, with a reload at 19:03 UTC. Direct Desktop 0.1.2 worked on Windows and Linux in the release check. |
| 14 December | PR #142 merged to `main` at `398d574`. Live Web and installed Desktop both returned **Office B** and opened the **Pickup and return** section of GUIDE-101 v2.0. |

SSH checks covered the active services and listening sockets, the Nginx and PostgreSQL journals, the backend reflog, and the running version. The database and migration were verified from LXC 2 and on LXC 3. This record covers available service evidence, commits, and Actions; it does not reconstruct the complete hypervisor history or deleted logs.

[Backend rollout](https://github.com/AriTeilWork/Company_Brain/actions/runs/48990322959) · [Web rollout](https://github.com/AriTeilWork/Company_Brain/actions/runs/49012707352) · [PR #142](https://github.com/AriTeilWork/Company_Brain/pull/142)

## Appendix A. File and function index

Every tracked file links to the same pinned revision of main. Python symbols link to their definitions. Test, asset, and client entries link to the complete file.

### Repository root

| File | Functions or purpose |
| --- | --- |
| [.env.example](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/.env.example) | Configuration, asset, script, or component metadata. |
| [.gitignore](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/.gitignore) | Configuration, asset, script, or component metadata. |
| [README.md](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/README.md) | Documentation or a Markdown source file. |
| [docker-compose.yml](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/docker-compose.yml) | Workflow or configuration definition. |

### .github

| File | Functions or purpose |
| --- | --- |
| [.github/workflows/backend.yml](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/.github/workflows/backend.yml) | Workflow or configuration definition. |
| [.github/workflows/web.yml](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/.github/workflows/web.yml) | Workflow or configuration definition. |
| [.github/workflows/worker.yml](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/.github/workflows/worker.yml) | Workflow or configuration definition. |

### backend

| File | Functions or purpose |
| --- | --- |
| [backend/.dockerignore](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/.dockerignore) | Configuration, asset, script, or component metadata. |
| [backend/Dockerfile](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/Dockerfile) | Configuration, asset, script, or component metadata. |
| [backend/README.md](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/README.md) | Documentation or a Markdown source file. |
| [backend/alembic.ini](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/alembic.ini) | Configuration, asset, script, or component metadata. |
| [backend/main.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/main.py) | [root](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/main.py#L25) |
| [backend/pytest.ini](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/pytest.ini) | Configuration, asset, script, or component metadata. |
| [backend/requirements-dev.txt](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/requirements-dev.txt) | Configuration, asset, script, or component metadata. |
| [backend/requirements.txt](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/requirements.txt) | Configuration, asset, script, or component metadata. |

### backend/api

| File | Functions or purpose |
| --- | --- |
| [backend/api/README.md](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/api/README.md) | Documentation or a Markdown source file. |
| [backend/api/__init__.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/api/__init__.py) | Python package module. |
| [backend/api/v1/__init__.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/api/v1/__init__.py) | Python package module. |
| [backend/api/v1/agreements.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/api/v1/agreements.py) | [list_agreements_for_customer](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/api/v1/agreements.py#L26), [get_agreement_pdf_by_id](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/api/v1/agreements.py#L71) |
| [backend/api/v1/ask.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/api/v1/ask.py) | [ErrorResponse](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/api/v1/ask.py#L31), [_require_enabled](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/api/v1/ask.py#L39), [_redis_client](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/api/v1/ask.py#L50), [get_ask_queue](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/api/v1/ask.py#L57), [_require_worker](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/api/v1/ask.py#L69), [_require_poll_token](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/api/v1/ask.py#L81), [submit_question](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/api/v1/ask.py#L96) |
| More definitions in the same file | [poll_question](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/api/v1/ask.py#L124), [claim_job](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/api/v1/ask.py#L146), [complete_job](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/api/v1/ask.py#L168) |
| [backend/api/v1/customers.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/api/v1/customers.py) | [list_customers](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/api/v1/customers.py#L17), [get_customer_by_id](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/api/v1/customers.py#L52), [list_customer_devices_by_id](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/api/v1/customers.py#L76) |
| [backend/api/v1/devices.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/api/v1/devices.py) | [get_device_by_id](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/api/v1/devices.py#L27) |
| [backend/api/v1/guides.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/api/v1/guides.py) | [list_guides](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/api/v1/guides.py#L22), [get_guide_by_id](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/api/v1/guides.py#L43) |
| [backend/api/v1/health.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/api/v1/health.py) | [get_health](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/api/v1/health.py#L9) |
| [backend/api/v1/operational_evidence.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/api/v1/operational_evidence.py) | [get_inventory_observation](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/api/v1/operational_evidence.py#L17), [get_shift_handover](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/api/v1/operational_evidence.py#L29) |
| [backend/api/v1/tickets.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/api/v1/tickets.py) | [_not_found](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/api/v1/tickets.py#L16), [_page](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/api/v1/tickets.py#L25), [list_tickets_for_customer](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/api/v1/tickets.py#L42), [list_tickets_for_device](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/api/v1/tickets.py#L58), [get_ticket_by_id](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/api/v1/tickets.py#L74) |

### backend/commands

| File | Functions or purpose |
| --- | --- |
| [backend/commands/README.md](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/commands/README.md) | Documentation or a Markdown source file. |
| [backend/commands/__init__.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/commands/__init__.py) | Python package module. |
| [backend/commands/backfill_source_passages.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/commands/backfill_source_passages.py) | [main](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/commands/backfill_source_passages.py#L10) |
| [backend/commands/import_agreements.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/commands/import_agreements.py) | [main](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/commands/import_agreements.py#L13) |
| [backend/commands/import_customers.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/commands/import_customers.py) | [main](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/commands/import_customers.py#L13) |
| [backend/commands/import_devices.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/commands/import_devices.py) | [main](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/commands/import_devices.py#L13) |
| [backend/commands/import_guides.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/commands/import_guides.py) | [main](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/commands/import_guides.py#L13) |
| [backend/commands/import_operational_evidence.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/commands/import_operational_evidence.py) | [main](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/commands/import_operational_evidence.py#L11) |
| [backend/commands/import_tickets.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/commands/import_tickets.py) | [main](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/commands/import_tickets.py#L17) |

### backend/core

| File | Functions or purpose |
| --- | --- |
| [backend/core/README.md](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/core/README.md) | Documentation or a Markdown source file. |
| [backend/core/config.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/core/config.py) | [Settings](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/core/config.py#L26), [get_settings](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/core/config.py#L58), [AskSettings](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/core/config.py#L68), [get_ask_settings](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/core/config.py#L98) |

### backend/database

| File | Functions or purpose |
| --- | --- |
| [backend/database/README.md](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/database/README.md) | Documentation or a Markdown source file. |
| [backend/database/__init__.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/database/__init__.py) | Python package module. |
| [backend/database/base.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/database/base.py) | [Base](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/database/base.py#L4) |
| [backend/database/check.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/database/check.py) | [main](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/database/check.py#L8) |
| [backend/database/session.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/database/session.py) | [get_engine](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/database/session.py#L13), [get_session_factory](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/database/session.py#L22), [get_session](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/database/session.py#L27) |

### backend/migrations

| File | Functions or purpose |
| --- | --- |
| [backend/migrations/env.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/migrations/env.py) | [run_migrations_offline](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/migrations/env.py#L16), [run_migrations_online](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/migrations/env.py#L28) |
| [backend/migrations/script.py.mako](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/migrations/script.py.mako) | Configuration, asset, script, or component metadata. |
| [backend/migrations/versions/0001_initialize_migrations.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/migrations/versions/0001_initialize_migrations.py) | [upgrade](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/migrations/versions/0001_initialize_migrations.py#L9), [downgrade](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/migrations/versions/0001_initialize_migrations.py#L13) |
| [backend/migrations/versions/0036_customers.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/migrations/versions/0036_customers.py) | [upgrade](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/migrations/versions/0036_customers.py#L10), [downgrade](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/migrations/versions/0036_customers.py#L25) |
| [backend/migrations/versions/0038_support_agreements.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/migrations/versions/0038_support_agreements.py) | [upgrade](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/migrations/versions/0038_support_agreements.py#L12), [downgrade](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/migrations/versions/0038_support_agreements.py#L46) |
| [backend/migrations/versions/0040_agreement_customer_index.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/migrations/versions/0040_agreement_customer_index.py) | [upgrade](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/migrations/versions/0040_agreement_customer_index.py#L14), [downgrade](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/migrations/versions/0040_agreement_customer_index.py#L18) |
| [backend/migrations/versions/0041_support_tickets.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/migrations/versions/0041_support_tickets.py) | [upgrade](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/migrations/versions/0041_support_tickets.py#L14), [downgrade](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/migrations/versions/0041_support_tickets.py#L48) |
| [backend/migrations/versions/0043_ticket_history_indexes.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/migrations/versions/0043_ticket_history_indexes.py) | [upgrade](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/migrations/versions/0043_ticket_history_indexes.py#L17), [downgrade](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/migrations/versions/0043_ticket_history_indexes.py#L22) |
| [backend/migrations/versions/0044_support_guide_revisions.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/migrations/versions/0044_support_guide_revisions.py) | [upgrade](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/migrations/versions/0044_support_guide_revisions.py#L12), [downgrade](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/migrations/versions/0044_support_guide_revisions.py#L40) |
| [backend/migrations/versions/0045_devices.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/migrations/versions/0045_devices.py) | [upgrade](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/migrations/versions/0045_devices.py#L12), [downgrade](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/migrations/versions/0045_devices.py#L46) |
| [backend/migrations/versions/0046_guide_search.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/migrations/versions/0046_guide_search.py) | [upgrade](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/migrations/versions/0046_guide_search.py#L15), [downgrade](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/migrations/versions/0046_guide_search.py#L25) |
| [backend/migrations/versions/0047_source_passages.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/migrations/versions/0047_source_passages.py) | [upgrade](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/migrations/versions/0047_source_passages.py#L27), [downgrade](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/migrations/versions/0047_source_passages.py#L74) |
| [backend/migrations/versions/0048_operational_evidence.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/migrations/versions/0048_operational_evidence.py) | [upgrade](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/migrations/versions/0048_operational_evidence.py#L10), [downgrade](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/migrations/versions/0048_operational_evidence.py#L35) |

### backend/models

| File | Functions or purpose |
| --- | --- |
| [backend/models/__init__.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/models/__init__.py) | Python package module. |
| [backend/models/customer.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/models/customer.py) | [Customer](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/models/customer.py#L7) |
| [backend/models/device.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/models/device.py) | [Device](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/models/device.py#L7) |
| [backend/models/operational_evidence.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/models/operational_evidence.py) | [LoanInventoryObservation](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/models/operational_evidence.py#L9), [ShiftHandover](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/models/operational_evidence.py#L21) |
| [backend/models/source_passage.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/models/source_passage.py) | [GuidePassage](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/models/source_passage.py#L31), [AgreementPassage](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/models/source_passage.py#L59) |
| [backend/models/support_agreement.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/models/support_agreement.py) | [SupportAgreement](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/models/support_agreement.py#L9) |
| [backend/models/support_guide.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/models/support_guide.py) | [SupportGuideRevision](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/models/support_guide.py#L18) |
| [backend/models/support_ticket.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/models/support_ticket.py) | [SupportTicket](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/models/support_ticket.py#L12) |

### backend/schemas

| File | Functions or purpose |
| --- | --- |
| [backend/schemas/README.md](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/schemas/README.md) | Documentation or a Markdown source file. |
| [backend/schemas/__init__.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/schemas/__init__.py) | Python package module. |
| [backend/schemas/agreement.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/schemas/agreement.py) | [AgreementSummary](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/schemas/agreement.py#L6), [AgreementListResponse](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/schemas/agreement.py#L19) |
| [backend/schemas/ask.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/schemas/ask.py) | [AskQuestion](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/schemas/ask.py#L13), [AskAccepted](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/schemas/ask.py#L22), [Citation](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/schemas/ask.py#L27), [RetrievalIssue](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/schemas/ask.py#L39), [JobStatus](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/schemas/ask.py#L44), [AskPending](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/schemas/ask.py#L49), [AskAnswered](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/schemas/ask.py#L53) |
| More definitions in the same file | [AskInsufficientEvidence](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/schemas/ask.py#L59), [AskFailed](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/schemas/ask.py#L64), [WorkerPassage](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/schemas/ask.py#L75), [WorkerJob](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/schemas/ask.py#L80), [WorkerOutcome](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/schemas/ask.py#L89), [WorkerAnswer](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/schemas/ask.py#L93), [WorkerInsufficientEvidence](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/schemas/ask.py#L106) |
| More definitions in the same file | [WorkerFailure](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/schemas/ask.py#L110) |
| [backend/schemas/customer.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/schemas/customer.py) | [CustomerResponse](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/schemas/customer.py#L4), [CustomerSearchResponse](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/schemas/customer.py#L13) |
| [backend/schemas/device.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/schemas/device.py) | [DeviceCustomerSummary](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/schemas/device.py#L4), [DeviceResponse](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/schemas/device.py#L11), [CustomerDeviceResponse](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/schemas/device.py#L22), [CustomerDeviceListResponse](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/schemas/device.py#L34) |
| [backend/schemas/guide.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/schemas/guide.py) | [GuideSummary](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/schemas/guide.py#L6), [GuideDetail](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/schemas/guide.py#L16), [GuideSearchResponse](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/schemas/guide.py#L20) |
| [backend/schemas/health.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/schemas/health.py) | [HealthResponse](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/schemas/health.py#L6) |
| [backend/schemas/ticket.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/schemas/ticket.py) | [TicketSummary](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/schemas/ticket.py#L6), [TicketDetail](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/schemas/ticket.py#L22), [TicketListResponse](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/schemas/ticket.py#L32) |

### backend/services

| File | Functions or purpose |
| --- | --- |
| [backend/services/README.md](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/README.md) | Documentation or a Markdown source file. |
| [backend/services/__init__.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/__init__.py) | Python package module. |
| [backend/services/agreement_import.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/agreement_import.py) | [AgreementImportError](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/agreement_import.py#L31), [AgreementRecord](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/agreement_import.py#L42), [AgreementImportResult](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/agreement_import.py#L53), [read_agreement_pack](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/agreement_import.py#L60), [_read_records](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/agreement_import.py#L77), [_parse_date](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/agreement_import.py#L134), [_read_pdf](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/agreement_import.py#L144) |
| More definitions in the same file | [_validate_headers](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/agreement_import.py#L167), [upsert_agreements](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/agreement_import.py#L180), [import_agreements](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/agreement_import.py#L236) |
| [backend/services/agreement_service.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/agreement_service.py) | [list_customer_agreements](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/agreement_service.py#L20), [get_agreement_pdf](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/agreement_service.py#L48), [find_applicable_agreements](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/agreement_service.py#L55) |
| [backend/services/ask_queue.lua](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/ask_queue.lua) | Configuration, asset, script, or component metadata. |
| [backend/services/ask_queue.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/ask_queue.py) | [token_digest](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/ask_queue.py#L19), [AskQueue](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/ask_queue.py#L23), [AskQueue.submit](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/ask_queue.py#L31), [AskQueue.poll](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/ask_queue.py#L63), [AskQueue.claim](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/ask_queue.py#L70), [AskQueue.complete](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/ask_queue.py#L87) |
| [backend/services/customer_import.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/customer_import.py) | [CustomerImportError](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/customer_import.py#L15), [CustomerRecord](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/customer_import.py#L26), [CustomerImportResult](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/customer_import.py#L34), [read_customer_csv](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/customer_import.py#L40), [_read_records](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/customer_import.py#L61), [_validate_headers](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/customer_import.py#L91), [upsert_customers](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/customer_import.py#L105) |
| More definitions in the same file | [import_customers](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/customer_import.py#L136) |
| [backend/services/customer_service.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/customer_service.py) | [search_customers](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/customer_service.py#L10), [get_customer](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/customer_service.py#L44) |
| [backend/services/device_import.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/device_import.py) | [DeviceImportError](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/device_import.py#L27), [DeviceRecord](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/device_import.py#L38), [DeviceImportResult](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/device_import.py#L51), [read_device_csv](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/device_import.py#L57), [_read_records](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/device_import.py#L68), [_validate_headers](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/device_import.py#L109), [upsert_devices](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/device_import.py#L122) |
| More definitions in the same file | [import_devices](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/device_import.py#L175) |
| [backend/services/device_service.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/device_service.py) | [list_customer_devices](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/device_service.py#L8), [get_device](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/device_service.py#L31) |
| [backend/services/evidence_retrieval.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/evidence_retrieval.py) | [RecordReference](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/evidence_retrieval.py#L84), [EvidencePassage](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/evidence_retrieval.py#L91), [EvidenceIssue](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/evidence_retrieval.py#L106), [EvidenceResult](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/evidence_retrieval.py#L112), [_SearchPart](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/evidence_retrieval.py#L121), [_SearchPart.tsquery](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/evidence_retrieval.py#L126), [_helsinki_date](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/evidence_retrieval.py#L132) |
| More definitions in the same file | [_question_date](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/evidence_retrieval.py#L140), [_explicit_id](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/evidence_retrieval.py#L152), [_resolve_identifiers](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/evidence_retrieval.py#L165), [_ticket_source_url](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/evidence_retrieval.py#L197), [_resolve_ticket](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/evidence_retrieval.py#L201), [_search_parts](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/evidence_retrieval.py#L216), [guide_passage_matches](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/evidence_retrieval.py#L263) |
| More definitions in the same file | [agreement_passage_matches](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/evidence_retrieval.py#L283), [_guide_evidence](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/evidence_retrieval.py#L295), [_agreement_evidence](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/evidence_retrieval.py#L303), [_record_passages](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/evidence_retrieval.py#L311), [_select_passages](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/evidence_retrieval.py#L357), [retrieve_evidence](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/evidence_retrieval.py#L370) |
| [backend/services/guide_import.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/guide_import.py) | [GuideImportError](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/guide_import.py#L41), [GuideRecord](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/guide_import.py#L52), [GuideImportResult](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/guide_import.py#L64), [resolve_guides_dir](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/guide_import.py#L71), [read_guides](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/guide_import.py#L78), [_read_guide](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/guide_import.py#L99), [_required_text](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/guide_import.py#L150) |
| More definitions in the same file | [_optional_date](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/guide_import.py#L159), [_reject_duplicates](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/guide_import.py#L179), [_link_urls](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/guide_import.py#L202), [find_unresolved_links](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/guide_import.py#L213), [upsert_guides](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/guide_import.py#L236), [_reject_ambiguous_published](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/guide_import.py#L285), [import_guides](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/guide_import.py#L311) |
| [backend/services/guide_markdown.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/guide_markdown.py) | [_GuideMarkdownRenderer](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/guide_markdown.py#L9), [_GuideMarkdownRenderer._resolve](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/guide_markdown.py#L21), [_GuideMarkdownRenderer.link](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/guide_markdown.py#L41), [_GuideMarkdownRenderer.image](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/guide_markdown.py#L49), [_GuideMarkdownRenderer.render_referrences](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/guide_markdown.py#L52), [render_guide_markdown](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/guide_markdown.py#L56) |
| [backend/services/guide_service.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/guide_service.py) | [guide_reference_date](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/guide_service.py#L12), [_eligible_on](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/guide_service.py#L16), [current_guide_revisions](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/guide_service.py#L24), [search_guides](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/guide_service.py#L40), [get_guide](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/guide_service.py#L72), [guide_ids_by_source_path](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/guide_service.py#L88) |
| [backend/services/operational_evidence.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/operational_evidence.py) | [_helsinki_day_bounds](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/operational_evidence.py#L14), [find_inventory_observations](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/operational_evidence.py#L19), [find_handover](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/operational_evidence.py#L44), [operational_source_url](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/operational_evidence.py#L52), [helsinki_timestamp](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/operational_evidence.py#L56), [inventory_text](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/operational_evidence.py#L60), [handover_text](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/operational_evidence.py#L69) |
| [backend/services/operational_evidence_import.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/operational_evidence_import.py) | [OperationalEvidenceImportError](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/operational_evidence_import.py#L23), [OperationalEvidenceImportResult](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/operational_evidence_import.py#L28), [_read_inventory](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/operational_evidence_import.py#L35), [_read_handover](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/operational_evidence_import.py#L72), [import_operational_evidence](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/operational_evidence_import.py#L115) |
| [backend/services/passage_extraction.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/passage_extraction.py) | [GuideSection](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/passage_extraction.py#L34), [AgreementExtraction](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/passage_extraction.py#L41), [_blocks](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/passage_extraction.py#L47), [_decode_entity](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/passage_extraction.py#L55), [_inline_text](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/passage_extraction.py#L62), [_block_text](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/passage_extraction.py#L77), [_heading_slug](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/passage_extraction.py#L87) |
| More definitions in the same file | [split_guide_passages](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/passage_extraction.py#L102), [extract_agreement_passages](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/passage_extraction.py#L144) |
| [backend/services/source_passage_service.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/source_passage_service.py) | [replace_guide_passages](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/source_passage_service.py#L12), [replace_agreement_passages](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/source_passage_service.py#L32), [SourcePassageBackfillResult](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/source_passage_service.py#L46), [backfill_source_passages](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/source_passage_service.py#L52) |
| [backend/services/ticket_import.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/ticket_import.py) | [TicketImportError](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/ticket_import.py#L31), [TicketRecord](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/ticket_import.py#L48), [TicketImportResult](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/ticket_import.py#L60), [resolve_tickets_path](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/ticket_import.py#L66), [read_tickets](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/ticket_import.py#L73), [_parse_record](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/ticket_import.py#L107), [_parse_timestamp](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/ticket_import.py#L149) |
| More definitions in the same file | [ticket_reference_error](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/ticket_import.py#L161), [upsert_tickets](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/ticket_import.py#L184), [_same_value](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/ticket_import.py#L232), [import_tickets](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/ticket_import.py#L241) |
| [backend/services/ticket_service.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/ticket_service.py) | [_ticket_page](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/ticket_service.py#L10), [list_customer_tickets](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/ticket_service.py#L24), [list_device_tickets](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/ticket_service.py#L33), [get_ticket](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/services/ticket_service.py#L42) |

### backend/tests

| File | Functions or purpose |
| --- | --- |
| [backend/tests/conftest.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/tests/conftest.py) | Automated tests. |
| [backend/tests/test_agreement_import.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/tests/test_agreement_import.py) | Automated tests. |
| [backend/tests/test_agreement_import_postgresql.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/tests/test_agreement_import_postgresql.py) | Automated tests. |
| [backend/tests/test_agreements_api.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/tests/test_agreements_api.py) | Automated tests. |
| [backend/tests/test_ask_api.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/tests/test_ask_api.py) | Automated tests. |
| [backend/tests/test_customer_detail.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/tests/test_customer_detail.py) | Automated tests. |
| [backend/tests/test_customer_devices.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/tests/test_customer_devices.py) | Automated tests. |
| [backend/tests/test_customer_import.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/tests/test_customer_import.py) | Automated tests. |
| [backend/tests/test_customer_import_postgresql.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/tests/test_customer_import_postgresql.py) | Automated tests. |
| [backend/tests/test_customer_migration.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/tests/test_customer_migration.py) | Automated tests. |
| [backend/tests/test_customers.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/tests/test_customers.py) | Automated tests. |
| [backend/tests/test_database.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/tests/test_database.py) | Automated tests. |
| [backend/tests/test_device_detail.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/tests/test_device_detail.py) | Automated tests. |
| [backend/tests/test_device_import.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/tests/test_device_import.py) | Automated tests. |
| [backend/tests/test_device_import_postgresql.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/tests/test_device_import_postgresql.py) | Automated tests. |
| [backend/tests/test_device_migration.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/tests/test_device_migration.py) | Automated tests. |
| [backend/tests/test_evidence_retrieval_postgresql.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/tests/test_evidence_retrieval_postgresql.py) | Automated tests. |
| [backend/tests/test_guide_import.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/tests/test_guide_import.py) | Automated tests. |
| [backend/tests/test_guide_import_postgresql.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/tests/test_guide_import_postgresql.py) | Automated tests. |
| [backend/tests/test_guides.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/tests/test_guides.py) | Automated tests. |
| [backend/tests/test_health.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/tests/test_health.py) | Automated tests. |
| [backend/tests/test_migrations.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/tests/test_migrations.py) | Automated tests. |
| [backend/tests/test_passage_extraction.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/tests/test_passage_extraction.py) | Automated tests. |
| [backend/tests/test_postgresql.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/tests/test_postgresql.py) | Automated tests. |
| [backend/tests/test_source_passages_postgresql.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/tests/test_source_passages_postgresql.py) | Automated tests. |
| [backend/tests/test_support_agreement_migration.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/tests/test_support_agreement_migration.py) | Automated tests. |
| [backend/tests/test_support_guide_migration.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/tests/test_support_guide_migration.py) | Automated tests. |
| [backend/tests/test_support_ticket_migration.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/tests/test_support_ticket_migration.py) | Automated tests. |
| [backend/tests/test_ticket_import.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/tests/test_ticket_import.py) | Automated tests. |
| [backend/tests/test_ticket_import_postgresql.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/tests/test_ticket_import_postgresql.py) | Automated tests. |
| [backend/tests/test_tickets_api.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/tests/test_tickets_api.py) | Automated tests. |

### backend/tests/fixtures

| File | Functions or purpose |
| --- | --- |
| [backend/tests/fixtures/customers.csv](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/tests/fixtures/customers.csv) | Course-data fixture used by tests. |
| [backend/tests/fixtures/devices.csv](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/tests/fixtures/devices.csv) | Course-data fixture used by tests. |
| [backend/tests/fixtures/guides/archive/loan-device-policy-v1.md](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/tests/fixtures/guides/archive/loan-device-policy-v1.md) | Course-data fixture used by tests. |
| [backend/tests/fixtures/guides/current/after-hours-support.md](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/tests/fixtures/guides/current/after-hours-support.md) | Course-data fixture used by tests. |
| [backend/tests/fixtures/guides/current/device-replacement.md](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/tests/fixtures/guides/current/device-replacement.md) | Course-data fixture used by tests. |
| [backend/tests/fixtures/guides/current/laptop-will-not-start.md](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/tests/fixtures/guides/current/laptop-will-not-start.md) | Course-data fixture used by tests. |
| [backend/tests/fixtures/guides/current/loan-device-policy-v2.md](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/tests/fixtures/guides/current/loan-device-policy-v2.md) | Course-data fixture used by tests. |
| [backend/tests/fixtures/guides/current/sign-in-and-mfa.md](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/tests/fixtures/guides/current/sign-in-and-mfa.md) | Course-data fixture used by tests. |
| [backend/tests/fixtures/guides/current/ticket-handover.md](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/tests/fixtures/guides/current/ticket-handover.md) | Course-data fixture used by tests. |
| [backend/tests/fixtures/guides/drafts/loan-device-policy-v3.md](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/tests/fixtures/guides/drafts/loan-device-policy-v3.md) | Course-data fixture used by tests. |
| [backend/tests/fixtures/operational-evidence/optional/loan-inventory.csv](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/tests/fixtures/operational-evidence/optional/loan-inventory.csv) | Course-data fixture used by tests. |
| [backend/tests/fixtures/operational-evidence/optional/shift-handover-2026-11-20.txt](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/tests/fixtures/operational-evidence/optional/shift-handover-2026-11-20.txt) | Course-data fixture used by tests. |
| [backend/tests/fixtures/support-tickets.json](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/backend/tests/fixtures/support-tickets.json) | Course-data fixture used by tests. |

### deploy/backend

| File | Functions or purpose |
| --- | --- |
| [deploy/backend/deploy.sh](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/deploy/backend/deploy.sh) | Configuration, asset, script, or component metadata. |

### deploy/nginx

| File | Functions or purpose |
| --- | --- |
| [deploy/nginx/company-brain-desktop-ca.pem](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/deploy/nginx/company-brain-desktop-ca.pem) | Public CA certificate. |
| [deploy/nginx/company-brain-desktop-https.conf.example](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/deploy/nginx/company-brain-desktop-https.conf.example) | Configuration, asset, script, or component metadata. |
| [deploy/nginx/company-brain-https.conf.example](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/deploy/nginx/company-brain-https.conf.example) | Configuration, asset, script, or component metadata. |
| [deploy/nginx/company-brain-stream.conf.example](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/deploy/nginx/company-brain-stream.conf.example) | Configuration, asset, script, or component metadata. |
| [deploy/nginx/company-brain.conf](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/deploy/nginx/company-brain.conf) | Configuration, asset, script, or component metadata. |

### deploy/systemd

| File | Functions or purpose |
| --- | --- |
| [deploy/systemd/company-brain-backend.service](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/deploy/systemd/company-brain-backend.service) | Configuration, asset, script, or component metadata. |

### desktop/.vscode

| File | Functions or purpose |
| --- | --- |
| [desktop/.vscode/extensions.json](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/desktop/.vscode/extensions.json) | Configuration, asset, script, or component metadata. |
| [desktop/.vscode/launch.json](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/desktop/.vscode/launch.json) | Configuration, asset, script, or component metadata. |
| [desktop/.vscode/settings.json](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/desktop/.vscode/settings.json) | Configuration, asset, script, or component metadata. |
| [desktop/.vscode/tasks.json](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/desktop/.vscode/tasks.json) | Configuration, asset, script, or component metadata. |

### desktop/Api

| File | Functions or purpose |
| --- | --- |
| [desktop/Api/AgreementDocumentStore.cs](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/desktop/Api/AgreementDocumentStore.cs) | Desktop types, API code, or application state. |
| [desktop/Api/ApiClient.cs](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/desktop/Api/ApiClient.cs) | Desktop types, API code, or application state. |
| [desktop/Api/ApiException.cs](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/desktop/Api/ApiException.cs) | Desktop types, API code, or application state. |
| [desktop/Api/ApiSettings.cs](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/desktop/Api/ApiSettings.cs) | Desktop types, API code, or application state. |
| [desktop/Api/AskModels.cs](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/desktop/Api/AskModels.cs) | Desktop types, API code, or application state. |
| [desktop/Api/GuideLinkTarget.cs](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/desktop/Api/GuideLinkTarget.cs) | Desktop types, API code, or application state. |
| [desktop/Api/GuideModels.cs](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/desktop/Api/GuideModels.cs) | Desktop types, API code, or application state. |
| [desktop/Api/ListResponse.cs](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/desktop/Api/ListResponse.cs) | Desktop types, API code, or application state. |
| [desktop/Api/RecordModels.cs](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/desktop/Api/RecordModels.cs) | Desktop types, API code, or application state. |
| [desktop/Api/TicketModels.cs](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/desktop/Api/TicketModels.cs) | Desktop types, API code, or application state. |

### desktop

| File | Functions or purpose |
| --- | --- |
| [desktop/App.axaml](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/desktop/App.axaml) | Avalonia view or its code-behind. |
| [desktop/App.axaml.cs](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/desktop/App.axaml.cs) | Avalonia view or its code-behind. |
| [desktop/CompanyBrain.Client.csproj](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/desktop/CompanyBrain.Client.csproj) | Configuration, asset, script, or component metadata. |
| [desktop/CompanyBrain.Client.sln](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/desktop/CompanyBrain.Client.sln) | Configuration, asset, script, or component metadata. |
| [desktop/Program.cs](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/desktop/Program.cs) | Desktop types, API code, or application state. |
| [desktop/README.md](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/desktop/README.md) | Documentation or a Markdown source file. |
| [desktop/ViewLocator.cs](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/desktop/ViewLocator.cs) | Desktop types, API code, or application state. |
| [desktop/app.manifest](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/desktop/app.manifest) | Configuration, asset, script, or component metadata. |
| [desktop/dotnet.ps1](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/desktop/dotnet.ps1) | Configuration, asset, script, or component metadata. |
| [desktop/global.json](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/desktop/global.json) | Configuration, asset, script, or component metadata. |

### desktop/Assets

| File | Functions or purpose |
| --- | --- |
| [desktop/Assets/Icons/HEROICONS-LICENSE.txt](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/desktop/Assets/Icons/HEROICONS-LICENSE.txt) | UI asset or asset license. |
| [desktop/Assets/Icons/TABLER-LICENSE.txt](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/desktop/Assets/Icons/TABLER-LICENSE.txt) | UI asset or asset license. |
| [desktop/Assets/Icons/book.svg](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/desktop/Assets/Icons/book.svg) | UI asset or asset license. |
| [desktop/Assets/Icons/copy.svg](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/desktop/Assets/Icons/copy.svg) | UI asset or asset license. |
| [desktop/Assets/Icons/device-laptop.svg](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/desktop/Assets/Icons/device-laptop.svg) | UI asset or asset license. |
| [desktop/Assets/Icons/fire.svg](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/desktop/Assets/Icons/fire.svg) | UI asset or asset license. |
| [desktop/Assets/Icons/message-circle.svg](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/desktop/Assets/Icons/message-circle.svg) | UI asset or asset license. |
| [desktop/Assets/Icons/minus.svg](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/desktop/Assets/Icons/minus.svg) | UI asset or asset license. |
| [desktop/Assets/Icons/search.svg](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/desktop/Assets/Icons/search.svg) | UI asset or asset license. |
| [desktop/Assets/Icons/square.svg](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/desktop/Assets/Icons/square.svg) | UI asset or asset license. |
| [desktop/Assets/Icons/users.svg](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/desktop/Assets/Icons/users.svg) | UI asset or asset license. |
| [desktop/Assets/Icons/x.svg](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/desktop/Assets/Icons/x.svg) | UI asset or asset license. |
| [desktop/Assets/company-brain.ico](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/desktop/Assets/company-brain.ico) | UI asset or asset license. |
| [desktop/Assets/company-brain.png](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/desktop/Assets/company-brain.png) | UI asset or asset license. |

### desktop/Packaging

| File | Functions or purpose |
| --- | --- |
| [desktop/Packaging/.gitattributes](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/desktop/Packaging/.gitattributes) | Configuration, asset, script, or component metadata. |
| [desktop/Packaging/CompanyBrain.iss](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/desktop/Packaging/CompanyBrain.iss) | Configuration, asset, script, or component metadata. |
| [desktop/Packaging/build-linux-package.sh](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/desktop/Packaging/build-linux-package.sh) | Configuration, asset, script, or component metadata. |
| [desktop/Packaging/build-release.ps1](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/desktop/Packaging/build-release.ps1) | Configuration, asset, script, or component metadata. |
| [desktop/Packaging/io.github.ariteilwork.CompanyBrain.desktop](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/desktop/Packaging/io.github.ariteilwork.CompanyBrain.desktop) | Configuration, asset, script, or component metadata. |

### desktop/Styles

| File | Functions or purpose |
| --- | --- |
| [desktop/Styles/CompanyBrain.axaml](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/desktop/Styles/CompanyBrain.axaml) | Avalonia view or its code-behind. |
| [desktop/Styles/Icons.axaml](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/desktop/Styles/Icons.axaml) | Avalonia view or its code-behind. |

### desktop/Tests

| File | Functions or purpose |
| --- | --- |
| [desktop/Tests/AgreementFeatureTests.cs](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/desktop/Tests/AgreementFeatureTests.cs) | Automated tests. |
| [desktop/Tests/ApiClientTests.cs](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/desktop/Tests/ApiClientTests.cs) | Automated tests. |
| [desktop/Tests/ApiSettingsTests.cs](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/desktop/Tests/ApiSettingsTests.cs) | Automated tests. |
| [desktop/Tests/AskFeatureTests.cs](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/desktop/Tests/AskFeatureTests.cs) | Automated tests. |
| [desktop/Tests/BackendSmokeTests.cs](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/desktop/Tests/BackendSmokeTests.cs) | Automated tests. |
| [desktop/Tests/CompanyBrain.Client.Tests.csproj](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/desktop/Tests/CompanyBrain.Client.Tests.csproj) | Automated tests. |
| [desktop/Tests/DesktopUiTests.cs](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/desktop/Tests/DesktopUiTests.cs) | Automated tests. |
| [desktop/Tests/GuideFeatureTests.cs](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/desktop/Tests/GuideFeatureTests.cs) | Automated tests. |
| [desktop/Tests/MainViewModelTests.cs](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/desktop/Tests/MainViewModelTests.cs) | Automated tests. |
| [desktop/Tests/RecordFeatureTests.cs](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/desktop/Tests/RecordFeatureTests.cs) | Automated tests. |
| [desktop/Tests/TicketFeatureTests.cs](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/desktop/Tests/TicketFeatureTests.cs) | Automated tests. |
| [desktop/Tests/coverage.runsettings](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/desktop/Tests/coverage.runsettings) | Automated tests. |

### desktop/ViewModels

| File | Functions or purpose |
| --- | --- |
| [desktop/ViewModels/MainViewModel.Agreements.cs](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/desktop/ViewModels/MainViewModel.Agreements.cs) | Desktop types, API code, or application state. |
| [desktop/ViewModels/MainViewModel.Ask.cs](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/desktop/ViewModels/MainViewModel.Ask.cs) | Desktop types, API code, or application state. |
| [desktop/ViewModels/MainViewModel.Records.cs](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/desktop/ViewModels/MainViewModel.Records.cs) | Desktop types, API code, or application state. |
| [desktop/ViewModels/MainViewModel.cs](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/desktop/ViewModels/MainViewModel.cs) | Desktop types, API code, or application state. |
| [desktop/ViewModels/TicketHistoryViewModel.cs](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/desktop/ViewModels/TicketHistoryViewModel.cs) | Desktop types, API code, or application state. |
| [desktop/ViewModels/ViewModelBase.cs](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/desktop/ViewModels/ViewModelBase.cs) | Desktop types, API code, or application state. |

### desktop/Views

| File | Functions or purpose |
| --- | --- |
| [desktop/Views/AskView.axaml](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/desktop/Views/AskView.axaml) | Avalonia view or its code-behind. |
| [desktop/Views/AskView.axaml.cs](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/desktop/Views/AskView.axaml.cs) | Avalonia view or its code-behind. |
| [desktop/Views/CustomersView.axaml](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/desktop/Views/CustomersView.axaml) | Avalonia view or its code-behind. |
| [desktop/Views/CustomersView.axaml.cs](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/desktop/Views/CustomersView.axaml.cs) | Avalonia view or its code-behind. |
| [desktop/Views/DevicesView.axaml](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/desktop/Views/DevicesView.axaml) | Avalonia view or its code-behind. |
| [desktop/Views/DevicesView.axaml.cs](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/desktop/Views/DevicesView.axaml.cs) | Avalonia view or its code-behind. |
| [desktop/Views/GuideMarkdownRenderer.cs](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/desktop/Views/GuideMarkdownRenderer.cs) | Desktop types, API code, or application state. |
| [desktop/Views/GuidesView.axaml](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/desktop/Views/GuidesView.axaml) | Avalonia view or its code-behind. |
| [desktop/Views/GuidesView.axaml.cs](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/desktop/Views/GuidesView.axaml.cs) | Avalonia view or its code-behind. |
| [desktop/Views/MainWindow.axaml](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/desktop/Views/MainWindow.axaml) | Avalonia view or its code-behind. |
| [desktop/Views/MainWindow.axaml.cs](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/desktop/Views/MainWindow.axaml.cs) | Avalonia view or its code-behind. |
| [desktop/Views/TicketDetailPanel.axaml](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/desktop/Views/TicketDetailPanel.axaml) | Avalonia view or its code-behind. |
| [desktop/Views/TicketDetailPanel.axaml.cs](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/desktop/Views/TicketDetailPanel.axaml.cs) | Avalonia view or its code-behind. |
| [desktop/Views/TicketHistoryPanel.axaml](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/desktop/Views/TicketHistoryPanel.axaml) | Avalonia view or its code-behind. |
| [desktop/Views/TicketHistoryPanel.axaml.cs](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/desktop/Views/TicketHistoryPanel.axaml.cs) | Avalonia view or its code-behind. |

### docs

| File | Functions or purpose |
| --- | --- |
| [docs/ask-api.md](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/docs/ask-api.md) | Documentation or a Markdown source file. |
| [docs/deployment.md](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/docs/deployment.md) | Documentation or a Markdown source file. |
| [docs/local-development.md](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/docs/local-development.md) | Documentation or a Markdown source file. |
| [docs/rag-workflow-verification.md](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/docs/rag-workflow-verification.md) | Documentation or a Markdown source file. |
| [docs/repository-structure.md](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/docs/repository-structure.md) | Documentation or a Markdown source file. |

### web

| File | Functions or purpose |
| --- | --- |
| [web/.env.example](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/web/.env.example) | Configuration, asset, script, or component metadata. |
| [web/.gitignore](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/web/.gitignore) | Configuration, asset, script, or component metadata. |
| [web/.nvmrc](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/web/.nvmrc) | Configuration, asset, script, or component metadata. |
| [web/.oxlintrc.json](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/web/.oxlintrc.json) | Configuration, asset, script, or component metadata. |
| [web/README.md](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/web/README.md) | Documentation or a Markdown source file. |
| [web/index.html](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/web/index.html) | Configuration, asset, script, or component metadata. |
| [web/package-lock.json](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/web/package-lock.json) | Configuration, asset, script, or component metadata. |
| [web/package.json](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/web/package.json) | Configuration, asset, script, or component metadata. |
| [web/tsconfig.app.json](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/web/tsconfig.app.json) | Configuration, asset, script, or component metadata. |
| [web/tsconfig.json](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/web/tsconfig.json) | Configuration, asset, script, or component metadata. |
| [web/tsconfig.node.json](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/web/tsconfig.node.json) | Configuration, asset, script, or component metadata. |
| [web/vite.config.ts](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/web/vite.config.ts) | Web types, HTTP calls, or related logic. |

### web/src

| File | Functions or purpose |
| --- | --- |
| [web/src/App.test.tsx](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/web/src/App.test.tsx) | Automated tests. |
| [web/src/App.tsx](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/web/src/App.tsx) | React component, route, or screen state. |
| [web/src/TechnicianWorkflow.test.tsx](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/web/src/TechnicianWorkflow.test.tsx) | Automated tests. |
| [web/src/api/agreements.ts](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/web/src/api/agreements.ts) | Web types, HTTP calls, or related logic. |
| [web/src/api/ask.ts](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/web/src/api/ask.ts) | Web types, HTTP calls, or related logic. |
| [web/src/api/client.test.ts](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/web/src/api/client.test.ts) | Automated tests. |
| [web/src/api/client.ts](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/web/src/api/client.ts) | Web types, HTTP calls, or related logic. |
| [web/src/api/config.ts](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/web/src/api/config.ts) | Web types, HTTP calls, or related logic. |
| [web/src/api/customers.ts](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/web/src/api/customers.ts) | Web types, HTTP calls, or related logic. |
| [web/src/api/devices.ts](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/web/src/api/devices.ts) | Web types, HTTP calls, or related logic. |
| [web/src/api/errorMessage.ts](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/web/src/api/errorMessage.ts) | Web types, HTTP calls, or related logic. |
| [web/src/api/errors.ts](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/web/src/api/errors.ts) | Web types, HTTP calls, or related logic. |
| [web/src/api/guides.ts](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/web/src/api/guides.ts) | Web types, HTTP calls, or related logic. |
| [web/src/api/index.ts](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/web/src/api/index.ts) | Web types, HTTP calls, or related logic. |
| [web/src/api/tickets.ts](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/web/src/api/tickets.ts) | Web types, HTTP calls, or related logic. |
| [web/src/api/types.ts](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/web/src/api/types.ts) | Web types, HTTP calls, or related logic. |
| [web/src/api/useLatestRequest.test.tsx](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/web/src/api/useLatestRequest.test.tsx) | Automated tests. |
| [web/src/api/useLatestRequest.ts](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/web/src/api/useLatestRequest.ts) | Web types, HTTP calls, or related logic. |
| [web/src/assets/HEROICONS-LICENSE.txt](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/web/src/assets/HEROICONS-LICENSE.txt) | Configuration, asset, script, or component metadata. |
| [web/src/assets/company-brain.svg](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/web/src/assets/company-brain.svg) | Configuration, asset, script, or component metadata. |
| [web/src/features/ask/AskPage.test.tsx](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/web/src/features/ask/AskPage.test.tsx) | Automated tests. |
| [web/src/features/ask/AskPage.tsx](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/web/src/features/ask/AskPage.tsx) | React component, route, or screen state. |
| [web/src/features/customers/CustomerDetailPage.test.tsx](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/web/src/features/customers/CustomerDetailPage.test.tsx) | Automated tests. |
| [web/src/features/customers/CustomerDetailPage.tsx](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/web/src/features/customers/CustomerDetailPage.tsx) | React component, route, or screen state. |
| [web/src/features/customers/CustomerSearchPage.test.tsx](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/web/src/features/customers/CustomerSearchPage.test.tsx) | Automated tests. |
| [web/src/features/customers/CustomerSearchPage.tsx](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/web/src/features/customers/CustomerSearchPage.tsx) | React component, route, or screen state. |
| [web/src/features/devices/DeviceLookupPage.test.tsx](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/web/src/features/devices/DeviceLookupPage.test.tsx) | Automated tests. |
| [web/src/features/devices/DeviceLookupPage.tsx](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/web/src/features/devices/DeviceLookupPage.tsx) | React component, route, or screen state. |
| [web/src/features/guides/GuideDetailPage.tsx](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/web/src/features/guides/GuideDetailPage.tsx) | React component, route, or screen state. |
| [web/src/features/guides/GuideMarkdown.tsx](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/web/src/features/guides/GuideMarkdown.tsx) | React component, route, or screen state. |
| [web/src/features/guides/GuideSearchPage.test.tsx](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/web/src/features/guides/GuideSearchPage.test.tsx) | Automated tests. |
| [web/src/features/guides/GuideSearchPage.tsx](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/web/src/features/guides/GuideSearchPage.tsx) | React component, route, or screen state. |
| [web/src/features/guides/guideHeadings.ts](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/web/src/features/guides/guideHeadings.ts) | Web types, HTTP calls, or related logic. |
| [web/src/features/shared/ErrorState.tsx](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/web/src/features/shared/ErrorState.tsx) | React component, route, or screen state. |
| [web/src/features/shared/useResource.ts](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/web/src/features/shared/useResource.ts) | Web types, HTTP calls, or related logic. |
| [web/src/features/tickets/CustomerTickets.test.tsx](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/web/src/features/tickets/CustomerTickets.test.tsx) | Automated tests. |
| [web/src/features/tickets/TicketCitationPage.tsx](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/web/src/features/tickets/TicketCitationPage.tsx) | React component, route, or screen state. |
| [web/src/features/tickets/TicketHistory.tsx](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/web/src/features/tickets/TicketHistory.tsx) | React component, route, or screen state. |
| [web/src/index.css](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/web/src/index.css) | Configuration, asset, script, or component metadata. |
| [web/src/main.tsx](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/web/src/main.tsx) | React component, route, or screen state. |
| [web/src/vite-env.d.ts](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/web/src/vite-env.d.ts) | Web types, HTTP calls, or related logic. |

### worker

| File | Functions or purpose |
| --- | --- |
| [worker/README.md](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/worker/README.md) | Documentation or a Markdown source file. |
| [worker/ollama_worker.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/worker/ollama_worker.py) | [InvalidResponse](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/worker/ollama_worker.py#L41), [RejectRedirects](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/worker/ollama_worker.py#L45), [RejectRedirects.redirect_request](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/worker/ollama_worker.py#L46), [_origin](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/worker/ollama_worker.py#L50), [_seconds](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/worker/ollama_worker.py#L65), [Settings](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/worker/ollama_worker.py#L73), [Settings.from_env](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/worker/ollama_worker.py#L84) |
| More definitions in the same file | [Job](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/worker/ollama_worker.py#L104), [Job.from_response](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/worker/ollama_worker.py#L112), [_post_json](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/worker/ollama_worker.py#L125), [_answer_schema](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/worker/ollama_worker.py#L140), [_validated_answer](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/worker/ollama_worker.py#L163), [_failure](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/worker/ollama_worker.py#L185), [Worker](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/worker/ollama_worker.py#L189) |
| More definitions in the same file | [Worker.claim](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/worker/ollama_worker.py#L197), [Worker.infer](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/worker/ollama_worker.py#L207), [Worker.complete](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/worker/ollama_worker.py#L245), [Worker.run_once](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/worker/ollama_worker.py#L262), [main](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/worker/ollama_worker.py#L270) |
| [worker/tests/test_ollama_worker.py](https://github.com/AriTeilWork/Company_Brain/blob/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2/worker/tests/test_ollama_worker.py) | Automated tests. |

## Appendix B. Complete main history

All commits reachable from the pinned main revision are listed, including individual commits in merged branches. The topological order runs from earlier ancestors to later descendants. Dates, original commit subjects, and authors are taken from Git.

### 2026-11

| Date and commit | Commit subject and author |
| --- | --- |
| 2026-11-19  [c16cce6](https://github.com/AriTeilWork/Company_Brain/commit/c16cce62a65a5ddf0381e2f6dd99b848d1f9da95) | Initial commit  (AriTeil) |
| 2026-11-24  [9e2a97e](https://github.com/AriTeilWork/Company_Brain/commit/9e2a97e6953637540d743d01edd03f23621c4fbb) | Define repository folder structure (#3)  (AriTeil) |
| 2026-11-24  [f4ac7a5](https://github.com/AriTeilWork/Company_Brain/commit/f4ac7a548216f892a04b2998e4d94c1de73ebdc9) | Merge pull request #10 from AriTeilWork/foundation/issue-3-repository-structure  (Jenina) |
| 2026-11-24  [4e74572](https://github.com/AriTeilWork/Company_Brain/commit/4e74572c66d88f1f241add721eaad33b2e49a388) | Implement Avalonia desktop UI mockup (#11)  (AriTeil) |
| 2026-11-25  [ec9c78a](https://github.com/AriTeilWork/Company_Brain/commit/ec9c78a6871eb52cfde72094eff5b4ffa511394a) | Remove UI verification artifacts and source comments  (AriTeil) |
| 2026-11-25  [3ea54ba](https://github.com/AriTeilWork/Company_Brain/commit/3ea54ba210d00413f5ccddaa462bc6275b79bb1d) | Merge pull request #12 from AriTeilWork/11-implement-the-proposed-desktop-ui-mockup-using-avalonia-ui  (Elias Karjalainen) |
| 2026-11-25  [770d772](https://github.com/AriTeilWork/Company_Brain/commit/770d7723eac3514227b0745f8dd33d49753e75ad) | Add modular directory structure for the backend.  (Jenina) |
| 2026-11-25  [5d0882f](https://github.com/AriTeilWork/Company_Brain/commit/5d0882fad58383dc5d9fd8112e98e5a54be0c488) | Merge pull request #18 from AriTeilWork/5-create-backend-package-structure  (AriTeil) |
| 2026-11-25  [9241017](https://github.com/AriTeilWork/Company_Brain/commit/9241017f7c5fb5a9e7d82ae5aeb246ec583afea6) | Initialize FastAPI backend (#4)  (AriTeil) |
| 2026-11-25  [c4eb577](https://github.com/AriTeilWork/Company_Brain/commit/c4eb57756058b61ade58c0d943583a4fa4a8f0d3) | Add Docker Compose development environment (#13)  (EliasKarj) |
| 2026-11-26  [55d21b9](https://github.com/AriTeilWork/Company_Brain/commit/55d21b99ea9db73c726541600d68e25e2786d257) | Merge pull request #17 from AriTeilWork/infra/issue-13-docker-compose  (AriTeil) |
| 2026-11-25  [9f0fb05](https://github.com/AriTeilWork/Company_Brain/commit/9f0fb0528da52cfe2bce2151c2079c7c13df6198) | Add Nginx gateway configuration (#15)  (EliasKarj) |
| 2026-11-26  [52beeca](https://github.com/AriTeilWork/Company_Brain/commit/52beeca1e7b04c166bac86ee4e0cfc44277795d3) | Merge pull request #16 from AriTeilWork/infra/issue-15-nginx-gateway  (AriTeil) |
| 2026-11-26  [a446ec7](https://github.com/AriTeilWork/Company_Brain/commit/a446ec75c0aeb756893f320f7ba3204cbd4db674) | Merge main and resolve README conflict (#19)  (AriTeil) |
| 2026-11-26  [8a21542](https://github.com/AriTeilWork/Company_Brain/commit/8a2154228b197989d037b02ca55a3e05f70a9c08) | Merge pull request #19 from AriTeilWork/4-initialize-fastapi-project  (Elias Karjalainen) |
| 2026-11-26  [d70767a](https://github.com/AriTeilWork/Company_Brain/commit/d70767ab0390bab5be002069144fa11c79ba344e) | Document LXC deployment and add backend systemd unit (#14)  (EliasKarj) |
| 2026-11-26  [cc795b5](https://github.com/AriTeilWork/Company_Brain/commit/cc795b581d47e4a1eedc7bed39cd7886d0b3bed1) | Merge pull request #37 from AriTeilWork/infra/issue-14-containers  (AriTeil) |
| 2026-11-26  [3797653](https://github.com/AriTeilWork/Company_Brain/commit/37976537ec386c915ce8066c48e866ee489408c7) | Add typed backend settings from environment variables (#32)  (EliasKarj) |
| 2026-11-26  [16d3f1a](https://github.com/AriTeilWork/Company_Brain/commit/16d3f1a488e04e00bd26e59d55c7037f095c4a42) | Merge pull request #53 from AriTeilWork/32-configure-backend-environment-settings  (AriTeil) |
| 2026-11-26  [f414774](https://github.com/AriTeilWork/Company_Brain/commit/f41477496bbf97014bbe11d7371db253f2d1984c) | Implemented GET /api/v1/health with a typed HealthResponse schema and registered it with the existing FastAPI app. Updated the backend docs.  (Jenina) |
| 2026-11-26  [4f4441c](https://github.com/AriTeilWork/Company_Brain/commit/4f4441cf334a5ac541ab827680bb73ea8ded3d4b) | Merge pull request #54 from AriTeilWork/6-add-api-health-check-endpoint  (AriTeil) |
| 2026-11-26  [d643200](https://github.com/AriTeilWork/Company_Brain/commit/d64320067810886e7053cf52a01a5358f6aa807e) | Add configurable desktop HTTP client and tests (#47)  (AriTeil) |
| 2026-11-26  [2f4479c](https://github.com/AriTeilWork/Company_Brain/commit/2f4479c23c981d6fc603265fc1a4917611e8abb0) | Merge pull request #55 from AriTeilWork/47-add-configurable-http-access-to-the-desktop-client  (Jenina) |
| 2026-11-26  [fa6dbe6](https://github.com/AriTeilWork/Company_Brain/commit/fa6dbe69502c5a6061853629efaefc79fa48b1d4) | Configure shared SQLAlchemy PostgreSQL sessions (#33)  (AriTeil) |
| 2026-11-26  [df248c9](https://github.com/AriTeilWork/Company_Brain/commit/df248c9556c198e0549f8b20a03989132104ae44) | Merge remote-tracking branch 'origin/33-configure-sqlalchemy-postgresql-sessions' into 34-initialize-alembic-database-migrations  (AriTeil) |
| 2026-11-26  [ee50d41](https://github.com/AriTeilWork/Company_Brain/commit/ee50d4143d0726b95d4d16aa9ef47e9cabd62a55) | Initialize Alembic database migrations (#34)  (AriTeil) |
| 2026-11-27  [9f47323](https://github.com/AriTeilWork/Company_Brain/commit/9f473235ce3088fd2c60b9d527403087065bb016) | Merge pull request #57 from AriTeilWork/34-initialize-alembic-database-migrations  (AriTeil) |
| 2026-11-28  [498a91a](https://github.com/AriTeilWork/Company_Brain/commit/498a91ab7579483b8d3d059b7bf5b3d04d02281d) | Add versioned support guide storage and migration (#44)  (AriTeil) |
| 2026-11-29  [57c513f](https://github.com/AriTeilWork/Company_Brain/commit/57c513f3618232d55e454b471ca0de3fc16d5877) | Merge pull request #59 from AriTeilWork/44-add-versioned-support-guide-storage-and-migration  (AriTeil) |
| 2026-11-28  [f7bdafd](https://github.com/AriTeilWork/Company_Brain/commit/f7bdafd68b5f8918812e275db657dd1e8a37d52a) | Run FastAPI backend in Docker Compose (#35)  (AriTeil) |
| 2026-11-29  [d2551b0](https://github.com/AriTeilWork/Company_Brain/commit/d2551b00284cd26cafa9bbff21bc5233485fb1b0) | Merge pull request #58 from AriTeilWork/35-run-the-fastapi-backend-in-docker-compose  (AriTeil) |
| 2026-11-29  [b06c5c5](https://github.com/AriTeilWork/Company_Brain/commit/b06c5c51c0ba808e075186cc1381cb3dd4854af8) | Set up pytest for backend testing (#7)  (AriTeil) |
| 2026-11-29  [1cb33f3](https://github.com/AriTeilWork/Company_Brain/commit/1cb33f3ce2bb3bdf4a934131d7378002f5619c0f) | Merge pull request #60 from AriTeilWork/7-set-up-pytest  (AriTeil) |
| 2026-11-29  [2a6e482](https://github.com/AriTeilWork/Company_Brain/commit/2a6e482882e54d01fab13b1d4ac7b261952c04a0) | Document complete local development setup (#9)  (AriTeil) |
| 2026-11-30  [98551a3](https://github.com/AriTeilWork/Company_Brain/commit/98551a3de39fe46a8eb5d080e223b4f6849a52ac) | Merge pull request #62 from AriTeilWork/9-document-development-setup-instructions  (Jenina) |
| 2026-11-29  [a000970](https://github.com/AriTeilWork/Company_Brain/commit/a000970ee81770b86afaa485a5e8ec64fb0d2541) | Add customer model and migration (#36)  (AriTeil) |
| 2026-11-29  [ff7cde1](https://github.com/AriTeilWork/Company_Brain/commit/ff7cde1daea609bb59e42997ea5dfde486fe5d64) | Keep customer migration changes focused (#36)  (AriTeil) |
| 2026-11-30  [facb1cd](https://github.com/AriTeilWork/Company_Brain/commit/facb1cdaa22ca2aed906a878d54d5005a9c642fc) | Merge pull request #61 from AriTeilWork/36-add-the-customer-model-and-migration  (Jenina) |
| 2026-11-30  [f15b086](https://github.com/AriTeilWork/Company_Brain/commit/f15b0868d352fc4d8c3526675ebc178456f3b433) | Implemented GET /api/v1/customers with case-insensitive ID/name search, customer_id ordering, validated pagination, and a response containing items, total, limit, and offset. It uses the shared database session, and its parameters and response schema appear in Swagger.  (Jenina) |
| 2026-11-30  [2680599](https://github.com/AriTeilWork/Company_Brain/commit/2680599388b5dfb4499cc5d27b0bd6771e248aec) | Fixed both issues:  (Jenina) |
| 2026-11-30  [543e03d](https://github.com/AriTeilWork/Company_Brain/commit/543e03d2ef055f3fc2e7127098a916e7cef58124) | Added the Docker image build-and-test job to backend.yml, alongside the Python setup and pytest job. Both paths now run on matching pushes and pull requests; the Docker job also verifies the backend image builds successfully.  (Jenina) |
| 2026-11-30  [861a426](https://github.com/AriTeilWork/Company_Brain/commit/861a42672bc0db2edbbb2897252db6012b38df39) | Merge pull request #63 from AriTeilWork/8-create-github-actions-backend-workflow  (AriTeil) |
| 2026-11-30  [6490e52](https://github.com/AriTeilWork/Company_Brain/commit/6490e52d7531098d359bd2723ec76464cd5561a3) | Implemented GET /api/v1/customers/{customer_id} using the shared database session. It returns the four customer fields, responds with HTTP 404 for unknown IDs, and documents both response cases in OpenAPI. Added tests for existing/missing records and the API docs.  (Jenina) |
| 2026-11-30  [d815671](https://github.com/AriTeilWork/Company_Brain/commit/d8156719634a28a1ddc9fb8c1819d13664978149) | Merge pull request #65 from AriTeilWork/27-return-customer-details-by-customer-id  (AriTeil) |
| 2026-11-30  [a55b104](https://github.com/AriTeilWork/Company_Brain/commit/a55b104cf73501f16a3466abd5cc896ae6694ad0) | Merge branch 'main' into 26-search-customers-by-organisation-name-or-customer-id  (Jenina) |
| 2026-11-30  [6e15118](https://github.com/AriTeilWork/Company_Brain/commit/6e15118ff525a8e624145870f1d114d9eeb08427) | Merge branch '26-search-customers-by-organisation-name-or-customer-id' of https://github.com/AriTeilWork/Company_Brain into 26-search-customers-by-organisation-name-or-customer-id  (Jenina) |
| 2026-11-30  [9e42e6f](https://github.com/AriTeilWork/Company_Brain/commit/9e42e6fa0d84a6055025f9238f2d90c9146f892c) | Merge pull request #64 from AriTeilWork/26-search-customers-by-organisation-name-or-customer-id  (AriTeil) |
| 2026-11-30  [90cac83](https://github.com/AriTeilWork/Company_Brain/commit/90cac83a0d02445945f876c60121682b53a09634) | Document backend deployment and migrations (#67)  (EliasKarj) |
| 2026-11-30  [ef6775b](https://github.com/AriTeilWork/Company_Brain/commit/ef6775b57a29ea6f760278fbfec0794df4eb8894) | Merge pull request #68 from AriTeilWork/67-deploy-latest-backend  (Jenina) |
| 2026-11-30  [535f6b2](https://github.com/AriTeilWork/Company_Brain/commit/535f6b241b054c1c54eb95c59aa8bcd03383eb31) | Implemented the customer-linked device registry:  (Jenina) |
| 2026-11-30  [d38ca56](https://github.com/AriTeilWork/Company_Brain/commit/d38ca5653f7a0a1349cfe3cdbe39c5ac70494f51) | Merge pull request #69 from AriTeilWork/28-add-the-laptop-model-and-migration  (Elias Karjalainen) |
| 2026-11-30  [296236d](https://github.com/AriTeilWork/Company_Brain/commit/296236d94dd96fbdc4bebc78203c557cd433a03c) | Add customer CSV import (#25)  (EliasKarj) |
| 2026-11-30  [7da7866](https://github.com/AriTeilWork/Company_Brain/commit/7da786602d8f9d783fd247be42cbe37edde8b3fb) | Reject malformed CSV and add PostgreSQL import tests (#25)  (EliasKarj) |
| 2026-11-30  [ce99a98](https://github.com/AriTeilWork/Company_Brain/commit/ce99a98fa99c2c8f8853688f4c2e06e31b3a8883) | Merge pull request #66 from AriTeilWork/25-import-customer-records-from-csv  (AriTeil) |
| 2026-11-30  [9237402](https://github.com/AriTeilWork/Company_Brain/commit/92374028b1ce84a5ded4eadd685d8b1c7103c254) | docs: present current features and setup clearly  (AriTeil) |
| 2026-11-30  [65e17dc](https://github.com/AriTeilWork/Company_Brain/commit/65e17dc87d9080cc096c3209c68b84667bfe84a9) | docs: restore README before portfolio cleanup  (AriTeil) |
| 2026-11-30  [a8ea6f0](https://github.com/AriTeilWork/Company_Brain/commit/a8ea6f07583b233b427d64265229f9b37b86cf10) | Add current support guide search and detail API (#46)  (AriTeil) |

### 2026-12

| Date and commit | Commit subject and author |
| --- | --- |
| 2026-12-01  [76edd87](https://github.com/AriTeilWork/Company_Brain/commit/76edd87a5a183c1042ffd10ba827c65be8ed5693) | Merge pull request #70 from AriTeilWork/46-search-and-read-current-published-support-guides  (Jenina) |
| 2026-12-01  [0a10e99](https://github.com/AriTeilWork/Company_Brain/commit/0a10e99af4ed28588dfd147e26845337b23f6612) | Implemented GET /api/v1/devices/{device_id}. It returns the laptop fields and a nested customer summary; unknown IDs return 404. Registered the route and added OpenAPI documentation.  (Jenina) |
| 2026-12-01  [9df8c39](https://github.com/AriTeilWork/Company_Brain/commit/9df8c394462322739e9cc30788532be752d218b3) | Fixed: device IDs now use the same path validation as guide IDs, rejecting empty values and NUL bytes before lookup. Added a test confirming %00 returns HTTP 422.  (Jenina) |
| 2026-12-01  [409e749](https://github.com/AriTeilWork/Company_Brain/commit/409e7493e9cb072a418a9690a254ca864a2961ed) | Merge pull request #71 from AriTeilWork/30-look-up-a-laptop-by-device-id  (AriTeil-Yevhenii-Nazarov) |
| 2026-12-01  [6626892](https://github.com/AriTeilWork/Company_Brain/commit/66268922a3340d648833aa6edf415cd695421afd) | Add support agreement model and migration (#38)  (Odinaka Udoezika) |
| 2026-12-02  [20a1237](https://github.com/AriTeilWork/Company_Brain/commit/20a123729c78ebbdb8321defb50a20d334c0d0fe) | Reject whitespace-only support agreement fields  (AriTeil) |
| 2026-12-01  [1829785](https://github.com/AriTeilWork/Company_Brain/commit/18297856f6c78ddb51379b97c129eb390e929c36) | List customer agreements and serve their PDFs (#40)  (Odinaka Udoezika) |
| 2026-12-02  [2645d2f](https://github.com/AriTeilWork/Company_Brain/commit/2645d2f55f05526d565a8568dad9c55080016a03) | Open agreement PDFs for IDs containing slashes  (AriTeil) |
| 2026-12-02  [0c4215a](https://github.com/AriTeilWork/Company_Brain/commit/0c4215a51bb8c25312340b228ae49942105a97ac) | Add support ticket model and migration (#41)  (Odinaka Udoezika) |
| 2026-12-02  [d66cb94](https://github.com/AriTeilWork/Company_Brain/commit/d66cb949224d716ccc5b8e993b894751241a623b) | Add customer/device ticket lists and ticket detail API (#43)  (Odinaka Udoezika) |
| 2026-12-02  [13002ad](https://github.com/AriTeilWork/Company_Brain/commit/13002ade53cc5f788da8bfb8e0764d1675ab2359) | Fix ticket lookup for IDs containing slashes  (AriTeil) |
| 2026-12-02  [d0501dd](https://github.com/AriTeilWork/Company_Brain/commit/d0501ddab82666b30e72d2bcec03e0c591f1cfd7) | Merge pull request #78 from AriTeilWork/feature/43-support-ticket-api  (AriTeil-Yevhenii-Nazarov) |
| 2026-12-02  [29b2003](https://github.com/AriTeilWork/Company_Brain/commit/29b2003b2f853914fb552efbc6942fcc37301705) | Reject whitespace-only support ticket fields  (AriTeil) |
| 2026-12-02  [f465a88](https://github.com/AriTeilWork/Company_Brain/commit/f465a881000af8a4e0f131f9635a79f811ad5b2d) | Merge pull request #77 from AriTeilWork/feature/41-support-ticket-model  (Jenina) |
| 2026-12-02  [c7acb9e](https://github.com/AriTeilWork/Company_Brain/commit/c7acb9e9d53978567067598ff3426f3ea998789f) | Merge pull request #76 from AriTeilWork/feature/40-support-agreement-api  (Jenina) |
| 2026-12-01  [558ae4e](https://github.com/AriTeilWork/Company_Brain/commit/558ae4e1776b930428876584ad8cf0a61a98e585) | Import support agreement metadata and PDFs (#39)  (Odinaka Udoezika) |
| 2026-12-02  [b7df5dc](https://github.com/AriTeilWork/Company_Brain/commit/b7df5dc3bce96c24ac0e85549b280b3a0db8d6c1) | Validate agreement PDFs and calendar dates and report CSV record starts  (AriTeil) |
| 2026-12-02  [bba67f7](https://github.com/AriTeilWork/Company_Brain/commit/bba67f7d5f950ad86beee421315d5c80b7719614) | Merge pull request #75 from AriTeilWork/feature/39-support-agreement-import  (Jenina) |
| 2026-12-01  [09ac18d](https://github.com/AriTeilWork/Company_Brain/commit/09ac18dc63d4c07d29465816bf59bf4a74e1bc2b) | Implemented the CSV importer and explicit command. It validates the documented headers, required fields, statuses, duplicate IDs, and customer references before writing; then it upserts by device_id in one transaction. Re-imports don’t duplicate records, and unlisted devices are preserved.  (Jenina) |
| 2026-12-02  [1861659](https://github.com/AriTeilWork/Company_Brain/commit/1861659a91fb640c69c98a6b6e87b21c902187fd) | Add customer-scoped device listing endpoint  (Jenina) |
| 2026-12-02  [1979dcc](https://github.com/AriTeilWork/Company_Brain/commit/1979dcc64963613b5f0fa4432a91a1680011cb4b) | Fixed the incorrect physical line reporting.  (Jenina) |
| 2026-12-01  [895fd07](https://github.com/AriTeilWork/Company_Brain/commit/895fd0766bbefb951d17fa38f81bf93481e468b9) | Implemented GET /api/v1/customers/{customer_id}/devices with customer scoping, device_id ordering, all device fields/statuses, and pagination (limit 1–100, default 20; offset non-negative, default 0). Existing customers with no devices receive an empty list; unknown customers receive 404.  (Jenina) |
| 2026-12-02  [9c11394](https://github.com/AriTeilWork/Company_Brain/commit/9c11394988dbb049f524649749394b70cd130fcf) | Merge pull request #72 from AriTeilWork/31-list-the-laptops-belonging-to-a-customer  (Elias Karjalainen) |
| 2026-12-02  [859586e](https://github.com/AriTeilWork/Company_Brain/commit/859586ed551853cf93bfb8e51ba7799e28a16be1) | Merge branch 'main' into 29-import-laptop-records-from-csv  (Jenina) |
| 2026-12-02  [614f016](https://github.com/AriTeilWork/Company_Brain/commit/614f0169187676e69820facb1b1d56beec1a1139) | Merge branch '29-import-laptop-records-from-csv' of https://github.com/AriTeilWork/Company_Brain into 29-import-laptop-records-from-csv  (Jenina) |
| 2026-12-02  [cca5506](https://github.com/AriTeilWork/Company_Brain/commit/cca5506b46bd6e1a85bc05d084869689ae3cebfc) | Report the first line of invalid device CSV records  (AriTeil) |
| 2026-12-02  [36f1752](https://github.com/AriTeilWork/Company_Brain/commit/36f1752b068ad5cc79130eddd4448b8d5be6cdce) | Merge pull request #73 from AriTeilWork/29-import-laptop-records-from-csv  (AriTeil-Yevhenii-Nazarov) |
| 2026-12-02  [6f1cc7d](https://github.com/AriTeilWork/Company_Brain/commit/6f1cc7d04513660f3ce8feaf71e7e4dffa45d5a2) | Implemented the Avalonia guide-search and reading experience: API-backed search and pagination, current-guide selection, Markdown formatting, title/version display, loading/empty/error states, and stale-request protection. Internal guide links preserve heading fragments; only HTTPS external links are opened. Updated the desktop README and added focused API, navigation, rendering, and safety tests.  (Jenina) |
| 2026-12-02  [89b95fb](https://github.com/AriTeilWork/Company_Brain/commit/89b95fb7461d14712a4e0326beebf6175d9e2f64) | Keep guide pagination on the submitted query and open local anchors  (AriTeil) |
| 2026-12-02  [8696028](https://github.com/AriTeilWork/Company_Brain/commit/869602856dd56f5293a19a8560c155ab6efc047b) | Merge pull request #79 from AriTeilWork/51-search-support-guides-and-render-their-markdown-content  (AriTeil-Yevhenii-Nazarov) |
| 2026-12-02  [cc33596](https://github.com/AriTeilWork/Company_Brain/commit/cc3359673b16a7f2a9c19377cb56b298fd37921c) | Merge branch 'main' into feature/38-support-agreement-model  (Jenina) |
| 2026-12-02  [6199a12](https://github.com/AriTeilWork/Company_Brain/commit/6199a12c8eaeb4632ca8f38bf6c88b4bb0c24ffa) | Merge pull request #74 from AriTeilWork/feature/38-support-agreement-model  (Jenina) |
| 2026-12-02  [b59a9f5](https://github.com/AriTeilWork/Company_Brain/commit/b59a9f5f906981db7927b054bf6608c0def1812d) | Add support ticket import from JSON (#42)  (EliasKarj) |
| 2026-12-02  [b1b6eb9](https://github.com/AriTeilWork/Company_Brain/commit/b1b6eb914829ce04e616f0cf553376bc4fcd7d70) | Report any unreadable ticket file as an import error  (EliasKarj) |
| 2026-12-02  [f1c5fc8](https://github.com/AriTeilWork/Company_Brain/commit/f1c5fc8fcde5674b6f64c8526cb569f258233b51) | Add Markdown guide import (#45)  (EliasKarj) |
| 2026-12-02  [54e95ad](https://github.com/AriTeilWork/Company_Brain/commit/54e95ad07d92575ee48cbce73ad2eac4e632b29e) | Reject YAML timestamps and guide symlinks outside the guides directory  (EliasKarj) |
| 2026-12-02  [27ba0f7](https://github.com/AriTeilWork/Company_Brain/commit/27ba0f7ccca49e25a57e187c18c040c2fe31993a) | Merge pull request #80 from AriTeilWork/45-import-markdown-guide-versions  (Jenina) |
| 2026-12-02  [faba457](https://github.com/AriTeilWork/Company_Brain/commit/faba45790ce756334111f0effebf5552ec0dfcb8) | Kytke asiakas- ja laitehaut sekä navigointi clientiin (#48)  (EliasKarj) |
| 2026-12-02  [3d47851](https://github.com/AriTeilWork/Company_Brain/commit/3d478519aca8a50df5492d45295ab65db21fd35c) | Clear the customer selection when another or unknown customer is opened  (EliasKarj) |
| 2026-12-02  [0897e94](https://github.com/AriTeilWork/Company_Brain/commit/0897e942d7e04821a2217f38d77af2507cdd8fce) | Merge pull request #81 from AriTeilWork/feature/48-client-customer-device-search  (Jenina) |
| 2026-12-02  [76c2b73](https://github.com/AriTeilWork/Company_Brain/commit/76c2b735787df4ab55f6bb63486b0dea2d01766a) | Merge branch 'main' into feature/42-ticket-import  (Jenina) |
| 2026-12-02  [920c86b](https://github.com/AriTeilWork/Company_Brain/commit/920c86b85d2bd4d562ed1a96732893f8dff3ff96) | Fixed the missing closing code fence in backend/README.md. git diff --check passes.  (Jenina) |
| 2026-12-02  [3e666f5](https://github.com/AriTeilWork/Company_Brain/commit/3e666f5ce2373baef3aeaa74c9ff00747388f8ab) | Merge pull request #82 from AriTeilWork/feature/42-ticket-import  (Jenina) |
| 2026-12-02  [c17c84c](https://github.com/AriTeilWork/Company_Brain/commit/c17c84c85e3d145d2bcdf039b2ccaaccb5a076bd) | Implemented ticket history and detail views for customers and devices using the existing API. Parent changes clear and cancel stale history/detail requests; ticket details show descriptions, customer/device IDs, and explicit “No associated laptop” / “Unresolved” labels. Opened times display in UTC, documented in the desktop README.  (Jenina) |
| 2026-12-02  [97a5751](https://github.com/AriTeilWork/Company_Brain/commit/97a57517ff329e361e3c3c938c4f090698cebb18) | Show customer agreements and open their PDFs in the client (#49)  (EliasKarj) |
| 2026-12-02  [f2e69b0](https://github.com/AriTeilWork/Company_Brain/commit/f2e69b07317213ab1d41e9cb0709f840fe3f2da0) | Store agreement PDFs in a private per-user, per-instance folder  (EliasKarj) |
| 2026-12-03  [1f91ddd](https://github.com/AriTeilWork/Company_Brain/commit/1f91ddd57902f62d053106980ce9f2d0518b8c3e) | Load all customer agreements and ignore stale PDF errors  (AriTeil) |
| 2026-12-03  [f90c1e9](https://github.com/AriTeilWork/Company_Brain/commit/f90c1e968d7dc8b3b00055ba1d6ca1036227c20d) | Merge pull request #83 from AriTeilWork/feature/49-client-agreements  (AriTeil-Yevhenii-Nazarov) |
| 2026-12-03  [2393329](https://github.com/AriTeilWork/Company_Brain/commit/2393329ccae72c38cf58d0c2f2bbbbb113ec5e2c) | Merge main into the ticket history branch  (AriTeil) |
| 2026-12-03  [1ae2049](https://github.com/AriTeilWork/Company_Brain/commit/1ae20491bf1f1d4ca23e22237408bc51c440f533) | Keep ticket history scoped and reveal all ticket details  (AriTeil) |
| 2026-12-03  [3121203](https://github.com/AriTeilWork/Company_Brain/commit/312120385eb94a6926720fafee8dca34c56b4599) | Merge pull request #84 from AriTeilWork/50-show-customerdevice-ticket-history-and-ticket-details  (AriTeil-Yevhenii-Nazarov) |
| 2026-12-04  [a18a978](https://github.com/AriTeilWork/Company_Brain/commit/a18a97853d0857fac925a8cd59e76026bce4ab83) | Prepare searchable guide and agreement passages for #93  (AriTeil) |
| 2026-12-05  [44bcffc](https://github.com/AriTeilWork/Company_Brain/commit/44bcffc322305b6b556b5b66d229be74054ba450) | Merge pull request #114 from AriTeilWork/93-prepare-searchable-source-passages  (Jenina) |
| 2026-12-05  [09c559c](https://github.com/AriTeilWork/Company_Brain/commit/09c559c6302b34eae15e50503c7dda01cd05e9e7) | Scaffold the React web client (#101)  (EliasKarj) |
| 2026-12-05  [46ca8fa](https://github.com/AriTeilWork/Company_Brain/commit/46ca8fa6b15e594b01db6fc106896bf798065ac8) | Merge pull request #115 from AriTeilWork/feature/101-react-scaffold  (Jenina) |
| 2026-12-05  [3f17002](https://github.com/AriTeilWork/Company_Brain/commit/3f170029e15e727490de1e0886b60aff501a689e) | Verify the deployed core workflow for #52  (AriTeil) |
| 2026-12-05  [4a7cf37](https://github.com/AriTeilWork/Company_Brain/commit/4a7cf37bf066e93765a5629323141c5514a5c25c) | Merge pull request #117 from AriTeilWork/52-verify-the-complete-core-workflow-on-the-deployed-system  (Elias Karjalainen) |
| 2026-12-05  [c93bd70](https://github.com/AriTeilWork/Company_Brain/commit/c93bd7015e8366663a2c6c749787cd274d929fe1) | Retrieve indexed evidence for support questions (#94)  (AriTeil) |
| 2026-12-05  [39e66cc](https://github.com/AriTeilWork/Company_Brain/commit/39e66cc3383a6878a62ba30021a88cbaac9bc7a9) | Clean up evidence retrieval code (#94)  (AriTeil) |
| 2026-12-05  [088b357](https://github.com/AriTeilWork/Company_Brain/commit/088b357365ad2245536acd850f1946db817d5011) | Merge pull request #118 from AriTeilWork/94-retrieve-evidence-for-support-questions  (Elias Karjalainen) |
| 2026-12-05  [79bb6c0](https://github.com/AriTeilWork/Company_Brain/commit/79bb6c0c2f35264de238aa0e00ca16bb7f313894) | Enable HTTPS for the external AI worker (#98)  (AriTeil) |
| 2026-12-05  [ee1ce1c](https://github.com/AriTeilWork/Company_Brain/commit/ee1ce1cf33f0d40f71c73ff49bc2852c4380a825) | Revert "Enable HTTPS for the external AI worker (#98)"  (AriTeil) |
| 2026-12-05  [c384c5b](https://github.com/AriTeilWork/Company_Brain/commit/c384c5b47c94f9f625acfcc4027012addd63e5f1) | Enable HTTPS for the external AI worker (#98)  (AriTeil) |
| 2026-12-06  [f8d6bd6](https://github.com/AriTeilWork/Company_Brain/commit/f8d6bd669b9180634c421c30c723d672649dfc6f) | Merge pull request #119 from AriTeilWork/98-enable-https-for-the-external-ai-worker  (Jenina) |
| 2026-12-05  [8514906](https://github.com/AriTeilWork/Company_Brain/commit/8514906aaacc929621e66bc0648d430faddea20a) | Add the web API client and frontend CI checks (#102)  (EliasKarj) |
| 2026-12-07  [0f6a74b](https://github.com/AriTeilWork/Company_Brain/commit/0f6a74b23e6b41c24526d707b4612616fd7f20fd) | Keep abort and timeout errors while reading error bodies; normalize the client base URL  (EliasKarj) |
| 2026-12-07  [1c4a311](https://github.com/AriTeilWork/Company_Brain/commit/1c4a311cc445ba851be8ea2bf6f9385f347b3869) | Merge pull request #116 from AriTeilWork/feature/102-web-api-client  (AriTeil-Yevhenii-Nazarov) |
| 2026-12-07  [8b451c9](https://github.com/AriTeilWork/Company_Brain/commit/8b451c9befb232e64f4f4e622c5c9d2e86bfc368) | Implemented the web app shell and route placeholders on the current branch. It has responsive navigation styled to match the desktop UI, direct routes for customer/device/guide search and details, a root redirect, and a clear not-found page. Placeholders contain no sample records. Updated the web README and added route/navigation tests.  (Jenina) |
| 2026-12-07  [f76d1d4](https://github.com/AriTeilWork/Company_Brain/commit/f76d1d467424ba728f4b67c8cb72fedb7f6d0ff4) | Use a web-owned copy of the Company Brain flame logo  (Jenina) |
| 2026-12-08  [d351f81](https://github.com/AriTeilWork/Company_Brain/commit/d351f819c9a09e3df6dacf065d8e3a96bb1532c5) | Merge pull request #120 from AriTeilWork/103-add-the-web-app-shell-and-routes  (Elias Karjalainen) |
| 2026-12-08  [38006a1](https://github.com/AriTeilWork/Company_Brain/commit/38006a141f10378d0dd0e89ff11e41f027d9b2ef) | Serve the web client through the Nginx gateway (#112)  (EliasKarj) |
| 2026-12-08  [abd6c91](https://github.com/AriTeilWork/Company_Brain/commit/abd6c91d06e4f89f599a0da28024b4f10be2867a) | Merge pull request #121 from AriTeilWork/feature/112-serve-web-through-nginx  (Jenina) |
| 2026-12-08  [ceb89aa](https://github.com/AriTeilWork/Company_Brain/commit/ceb89aaf00ca4c9cd34fbe270dfdd0982106766a) | Add asynchronous Ask and worker APIs (#95)  (AriTeil) |
| 2026-12-09  [d1bc7ee](https://github.com/AriTeilWork/Company_Brain/commit/d1bc7ee70c801e351c2dcaa25b6f1bc3bfd06114) | Merge pull request #122 from AriTeilWork/95-add-asynchronous-ask-and-worker-apis  (Elias Karjalainen) |
| 2026-12-09  [67489ef](https://github.com/AriTeilWork/Company_Brain/commit/67489ef57c29395087e3c8118c75e10afe1e45a9) | Add customer search with pagination to the web client (#104)  (EliasKarj) |
| 2026-12-09  [16e7279](https://github.com/AriTeilWork/Company_Brain/commit/16e72797519fd25859a60b8fc297ed19fdfa506b) | Offer a way back when the customer results offset is past the last page  (EliasKarj) |
| 2026-12-09  [d8acd67](https://github.com/AriTeilWork/Company_Brain/commit/d8acd67af0bd58b8bc24ab1f4860e67f157073ba) | Merge pull request #124 from AriTeilWork/feature/104-web-customer-search  (Jenina) |
| 2026-12-09  [87c9662](https://github.com/AriTeilWork/Company_Brain/commit/87c96628e03ecd711262b767401d7fc066aaed28) | Show customer details and registered laptops in the web client  (EliasKarj) |
| 2026-12-09  [61bb52a](https://github.com/AriTeilWork/Company_Brain/commit/61bb52af479660cb2dff0842f15c35b11a801b9b) | Merge pull request #126 from AriTeilWork/feature/105-web-customer-details  (Jenina) |
| 2026-12-09  [b7c1214](https://github.com/AriTeilWork/Company_Brain/commit/b7c1214cd8e312a2f1b2d07d946e12e2ab6ddf8d) | Add exact device lookup with customer link to the web client  (EliasKarj) |
| 2026-12-09  [34d55dd](https://github.com/AriTeilWork/Company_Brain/commit/34d55dd508a791d3f3ebfe7193d62fff482b9535) | Implemented guide search and API-driven pagination, including URL-encoded queries, loading/empty/error states, retries, and stale-request cancellation. Selecting a result loads its guide by ID and shows its title, version, and effective date; Markdown rendering remains for the follow-up feature. Updated routes, styles, tests, and the web README.  (Jenina) |
| 2026-12-09  [7ca198c](https://github.com/AriTeilWork/Company_Brain/commit/7ca198cf52d6060c6f82d7dfc674474e7dc1149c) | Merge branch 'main' into 110-search-and-list-support-guides  (Jenina) |
| 2026-12-09  [4f81130](https://github.com/AriTeilWork/Company_Brain/commit/4f811305ab78ea205ab49df4907a9159729e35fd) | Updated the guide results to use the shared result-list and result-link styles, and removed the obsolete .guide-result CSS.  (Jenina) |
| 2026-12-09  [91fedfa](https://github.com/AriTeilWork/Company_Brain/commit/91fedfa54771794b68a5fa2a2ccea76bd3507c50) | Merge branch 'main' into 110-search-and-list-support-guides  (Jenina) |
| 2026-12-09  [e364b1f](https://github.com/AriTeilWork/Company_Brain/commit/e364b1fd4c1b7de7106dd46ca2179f741f91eaeb) | Removed the duplicate customer exports from index.ts.  (Jenina) |
| 2026-12-09  [f635206](https://github.com/AriTeilWork/Company_Brain/commit/f635206c009bbb31102c30f6c92cc80ab7ef4124) | Merge pull request #125 from AriTeilWork/110-search-and-list-support-guides  (Elias Karjalainen) |
| 2026-12-09  [36624df](https://github.com/AriTeilWork/Company_Brain/commit/36624df8f1e4c8b33b7d09c00734a46df50aa6a9) | Merge remote-tracking branch 'origin/main' into feature/106-web-device-lookup  (EliasKarj) |
| 2026-12-09  [65f1c20](https://github.com/AriTeilWork/Company_Brain/commit/65f1c20794f3cc150f963382147f547888fbc853) | Merge pull request #127 from AriTeilWork/feature/106-web-device-lookup  (Jenina) |
| 2026-12-09  [c0bae19](https://github.com/AriTeilWork/Company_Brain/commit/c0bae194919c3cfddf62dd26912941fe8c066a4b) | Implemented customer agreements on /customers/:customerId: agreements load independently of customer and laptop data, show title, ID, support plan, and inclusive validity dates, and each row opens its own PDF in a new tab. Agreement loading includes empty, error, and retry states; stale agreement results are hidden when switching customers. Updated the web README.  (Jenina) |
| 2026-12-09  [8eea1ac](https://github.com/AriTeilWork/Company_Brain/commit/8eea1acacdca2210df62d8c9527fda174bf5dc3c) | Merge pull request #129 from AriTeilWork/107-list-customer-agreements-and-open-their-pdfs  (Elias Karjalainen) |
| 2026-12-10  [72e236a](https://github.com/AriTeilWork/Company_Brain/commit/72e236ad11931b45c74d4eb7ae64b0a0bcf11070) | Add manual web deployment to GitHub Actions  (AriTeil) |
| 2026-12-10  [2df77f8](https://github.com/AriTeilWork/Company_Brain/commit/2df77f86da3e2c08e84e991876f670705b7ed09d) | Deploy the FastAPI backend from GitHub Actions  (AriTeil) |
| 2026-12-10  [9b6d040](https://github.com/AriTeilWork/Company_Brain/commit/9b6d040e80248773d6eb8a9c52d669580a0c1d49) | Deploy changed backend and web components from main  (AriTeil) |
| 2026-12-10  [74b3eb4](https://github.com/AriTeilWork/Company_Brain/commit/74b3eb4e8774264aa9fb89f2deaeac9596dfa6bb) | Merge pull request #131 from AriTeilWork/deploy-web-workflow  (Elias Karjalainen) |
| 2026-12-08  [1151941](https://github.com/AriTeilWork/Company_Brain/commit/1151941bbb047e27e2d72cbee73fcd40cd19c13d) | Import timestamped inventory and shift handovers (#100)  (AriTeil) |
| 2026-12-08  [df3c796](https://github.com/AriTeilWork/Company_Brain/commit/df3c7962c621c675e108d5701fb306b46ea73a17) | Clarify the scope of inventory observations (#100)  (AriTeil) |
| 2026-12-09  [1f06de6](https://github.com/AriTeilWork/Company_Brain/commit/1f06de6ba3608a51207b84e3fdd88f32ba480acb) | Merge remote-tracking branch 'origin/main' into 100-import-timestamped-inventory-and-shift-handovers  (AriTeil) |
| 2026-12-09  [f4ee8ee](https://github.com/AriTeilWork/Company_Brain/commit/f4ee8ee91f54800be278b73b1ad0d8002e011270) | Accept timestamped operational citations in Ask (#100)  (AriTeil) |
| 2026-12-10  [a3b90e5](https://github.com/AriTeilWork/Company_Brain/commit/a3b90e5841ddc94c3c93aa74a17e5c57f1963b56) | Merge pull request #123 from AriTeilWork/100-import-timestamped-inventory-and-shift-handovers  (AriTeil-Yevhenii-Nazarov) |
| 2026-12-09  [7a89e49](https://github.com/AriTeilWork/Company_Brain/commit/7a89e49ad540f7ba656ec20114f9812a43a2d35e) | Show customer ticket history and ticket details in the web client  (EliasKarj) |
| 2026-12-10  [751a957](https://github.com/AriTeilWork/Company_Brain/commit/751a957d4987f8a5310dfcea2d401a18dd1322e0) | Merge pull request #130 from AriTeilWork/feature/108-web-customer-tickets  (Jenina) |
| 2026-12-10  [1d6856a](https://github.com/AriTeilWork/Company_Brain/commit/1d6856a597cd5a44833f288945678a47730b0555) | Implemented device-scoped ticket history on loaded device details, reusing the shared ticket list and detail view. Ticket selection stays keyed by ticket ID in the URL; switching devices clears the previous ticket and history. Added coverage for ordering, shared ticket details, switching devices, empty results, and errors with retry. Updated the web README.  (Jenina) |
| 2026-12-10  [d92d619](https://github.com/AriTeilWork/Company_Brain/commit/d92d61934860873b64bcd8df2d4d7b124707b150) | Merge pull request #132 from AriTeilWork/109-show-device-ticket-history  (Elias Karjalainen) |
| 2026-12-10  [ae0318a](https://github.com/AriTeilWork/Company_Brain/commit/ae0318aedda28af0fa0db09675c6265b0ad5e885) | Implemented guide Markdown rendering for headings, paragraphs, lists, and links. Internal guide links open the corresponding web route; external web links open in a new tab with noopener noreferrer. Unsafe protocols are disabled, and raw HTML is not parsed. Added tests for rendering, navigation, unsafe content, not-found, and API error states, and updated the web README.  (Jenina) |
| 2026-12-10  [85396aa](https://github.com/AriTeilWork/Company_Brain/commit/85396aafe8361bfb61c734f13129bcc02e3893b8) | Merge pull request #133 from AriTeilWork/111-render-guide-content-and-links-safely  (Elias Karjalainen) |
| 2026-12-11  [e7c04b5](https://github.com/AriTeilWork/Company_Brain/commit/e7c04b56f270349a6122d23406553ba42468a627) | Connect desktop Ask to the live API (#97)  (AriTeil-Yevhenii-Nazarov) |
| 2026-12-11  [aa6e5fa](https://github.com/AriTeilWork/Company_Brain/commit/aa6e5fa605fdd005963633c871032fa11ca34303) | Merge pull request #135 from AriTeilWork/feature/97-desktop-ask  (Jenina) |
| 2026-12-10  [4498268](https://github.com/AriTeilWork/Company_Brain/commit/4498268854f25aa119137f97c0969f4a7b8ec624) | Add local Ollama worker for grounded Ask answers (#96)  (AriTeil) |
| 2026-12-11  [b39ab35](https://github.com/AriTeilWork/Company_Brain/commit/b39ab35d0b21eff48d71cad7c7c4f95c0818e8b5) | Reserve API timeout for worker result submission  (AriTeil-Yevhenii-Nazarov) |
| 2026-12-11  [e3a4ade](https://github.com/AriTeilWork/Company_Brain/commit/e3a4ade2a73de51a1ff82750445421b65f224b5c) | ci: add worker tests to CI and update workflow path filters  (AriTeil) |
| 2026-12-11  [34e86b9](https://github.com/AriTeilWork/Company_Brain/commit/34e86b9d40ea57417f8fcbfc984de38104e55067) | Merge pull request #134 from AriTeilWork/96-run-grounded-inference-with-a-local-ollama-worker  (Jenina) |
| 2026-12-11  [433e6df](https://github.com/AriTeilWork/Company_Brain/commit/433e6dfd561a197dbd27fe704440c40f7b269ee2) | Document deployed RAG workflow verification (#99)  (AriTeil) |
| 2026-12-12  [d5a015f](https://github.com/AriTeilWork/Company_Brain/commit/d5a015f87bc1c82b6c784a4fa9ae6298ce63a1b7) | Verify the technician web workflow (#113)  (AriTeil-Yevhenii-Nazarov) |
| 2026-12-12  [6537a46](https://github.com/AriTeilWork/Company_Brain/commit/6537a46a124fd770f0b58ef43a7ebd90a29b9c8e) | Merge pull request #139 from AriTeilWork/113-verify-technician-web-workflow  (Jenina) |
| 2026-12-12  [edb5fe2](https://github.com/AriTeilWork/Company_Brain/commit/edb5fe2bec2666610a552082f4f693348d65eca0) | Add Ask to the web client and route laptop IDs from guide search  (AriTeil-Yevhenii-Nazarov) |
| 2026-12-12  [db1ac5c](https://github.com/AriTeilWork/Company_Brain/commit/db1ac5c7f134c202a8e31f8550a32a1298f68c22) | Merge pull request #140 from AriTeilWork/web-ask-and-guide-search  (Jenina) |
| 2026-12-12  [89a399f](https://github.com/AriTeilWork/Company_Brain/commit/89a399fa942eefafb16e25858d8b8532af780318) | Answer ticket status questions in Ask  (AriTeil-Yevhenii-Nazarov) |
| 2026-12-12  [b38d401](https://github.com/AriTeilWork/Company_Brain/commit/b38d401b6833db744232cc88d0d5871be4cc51ac) | Preserve ticket resolution in mixed Ask questions  (AriTeil-Yevhenii-Nazarov) |
| 2026-12-12  [a29017a](https://github.com/AriTeilWork/Company_Brain/commit/a29017abba6a1f70464608fb34f2d852b9624b24) | Merge pull request #137 from AriTeilWork/ask-ticket-status  (Jenina) |
| 2026-12-12  [7b719ef](https://github.com/AriTeilWork/Company_Brain/commit/7b719efd7813d790d6e7b317f039e405fb8b02be) | Package Company Brain desktop for Windows and Linux  (AriTeil-Yevhenii-Nazarov) |
| 2026-12-12  [b175a37](https://github.com/AriTeilWork/Company_Brain/commit/b175a379e313db9492e561ab2906c85d41813304) | Apply the Company Brain logo to desktop packages and web  (AriTeil-Yevhenii-Nazarov) |
| 2026-12-12  [2d46052](https://github.com/AriTeilWork/Company_Brain/commit/2d4605237c6fa9cc5c510510bf41ee3ebfca1a43) | Merge pull request #141 from AriTeilWork/company-brain-branding  (AriTeil-Yevhenii-Nazarov) |
| 2026-12-13  [3f7b727](https://github.com/AriTeilWork/Company_Brain/commit/3f7b72760715064bae0da35d62a7e1f9e2163a5e) | Enable direct HTTPS for the desktop release  (AriTeil-Yevhenii-Nazarov) |
| 2026-12-14  [398d574](https://github.com/AriTeilWork/Company_Brain/commit/398d5746b8cdb0bd3ea7bcd64140e2e045fbd9f2) | Merge pull request #142 from AriTeilWork/desktop-direct-https  (AriTeil-Yevhenii-Nazarov) |
