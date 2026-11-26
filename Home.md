# Company Brain

**The IT support workspace for Ember Island IT Services.**

Company Brain brings customer records, laptops, support agreements, tickets, and troubleshooting guides into one application. It helps a support technician move from a device ID or customer name to the information needed to handle a request.

[Repository](https://github.com/AriTeilWork/Company_Brain) · [Backlog](https://github.com/AriTeilWork/Company_Brain/issues) · [Architecture](https://github.com/AriTeilWork/Company_Brain/wiki/Architecture)

---

## Start here

| I want to… | Read |
| --- | --- |
| Understand the required functionality and constraints | [Project specifications](https://github.com/AriTeilWork/Company_Brain/wiki/Spesifications) |
| Understand the application layers and three-container design | [Architecture](https://github.com/AriTeilWork/Company_Brain/wiki/Architecture) |
| Explore the proposed desktop experience | [UI mockups](https://github.com/AriTeilWork/Company_Brain/wiki/Example-UI-mockups) |
| Find the supplied records, documents, and demonstration scenarios | [Sample data and materials](https://github.com/AriTeilWork/Company_Brain/wiki/Example-%E2%80%90-Files-&-Materials) |
| Understand collaboration, documentation, and assessment expectations | [Project workflow, tools, and assessment](https://github.com/AriTeilWork/Company_Brain/wiki/Project-Workflow,-Tools-and-Assessment) |

## The support workflow

The core application is designed around a technician's investigation: identify the device, open its customer, check the relevant agreement and ticket history, and find the current support guidance.

```mermaid
flowchart LR
    D["Find a laptop"] --> C["Open its customer"]
    C --> A["Check support agreements"]
    C --> T["Review related tickets"]
    A --> G["Find published support guides"]
    T --> G
    G --> N["Choose the next support action"]
```

| Area | Core capability |
| --- | --- |
| **Customers** | Search by organisation name or customer ID and open linked laptops, agreements, and tickets. |
| **Devices** | Look up a laptop by device ID, identify its customer, and review its ticket history. |
| **Agreements** | Open the customer's agreement PDF and check its validity period. |
| **Tickets** | Review customer incidents, including requests that have no associated laptop. |
| **Support guides** | Search by keyword and display the current published Markdown guide with headings, lists, and links. |

### Reference scenario

At **17:30 on Friday, 20 November 2026**, a customer calls because laptop **LT-1042** will not start. The technician identifies the customer, checks the agreement in force, reviews previous incident **HD-218**, and opens the loan-device and after-hours guides.

The result should make clear what the agreement permits, which procedure applies, and what still needs confirmation. An earlier inventory snapshot is insufficient to promise a particular loan unit or pickup time.

## System overview

The team has selected an **Avalonia desktop client**, a **FastAPI backend**, and **PostgreSQL**, with the server-side system organised across three Proxmox LXC containers.

| Layer | Intended responsibility |
| --- | --- |
| **Desktop client — Avalonia / C#** | Present customer and device records, agreement documents, ticket history, and support guides. |
| **LXC 1 — Gateway / Nginx** | Route client requests to the backend; HTTPS is part of the target architecture. |
| **LXC 2 — Application / FastAPI** | Handle HTTP requests, validation, business logic, and data access. |
| **LXC 3 — Data / PostgreSQL** | Store related application records and document content. |

Clients access shared data through the backend API. Docker Compose provides the local development database; the deployment target remains the three LXC containers. See [Architecture](https://github.com/AriTeilWork/Company_Brain/wiki/Architecture) for component relationships, design decisions, and the proposed extension architecture.

## Current implementation

**Reviewed: 26 November 2026**, against repository revision [8a21542](https://github.com/AriTeilWork/Company_Brain/commit/8a2154228b197989d037b02ca55a3e05f70a9c08).

| Component | Verified in the repository |
| --- | --- |
| **Backend foundation** | A FastAPI application with a root response and generated API documentation. Customer, device, agreement, ticket, and guide endpoints remain to be implemented. |
| **Desktop prototype** | Four Avalonia screens with local navigation and static sample data. Backend integration, searches, PDF opening, and AI answers are pending. |
| **Local database** | A PostgreSQL Docker Compose service with a persistent volume and health check. The backend service is still commented out in Compose. |
| **Gateway configuration** | An Nginx HTTP configuration with its own `/health` response and an `/api/` proxy. The configuration alone does not establish that deployment or HTTPS is complete. |

> [!NOTE]
> Architecture diagrams and UI mockups describe the intended system. Use the [issue backlog](https://github.com/AriTeilWork/Company_Brain/issues) and merged code to follow implementation progress.

### Run the existing components

- **Backend:** [Python environment, Uvicorn, and Swagger UI](https://github.com/AriTeilWork/Company_Brain/blob/main/backend/README.md).
- **Desktop:** [SDK requirements, build, run, and editor setup](https://github.com/AriTeilWork/Company_Brain/blob/main/desktop/README.md).
- **Database:** [Local Docker Compose setup](https://github.com/AriTeilWork/Company_Brain/blob/main/docs/local-development.md).
- **Code organisation:** [Repository structure and directory responsibilities](https://github.com/AriTeilWork/Company_Brain/blob/main/docs/repository-structure.md).

## Optional extensions

The core support workflow is the first delivery priority. Two optional features can build on the same API and data once that workflow is working.

| Extension | Purpose | Reference |
| --- | --- | --- |
| **Web frontend** | Give technicians browser access to selected support tasks. | [Web frontend brief](https://github.com/AriTeilWork/Company_Brain/wiki/Optional-feature-%E2%80%90-Web-frontend) |
| **Ask Company Brain — RAG** | Answer questions using retrieved records and document passages, with links to the sources and clear limits when evidence is missing. | [RAG brief](https://github.com/AriTeilWork/Company_Brain/wiki/Optional-feature-%E2%80%90-RAG) |

## Working with this documentation

The specifications and assessment pages define the assignment. The architecture records the team's proposed implementation. Component READMEs contain the commands needed to run the current code.

When a change affects a user workflow, API, data relationship, or deployment step, update the relevant documentation alongside the implementation. Keep planned capabilities distinguishable from demonstrated behaviour, and link completed work to its issue or pull request.
