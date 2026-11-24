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
