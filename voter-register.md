---
description: Import, browse and maintain your voter register data.
icon: address-book
---

# Voter register

## Importing a register

The import wizard handles the CSV or XLSX file delivered by your local authority.

### Upload

Upload the file, then select which ward or wards the data covers and the register date (the snapshot date on the file).

### Column mapping

The system shows the first rows of your file. Drag column headers to map them to known fields: name, address, polling number, date of birth and so on.

Save the mapping and it'll be reused for future imports from the same council.

### Committing the import

For small files, the import runs in the browser tab and shows a progress indicator. For large files, it's queued as a background job. You can leave the page and return. Job status is shown on the import history page.

---

## Matching and deduplication

The import uses probabilistic matching to detect when an incoming elector is the same person as an existing record, for example the same name and address with a slightly different spelling.

Matches above the confidence threshold are applied automatically. Borderline matches go to a review queue.

### Match review

The review queue shows uncertain matches side by side: the existing record on the left, the incoming record on the right. For each pair, choose one option.

- **Link**: same person, merge the records
- **Keep separate**: different people, leave as two records
- **Skip**: come back to this one later

---

## Browsing the register

The elector browser is a searchable, filterable table of all electors in your group's geographic scope.

Search by name, postcode or street. Filter by ward, registration status (active or deregistered) or marker.

---

## Viewing an elector

Click any elector to open their detail page:

- Current registration details: name, address, polling number and date of birth
- All previous canvass contacts with G-score, notes, date and door-knocker
- Registration history
- Linked activist contact record, if one exists

---

## Editing an elector

Data managers and admins can correct an elector's name, address, date of birth, register number or status. All changes are logged in the audit trail.

---

## Bulk status updates

From the elector browser, select multiple electors and bulk-set them as active or deregistered. This handles erasure requests or mass-deregistration after a ward review.
