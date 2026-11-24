## Propoused Architecture
<img width="100%" alt="Propoused Architecture" src="https://github.com/user-attachments/assets/6bd8a09c-f0ae-43cc-9569-8d15098286e4" />

## Proposed Realization

Company Brain is planned as a modular monolith with a desktop client, a shared backend API, and a PostgreSQL database. The server-side application will be deployed across three Proxmox LXC containers.

The architecture covers the mandatory requirements while providing a foundation for the optional web client, Retrieval-Augmented Generation (RAG), and additional data sources. These extensions will be introduced after the core functionality is working.

## 1. System architecture

- 🔵 **Core** — components required for the initial working application.
- 🔴 **Extensions** — additional functionality planned for later development.
- 🟢 **Infrastructure** — development, automation, and deployment tooling.

```mermaid
flowchart TD
    D["Avalonia Desktop"] -->|HTTPS| N
    B["Web Browser"] -->|HTTPS| N

    subgraph P["Proxmox VE"]
        subgraph L1["LXC 1 — Gateway"]
            N["Nginx"]
            W["React Web Application"]
            N -->|Static files| W
        end

        subgraph L2["LXC 2 — Application"]
            A["FastAPI REST API"]
            C["Core Business Logic"]
            R["RAG Service"]
            Q["Redis Job Queue"]
            I["Inventory and Handover"]
            A --> C
            A --> R
            A --> I
            R --> Q
        end

        subgraph L3["LXC 3 — Data"]
            DB["PostgreSQL"]
            F["Full-Text Search"]
            S["Document Search Index"]
            DB --- F
            DB --- S
        end

        N -->|REST API| A
        C --> DB
        I --> DB
        R --> S
        R --> DB
    end

    subgraph PC["Team PC / Laptop"]
        WK["Python AI Worker"]
        O["Local Ollama"]
        WK --> O
    end

    WK -->|Outbound HTTPS| N

    G["GitHub Repository"] --> GA["GitHub Actions"]
    GA -.->|Release and deployment| P

    classDef core fill:#07345c,stroke:#459bea,color:#ffffff
    classDef optional fill:#581c24,stroke:#e05d68,color:#ffffff
    classDef devops fill:#164532,stroke:#55b887,color:#ffffff

    class D,N,A,C,DB,F core
    class B,W,R,Q,I,S,WK,O optional
    class G,GA devops
```

### 1.1 Container responsibilities

| Container | Core responsibilities | Planned extensions |
| --- | --- | --- |
| **LXC 1 — Gateway** | Nginx reverse proxy, HTTPS, and API request routing | Serve the React web application and route authenticated AI worker requests |
| **LXC 2 — Application** | FastAPI, business logic, data import, validation, and access control | RAG orchestration, Redis job queue, PDF text extraction, inventory and handover processing |
| **LXC 3 — Data** | PostgreSQL, customer and device records, tickets, agreements, Markdown guides, and full-text search | Searchable document sections and optional vector search |

Both the desktop and web clients communicate with the same REST API. Neither client connects directly to PostgreSQL, Redis, or the AI inference service. The optional external AI worker communicates only with the backend API through the gateway.

## 2. Technology stack

| Component | Technology | Stage |
| --- | --- | --- |
| Desktop client | Avalonia UI, C#, MVVM | 🔵 Core |
| Backend | Python, FastAPI | 🔵 Core |
| Database | PostgreSQL | 🔵 Core |
| ORM | SQLAlchemy | 🔵 Core |
| Database migrations | Alembic | 🔵 Core |
| PDF storage | PostgreSQL `BYTEA` | 🔵 Core |
| Search | PostgreSQL Full-Text Search | 🔵 Core |
| Reverse proxy | Nginx | 🔵 Core |
| API documentation | OpenAPI / Swagger | 🔵 Core |
| Backend testing | pytest | 🔵 Core |
| Web frontend | React, TypeScript, Vite | 🔴 Extension |
| PDF text extraction | pypdf | 🔴 Extension |
| AI inference | Ollama | 🔴 Extension |
| AI worker | Python | 🔴 Extension |
| Job queue | Redis | 🔴 Extension |
| Worker communication | HTTPS with dedicated worker authentication | 🔴 Extension |
| Vector search | pgvector, if needed | 🔴 Extension |
| Virtualization | Proxmox LXC | 🟢 Infrastructure |
| Local development | Docker and Docker Compose | 🟢 Infrastructure |
| CI/CD | GitHub Actions | 🟢 Infrastructure |
| Version control | GitHub | 🟢 Infrastructure |
| Project management | GitHub Issues and Projects | 🟢 Infrastructure |
| Technical documentation | GitHub Wiki | 🟢 Infrastructure |

