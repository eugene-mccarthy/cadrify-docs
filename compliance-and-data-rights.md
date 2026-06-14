---
description: Audit log, subject access requests, erasure requests, and ROPA.
icon: shield-halved
---

# Compliance and data rights

This section is restricted to users with the **Data Protection Officer** role.

---

## Audit log

The audit log records every significant action in the system: logins, data edits, exports, imports, contact recordings, and erasures.

Search the log by:

- Action type (e.g. `elector_edit`, `export`, `login`)
- Entity type (e.g. `elector`, `activist_contact`)
- User
- Date range

Export the full log as a CSV.

---

## Subject access requests

When a data subject (elector or activist) requests a copy of all data held about them:

1. Search for the individual in the SAR search.
2. Run a subject-access export.
3. Download a JSON file containing every record held about that person.

---

## Erasure requests

1. Create the request and record the basis.
2. The request appears in the pending queue.
3. A second DPO (or the same DPO after review) approves or rejects it.
4. On approval, the system anonymises the record — name, date of birth, and identifiers are replaced with anonymised placeholders; the record is flagged as erased; an erasure event is logged.

Rejected requests are recorded with a reason.

---

## Record of Processing Activities (ROPA)

The ROPA view lists all data processing activities in the system. Each activity shows:

- Processing purpose
- Legal basis
- Data categories involved
- Retention period
- Recipients

Export the ROPA as a Markdown file for inclusion in formal compliance documentation.
