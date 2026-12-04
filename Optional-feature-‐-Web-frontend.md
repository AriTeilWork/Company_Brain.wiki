# Optional feature - Web frontend

In addition to your **desktop or Android client**, your team may build
a **web frontend** for Company Brain. This gives the support staff at
Ember Island IT Services another way to access the system directly
from a browser.

Your team decides what the web frontend includes. It can offer the same
features as your desktop or Android client, cover a smaller set of support
tasks, or provide a feature designed for browser use.

For example, you could build a quick lookup page where a technician
enters a laptop ID and opens the customer’s support agreement, or
a browser-based editor for maintaining Markdown support guides.

The web frontend can reuse the **same backend API and data** as the other
client. For example, a technician could open the same laptop record
in both clients and see the same customer details and linked tickets.

In the example architecture, Nginx can serve the web frontend and
forward its API requests to the backend.

# Optional feature — Web frontend implementation

## Purpose

This page defines the implementation scope for the optional Company Brain web frontend. The web client gives Ember Island IT Services technicians browser access to the core, read-only support workflow.

The frontend uses the existing FastAPI API and data. It does not connect directly to PostgreSQL or duplicate backend business logic.

## Goals

A technician using a browser must be able to:

1. Find a customer by organisation name or customer ID.
2. Open a customer and view its details and registered laptops.
3. Look up a laptop by its exact device ID and open its customer.
4. Review the customer’s support agreements and open an agreement PDF.
5. Review customer- or device-related tickets and open ticket details.
6. Search and read current published support guides.

The workflow should support the project’s reference scenario: start with laptop **LT-1042**, identify its customer, check the applicable agreement, review ticket history, and open the relevant support guides.

## Technology and architecture

- **Frontend:** React, TypeScript, and Vite.
- **Location:** `web/` in the repository.
- **Backend:** Existing FastAPI REST API under `/api/v1/`.
- **Gateway:** Nginx serves the built frontend and forwards API requests to FastAPI.
- **Data:** The API is the source of application data. The browser must not connect directly to PostgreSQL or use sample files as runtime data.
- **Deployment:** Serve the static frontend through the gateway container, alongside the existing API proxy.

The frontend is a separate client of the shared API. It must not change desktop-client behavior or introduce web-specific backend business rules.

## Application routes

Use browser routes that can be opened directly, bookmarked, and refreshed:

| Route | Purpose |
| --- | --- |
| `/customers` | Search for customers |
| `/customers/:customerId` | Show a customer, its laptops, agreements, and tickets |
| `/devices/:deviceId` | Look up and show one laptop and its ticket history |
| `/guides` | Search current published support guides |
| `/guides/:guideId` | Show one guide |

Unknown routes and missing records must show a clear not-found state.

## Features

### Customer search and details

- Search by customer ID or organisation name using the existing customer search API.
- Support API-driven pagination.
- Show customer ID, organisation name, support email, and site.
- Show registered laptops with their device ID, manufacturer/model, and status.
- Laptop links open the corresponding device route.
- Customer details and laptop loading must be independent: a failure loading laptops must not hide successfully loaded customer details.

### Device lookup

- Look up one exact device ID using the existing device endpoint. Do not add a global device-search feature.
- Display device ID, manufacturer, model, serial number, operating system, site, status, and customer.
- The customer link opens the corresponding customer route.
- Do not leave an old device visible when a newer lookup is loading or has failed.

### Support agreements and PDFs

- Load agreements for the selected customer using the existing customer-agreements API.
- Display agreement ID, title, support plan, and validity dates.
- Validity dates are inclusive date-only values. Do not shift them through timezone conversion.
- Indicate whether an agreement is valid for the current browser calendar date. If multiple agreements qualify, show each as valid rather than silently selecting one.
- Open the PDF belonging to the selected agreement row using the existing PDF endpoint. The browser may display it in a new tab.
- PDF failures must not make the customer page unusable.

### Ticket history and details

- Load customer-scoped and device-scoped ticket histories from the existing API.
- Display tickets newest first, with ticket ID, title, status, and opened time.
- Display opened timestamps in **UTC**, with the timezone clearly labelled.
- Opening a ticket shows its title, status, opened time, description, resolution, customer, and optional device.
- A null device must be shown as “No associated laptop,” with no broken device link.
- A missing resolution must be shown as “Unresolved.”
- Opening a ticket from different valid entry points must show the same ticket ID and details.

### Support guides

- Search current published guides using the existing guide search API.
- Display guide search results and open the selected guide by ID.
- Render Markdown headings, paragraphs, lists, and links.
- Internal guide links should open the corresponding guide route; in-document heading links should navigate within the current guide.
- Do not render untrusted Markdown as executable HTML.
- Only allow safe link destinations. External links should use HTTPS and open safely in a new tab.

