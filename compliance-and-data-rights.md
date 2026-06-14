---
description: Audit log, subject access requests, erasure requests and ROPA.
icon: shield-halved
---

# Compliance and data rights

This section is restricted to users with the **Data protection officer** role.

---

## Audit log

The audit log records every significant action in the system: logins, data edits, exports, imports, contact recordings and erasures.

Search by action type (for example `elector_edit`, `export` or `login`), entity type (for example `elector` or `activist_contact`), user or date range.

Export the full log as a CSV.

---

## Subject access requests

When a data subject requests a copy of all data held about them:

1. Search for the individual using the SAR search.
2. Run a subject-access export.
3. Download a JSON file containing every record held about that person.

---

## Erasure requests

1. Create the request and record the basis.
2. It appears in the pending queue.
3. A second DPO, or the same DPO after review, approves or rejects it.
4. On approval, the system anonymises the record. Name, date of birth and identifiers are replaced with anonymised placeholders. The record is flagged as erased and an erasure event is logged.

Rejected requests are recorded with a reason.

---

## Record of processing activities (ROPA)

The ROPA view lists all data processing activities in the system. Each activity shows:

- Processing purpose
- Legal basis
- Data categories involved
- Retention period
- Recipients

Export the ROPA as a Markdown file for inclusion in formal compliance documentation.