Docker Compose provides a reproducible local development environment. The final server-side deployment must retain the three separate Proxmox LXC containers defined in the project specifications.

Redis will be introduced with the optional AI integration to coordinate inference jobs. It is not required for the initial application and will be accessible only within the application layer.

## 3. Data storage and retrieval

PostgreSQL is the primary source of application data. The supplied CSV, JSON, PDF, and Markdown files will be imported into the database rather than used as the application's runtime storage.

| Data | Storage and handling |
| --- | --- |
| Customers and laptops | Relational tables linked by customer and device identifiers |
| Support tickets | Relational records linked to customers and, where applicable, laptops |
| Agreement metadata | Agreement identifier, customer, support plan, and validity period |
| Agreement PDFs | Binary content stored in PostgreSQL using `BYTEA`, retrieved through the API |
| Support guides | Markdown content with a stable guide identifier, version, publication status, and effective date |
| Search | Full-text indexes over relevant guide content |
| Optional inventory and handovers | Imported snapshots and timestamped handover records |
| RAG sources | Searchable document sections with references to the original agreements, guides, or records |
| AI inference jobs | Temporary job queue and processing state in Redis; PostgreSQL remains the primary data store |

The application must distinguish published guide versions from archived versions and drafts. Agreement lookup must account for the applicable date, and inventory snapshots must not be treated as confirmation of current availability.

## 4. Local AI integration over HTTPS

The RAG service will be part of the FastAPI application. It will retrieve relevant records and document passages before placing an inference job in the Redis queue. An external AI worker running on a team member's computer will retrieve the job via the HTTPS API, run the local language model, and submit the result to FastAPI.

```mermaid
sequenceDiagram
    participant U as Desktop / Web
    participant A as FastAPI via Nginx
    participant DB as PostgreSQL
    participant Q as Redis
    participant WK as AI Worker / Team PC

    U->>A: Ask a question
    A->>DB: Retrieve relevant records and document passages
    DB-->>A: Documents and evidence
    A->>Q: Enqueue inference job
    A-->>U: Job ID
    WK->>A: Claim next job over HTTPS
    A->>Q: Lease pending job
    Q-->>A: Job details
    A-->>WK: Question and relevant context
    WK->>WK: Run local Ollama inference
    WK->>A: Submit result over HTTPS
    A->>Q: Mark job complete and store result
    U->>A: Request job result
    A-->>U: Answer with source references
```