## Shared user experience requirements

Every API-backed feature must provide appropriate loading, empty, not-found, and error states. Where retry is useful, provide a retry action.

When a user changes the selected customer, device, search, or guide:

- Clear data that belongs to the previous selection while the new request is pending.
- Prevent a late response from replacing newer results.
- Cancel obsolete requests when practical.

The interface must work at desktop and narrow/mobile widths. Interactive controls must be usable with a keyboard, have visible focus, and have accessible names. Status messages and errors should be available to assistive technology. Aim to meet WCAG 2.1 AA for the implemented interface.

## API usage

Use the existing API endpoints and contracts. Confirm current request and response schemas against the backend OpenAPI documentation before implementation.

Expected API areas include:

- Customer search and details: `customers`
- Exact device lookup: `devices/{device_id}`
- Customer laptops: `customers/{customer_id}/devices`
- Customer agreements: `customers/{customer_id}/agreements`
- Agreement PDF: `agreements/{agreement_id}/pdf`
- Customer tickets: `customers/{customer_id}/tickets`
- Device tickets: `devices/{device_id}/tickets`
- Ticket details: `tickets/{ticket_id}`
- Guide search and details: `guides` and `guides/{guide_id}`

The API base path must be configurable for local development and deployment. Prefer same-origin requests through `/api/` in the deployed environment. The Vite development server may proxy `/api/` to the local backend.

Handle not-found responses separately from network, validation, invalid-response, and server failures. Do not expose stack traces or internal server details in the UI.

## Security and privacy

- Do not store or log customer data, ticket contents, agreement content, or API responses in browser storage unless a separately reviewed requirement calls for it.
- Do not embed API secrets in frontend code. Browser-delivered code and configuration are public.
- Do not render raw HTML from Markdown.
- Use safe link handling and avoid unsafe URL protocols.
- Use HTTPS for the deployed application and its API requests.
- Open agreement PDFs from the existing API; do not create a second browser-side copy or storage mechanism.

Authentication and authorization are not part of this feature unless separately specified and implemented by the backend.

## Testing and verification

Automated tests should cover:

- API client request construction and error handling.
- Loading, empty, not-found, and error states for each feature.
- Stale-response behavior when selections or searches change.
- Customer-to-device and device-to-customer navigation.
- Agreement row-to-PDF matching and inclusive validity dates.
- Customer and device ticket history ordering and shared ticket details.
- Null-device and missing-resolution ticket states.
- Safe Markdown rendering, internal links, and unsafe-link rejection.
- Direct route loading and refresh behavior.

The completed frontend must pass its type checks, linting, unit/component tests, and production build. CI should run the frontend checks on pull requests.

## Deployment

- Nginx serves the frontend’s production build as static files.
- Nginx forwards `/api/` requests to FastAPI without rewriting them as frontend routes.
- Frontend routes fall back to the SPA entry point so direct links and refreshes work.
- The deployment documentation explains how to build and publish the frontend and how the API URL is configured.
- The browser communicates with the API through the gateway. It must never connect directly to PostgreSQL.

## End-to-end acceptance scenario

Using the supplied sample data, a technician can:

1. Open **LT-1042** and see that it belongs to **CUST-002 / West Quay Accounting**.
2. Open the customer and see its laptops and support agreements.
3. Identify the agreement valid for the relevant date and open that agreement’s PDF.
4. Review the customer’s tickets and open **HD-218** and **HD-230**; the same ticket details are shown when opened from device history.
5. Search for and open the loan-device and after-hours support guides.
6. See accurate loading and failure states without stale data being mistaken for the current selection.

The interface must not claim that a loan laptop is available based only on an inventory snapshot.

## Out of scope

Unless separately approved and tracked, this feature does not include:

- Editing customers, devices, agreements, tickets, or guides.
- Ticket assignment, notifications, or other workflow actions.
- Agreement uploads or PDF editing.
- Global device search.
- Ask Company Brain, RAG, or AI inference.
- New backend endpoints or database changes.
- Authentication or authorization features not already provided by the backend.

## Suggested implementation issue sequence

1. Scaffold the React web client.
2. Add the web API client and frontend checks.
3. Add the web app shell and routes.
4. Search and paginate customers.
5. Show customer details and registered laptops.
6. Look up a device and navigate to its customer.
7. List customer agreements and open their PDFs.
8. Show customer ticket history and ticket details.
9. Show device ticket history.
10. Search and list support guides.
11. Render guide content and links safely.
12. Serve the web client through Nginx.
13. Verify the complete technician web workflow.

Each issue should state that its implementation belongs in the React/TypeScript frontend under `web/`, reuses the existing FastAPI API, and does not change desktop behavior unless that issue explicitly concerns shared infrastructure.
