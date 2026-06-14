---
description: Pull elector and contact data into external tools using the export API.
icon: terminal
---

# Export API

The export API lets external tools pull elector and contact data in JSON or CSV format, authenticated with an API key.

---

## Getting an API key

Admin users generate keys from the data operations section. Each key has a scope (which datasets it can access) and a rate limit.

---

## Available datasets

The API lists the datasets your key has access to. Typical datasets:

- Elector data, filtered to the key's geographic scope
- Canvass contacts with G-scores and notes
- Activist contacts

---

## Filtering exports

Filter by ward GSS code, campaign ID or group ID.

---

## Audit

Every export request is logged with the key ID, timestamp, filters applied and record count returned.
