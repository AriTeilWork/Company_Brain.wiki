# 1. Specifications

Build **Company Brain**, an internal application for the support staff of
**Ember Island IT Services**. The application should help a support technician
identify a customer and their laptop, check the customer’s support agreement,
review previous tickets, and find the right support guide.

## 1.1 Core functionality

A support technician must be able to:

- Find a customer by organisation name or customer ID.
- Find a laptop by its device ID and see which customer it belongs to.
- Open a customer record and view its laptops, support agreements, and
  support tickets.
- Open a laptop record and view any tickets linked to that laptop.
- Search support guides by keyword and open the current version of a guide.
  Display the guide as formatted content, including headings, lists,
  and links.

Use this scenario to check that your core features work together.

A customer calls on a Friday evening because laptop **LT-1042** will not
start. The technician looks up the device, opens the customer’s support
agreement to check whether it includes a loan laptop, and finds the guide
that explains what to do outside regular support hours.

## 1.2 Data and file formats

| Information | File format | Required information |
| --- | --- | --- |
| Customer records | CSV for sample data | Unique customer ID, organisation name, support contact email, and office or site. |
| Laptop records | CSV for sample data | Unique device ID, customer ID, manufacturer, model, serial number, operating system, site, and device status. |
| Support tickets | JSON for sample data | Unique ticket ID, customer ID, device ID where applicable, date opened, title, problem description, status, and resolution for resolved tickets. |
| Support agreements | PDF | List each PDF under the appropriate customer. Store enough metadata to identify the agreement and its validity period, and let the technician open the PDF from the customer record. |
| Support guides | Markdown (stored in a database, for example) | Each support guide must have a title and its content must be written in Markdown. Your team may store the Markdown content in a database or in `.md` files. Choose one place to maintain the current version of each guide. |

Each laptop, support agreement, and support ticket must be linked to a
customer. A ticket may also be linked to a specific laptop. Some tickets,
such as account or password issues, may have no device linked to them.
Use consistent identifiers across the sample data so that related records
can be found reliably.

The CSV and JSON formats describe how the sample data is supplied.
Your team decides how to import it and how the running application stores
and retrieves it.

## 1.3 Technology choices

- Build either a **desktop client** or an **Android mobile client**.
  If your team chooses the mobile option, develop it using
  **Android Studio**.

- Deploy the server-side system across **three Proxmox LXC containers**.
  Your team may use any suitable programming language or framework for
  the software you develop for the containers.

- Your team may choose the **database or other storage approach**.
  Decide how to store records, PDFs, and Markdown content so that the
  application can retrieve them and maintain the links between them.

- Your team decides how to organise the screens, implement search,
  and present related information. Make those decisions around the
  tasks a support technician needs to complete.