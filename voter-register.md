---
description: Import, browse, and maintain your voter register data.
icon: address-book
---

# Voter register

## Importing a register

The import wizard is designed for the CSV or XLSX file delivered by your local authority.

### Step 1 — Upload

Upload the file and select:

- Which ward (or set of wards) the data covers
- The register date (the snapshot date on the file)

### Step 2 — Column mapping

The system shows the first rows of your file. Drag and drop column headers to map them to known fields (name, address, polling number, date of birth, etc.).

Save your mapping and it'll be reused automatically for future imports from the same council.

### Step 3 — Commit

For small files the import runs in the browser and shows a progress bar. For large files it's queued as a background job — you can leave the page and come back. The job status is shown on the import history page.

---

## Matching and deduplication

The import uses probabilistic matching to detect when a newly imported elector is the same person as an existing one (e.g. same name and address with a slightly different spelling).

- Matches above the confidence threshold are applied automatically.
- Borderline matches go to a review queue.

### Match review

The review queue shows uncertain matches side by side — the existing record on the left, the incoming record on the right. For each pair, choose:

- **Link** — same person, merge the records
- **Keep separate** — different people, leave as two records
- **Skip** — come back to this one later

---

## Browsing the register

The elector browser is a searchable, filterable table of all electors in your group's geographic scope.

Search by name, postcode, or street. Filter by ward, registration status (active or deregistered), or marker.

---

## Viewing an elector

Click any elector to open their detail page:

- Current registration details (name, address, polling number, date of birth)
- All previous canvass contacts (G-score, notes, date, door-knocker)
- Registration history
- Linked activist contact record (if linked)

---

## Editing an elector

Data managers and admins can correct an elector's name, address, date of birth, register number, or status. All changes are logged in the audit trail.

---

## Bulk status updates

From the elector browser, select multiple electors and bulk-set them as active or deregistered. This is used to process erasure requests or handle mass-deregistration after a ward review.
