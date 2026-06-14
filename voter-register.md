---
description: Import, browse and maintain your voter register data.
icon: address-book
---

# Voter register

The voter register is your full list of electors, imported from the CSV or XLSX file your local authority sends out. It's the foundation for door-knocking rounds, GOTV and elector browsing.

Find it under **Campaigns → Data** in the sidebar.

---

## Importing a register

### Step 1: Upload

Go to **Campaigns → Data → Imports → New import**.

{% hint style="info" %}
**Screenshot:** The new import page, showing the file upload area and the register date picker.
{% endhint %}

Upload your CSV or XLSX file. Also set:

- **Register date**: the snapshot date printed on the file from your local authority
- **Geographic scope**: whether the file covers a ward, a local authority district or a constituency — and which one

If you've uploaded a file with the same column layout before, the system applies your saved mapping automatically and you can skip straight to reviewing and committing.

### Step 2: Column mapping

The import shows the first rows of your file. For each column in your file, select the matching field in Cadrify (name, address, polling number, date of birth, registration status and so on). Required fields are marked.

{% hint style="info" %}
**Screenshot:** The column mapping view, showing the first rows of the uploaded file as a preview table and a set of dropdowns to map each source column to a target field.
{% endhint %}

Save the mapping. Cadrify will reuse it the next time you upload a file with the same columns from the same council.

You can also choose whether this is a **full refresh** (the file replaces all existing records in the scope) or an **incremental update** (new and changed records are merged in, existing records not in the file are left alone).

### Step 3: Commit

Review the summary — total rows, matched records and any validation warnings — then click **Commit**.

For small files, the import completes immediately and you'll see a result summary. For large files, the import runs as a background job. You can leave the page and return — the job's progress is shown on the imports history page.

{% hint style="info" %}
**Screenshot:** The import confirmation screen, showing a summary of rows parsed, records to be created, records to be updated and any warnings, with a Commit button.
{% endhint %}

---

## Matching and deduplication

When an incoming elector looks like an existing record — same name and address with a slightly different spelling, for example — the import uses probabilistic matching to decide whether they're the same person.

High-confidence matches are applied automatically. Borderline matches go to a review queue.

### Match review

Go to **Campaigns → Data → Match review** to work through uncertain matches.

{% hint style="info" %}
**Screenshot:** The match review view, showing two records side by side — the existing record on the left and the incoming record on the right — with Link, Keep separate and Skip buttons.
{% endhint %}

For each pair:

- **Link**: same person — merge the records
- **Keep separate**: different people — leave them as two distinct records
- **Skip**: come back to this one later

---

## Browsing the register

Go to **Campaigns → Data → Electors** for a searchable, filterable table of all electors in your group's geographic scope.

{% hint style="info" %}
**Screenshot:** The elector browser, showing a table of electors with columns for name, address, ward, registration status and last canvass contact. The search bar and filter dropdowns are at the top.
{% endhint %}

Search by name, postcode or street. Filter by ward, registration status (active or deregistered) or marker.

---

## Viewing an elector

Click any elector to open their detail page:

{% hint style="info" %}
**Screenshot:** An elector detail page, showing their registration details at the top, a timeline of canvass contacts below and a link to their activist contact record on the right.
{% endhint %}

- **Registration details**: name, address, polling number and date of birth
- **Canvass contacts**: every contact recorded for this elector, with G-score, notes, date and door-knocker
- **Registration history**: changes to their registration over time
- **Linked activist contact record**, if one exists in your CRM

---

## Editing an elector

Data managers and admins can correct an elector's name, address, date of birth, polling number or status. Click **Edit** on the elector detail page. All changes are logged in the audit trail.

---

## Bulk status updates

From the elector browser, tick the checkboxes next to one or more electors and use the **Bulk action** dropdown to set them as active or deregistered. This is useful after receiving erasure requests or following a ward review from your local authority.