[Ollama](https://docs.ollama.com/api/introduction) provides an HTTP API for running language models locally. A team member's computer may act as an optional inference node, subject to the instructor's approval and the university's network policies. This avoids requiring the Proxmox containers to provide the computational resources for model inference.

### 4.1 Network and worker design

The inference node and Proxmox server do not need to be on the same network. The AI worker initiates outbound HTTPS requests to the existing Nginx gateway. This avoids the need for a VPN on the university containers, a public IP address on the worker's computer, or inbound port forwarding to the local Ollama service. The approach assumes the university permits the worker to reach the application's HTTPS endpoint.

The worker is a small Python application that polls the backend for pending jobs, executes model inference through Ollama on localhost, and returns the result. Redis remains internal to LXC 2: remote workers do not connect to it directly. Multiple authorized computers may run compatible workers, with one worker assigned to each job at a time.

### 4.2 Proposed API endpoints

| Endpoint | Consumer | Purpose |
| --- | --- | --- |
| `POST /api/v1/ask` | Desktop / Web | Submit a question and receive an inference job ID |
| `GET /api/v1/ask/{job_id}` | Desktop / Web | Check the job status and retrieve the answer |
| `POST /api/v1/worker/jobs/claim` | AI worker | Claim a pending inference job |
| `POST /api/v1/worker/jobs/{job_id}/result` | AI worker | Submit the result or report a processing failure |

Worker authentication will use dedicated credentials, with worker access restricted to the inference endpoints. The client must validate the server's TLS certificate. Job leases, timeouts, bounded retries, and expiration will prevent unavailable or disconnected workers from indefinitely blocking the queue. The model name and other inference settings will be configurable.

### 4.3 RAG principles

The RAG implementation must follow these principles:

- The Ollama API must not be exposed directly to the public internet.
- Only authorized AI workers may claim inference jobs or submit results; they receive only the context needed for the assigned question.
- Ollama remains accessible only locally on the inference computer, and neither PostgreSQL nor Redis is exposed to remote workers.
- The core application remains available when the inference node is offline.
- Retrieval must respect agreement validity periods and guide publication status.
- Answers must identify their sources and acknowledge missing or insufficient evidence.
- The initial implementation will reuse full-text search. Vector search can be added if evaluation demonstrates a need for it.

## 5. Architectural decisions

| Decision | Rationale |
| --- | --- |
| Shared REST API | Allows desktop and web clients to reuse the same business logic and data. |
| Modular monolith | Separates responsibilities without introducing unnecessary microservices. |
| API versioning | Provides room to extend functionality while maintaining stable client contracts. |
| Guide and agreement versioning | Supports current and historical lookups without confusing drafts with published information. |
| LLM provider abstraction | Allows the inference service or model to be replaced without modifying the core application. |
| Outbound HTTPS AI workers | Supports inference on different networks without a VPN or public inbound access to a team member's computer. |
| Redis job queue | Decouples inference processing from user requests and supports multiple workers, job status, and bounded retries. |
| Database migrations | Keeps schema changes reproducible throughout development. |
| Feature flags | Allows optional features to be enabled when ready without making them mandatory dependencies. |
| Centralized data access | Keeps database and document access behind the backend API. |

## 6. Continuous integration and deployment

GitHub Actions will be introduced from the beginning of development. Pull requests should be validated automatically before they are merged.

The CI pipeline will include:

- Backend linting and automated tests with pytest.
- Desktop application build and tests.
- Integration tests against PostgreSQL.
- Database migration checks.
- Web application build and tests once the React client is introduced.

```mermaid
flowchart TD
    PR["Pull Request"] --> CI["GitHub Actions"]
    CI --> T["Build and Test"]
    T --> M["Review and Merge"]
    M --> R["Release Artifacts"]
    R --> D["Approved Deployment"]
```

Release artifacts will be built after successful validation. Deployment to the three Proxmox containers will use the access mechanism approved by the university. Configuration, database migrations, deployment instructions, and recovery procedures will be maintained in version control.

## 7. Implementation roadmap

| Phase | Deliverable |
| --- | --- |
| **0 — Foundation** | Repository structure, CI/CD, development environment, database schema, API contracts, and three LXC containers |
| **1 — Core application** | Avalonia desktop client, customer and device lookup, tickets, agreements, Markdown guides, and search |
| **2 — Web frontend** | React client using the existing REST API |
| **3 — RAG and additional data** | PDF text extraction, document retrieval, inventory and handover support, Redis job queue, HTTPS AI worker, local Ollama inference, and Ask Company Brain |
| **4 — Finalisation** | End-to-end testing, deployment verification, up-to-date documentation, and demonstration of the required and optional workflows |

Each phase builds on the previous one. The initial application must work independently of the optional web client and AI service, while the final goal is to deliver both optional features in addition to the mandatory project requirements.