---
description: Pull elector and contact data into external tools using the Export API.
icon: terminal
---

# Export API

The Export API lets external tools pull elector and contact data in JSON or CSV format using an API key.

---

## Getting an API key

Admin users generate API keys from the data operations section. Each key has:

- A **scope** — which datasets it can access
- A **rate limit**

---

## Available datasets

The API lists the datasets your key has access to. Typical datasets:

- Elector data (filtered to the key's geographic scope)
- Canvass contacts (G-scores and notes)
- Activist contacts

---

## Filtering exports

Exports can be filtered by:

- Ward GSS code
- Campaign ID
- Group ID

---

## Audit

Every export request is logged in the audit trail with the key ID, timestamp, filters applied, and record count returned.
