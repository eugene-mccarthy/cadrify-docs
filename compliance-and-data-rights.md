---
description: Audit log, subject access requests, erasure requests and ROPA.
icon: shield-halved
---

# Compliance and data rights

This section is restricted to users with the **Data protection officer** role. Find it under **Compliance** in the sidebar.

---

## Audit log

The audit log records every significant action in the system: logins, data edits, exports, imports, canvass contacts and erasures.

{% hint style="info" %}
**Screenshot:** The audit log, showing a table of events with columns for timestamp, action type, entity, user and a summary. The search filters at the top show action type, entity type, user and date range fields.
{% endhint %}

Use the search to filter by:

- **Action type**: for example `elector_edit`, `export` or `login`
- **Entity type**: for example `elector` or `activist_contact`
- **User**: a specific user's actions
- **Date range**

Export the full filtered log as a CSV.

---

## Subject access requests

When a data subject asks for a copy of all data held about them:

1. Go to **Compliance → Subject access requests → New request**.
2. Search for the individual by name and email.
3. Run a subject-access export.
4. Download a JSON file containing every record held about that person — registration details, canvass contacts, CRM records, email history and audit events.

{% hint style="info" %}
**Screenshot:** The subject access request form, showing a name and email search field, matched records and a Generate export button.
{% endhint %}

---

## Erasure requests

When a data subject asks for their data to be deleted:

1. Go to **Compliance → Erasure requests → New request**. Record the basis for the request (for example "subject's own request" or "no longer on register").
2. The request appears in the pending queue.
3. A second DPO, or the same DPO after review, approves or rejects it.
4. On approval, the system anonymises the record. Name, date of birth and identifiers are replaced with anonymised placeholders. The record is flagged as erased and an erasure event is written to the audit log.

Rejected requests are recorded with a reason and remain visible in the queue.

{% hint style="info" %}
**Screenshot:** The erasure request queue, showing pending requests with the subject's name, request date, basis and Approve / Reject buttons. A completed request shows the anonymisation timestamp.
{% endhint %}

---

## Record of processing activities (ROPA)

Go to **Compliance → ROPA** to see all data processing activities in the system.

{% hint style="info" %}
**Screenshot:** The ROPA view, showing a list of processing activities. Each row shows the activity name, purpose, legal basis, data categories, retention period and recipients.
{% endhint %}

Each activity shows:

- **Processing purpose**: why the data is processed
- **Legal basis**: the lawful basis under UK GDPR
- **Data categories**: what types of personal data are involved
- **Retention period**: how long the data is kept
- **Recipients**: who the data is shared with

Click **Export ROPA** to download a Markdown file for inclusion in formal compliance documentation.
