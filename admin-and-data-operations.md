---
description: User management, group structure, background jobs and data quality tools.
icon: gear
---

# Admin and data operations

---

## User management

Manage all users in your organisation at `/auth/users`.

- **Create a user**: sends an invite email
- **Activate or deactivate**: controls access without deleting the account
- **Reset a password**: the user is prompted to set a new one on next login
- **Assign roles**: see [Roles and permissions](roles-and-permissions.md)
- **Cancel invites**: withdraws an outstanding invitation before it's accepted

---

## Group and geography management

Build and maintain the group hierarchy and geographic assignments.

- Create child groups (sub-branches)
- Assign wards, local authority districts and constituencies to groups by GSS code search
- Remove geography assignments
- View the full group tree

Once a ward is assigned to a group, all organisers in that group can run campaigns in that ward.

---

## Background jobs

The job runner dashboard shows all registered background jobs.

- Start a job manually
- Monitor a running job's progress, streamed in real time
- Cancel a running job

---

## Democracy Club sync

The admin panel shows the status of the Democracy Club integration:

- Last successful sync date
- Cursor position: how far through Democracy Club's event stream the sync has consumed
- Record counts for elections, candidates and polling stations

---

## Geography file status

Shows which boundary files are loaded (ward, local authority district and constituency) and when each was last updated. Missing boundaries prevent map views from working.

---

## Census data status

Shows which census datasets are imported (output-area-level population, ethnicity, age and housing tenure) and when. Missing census data prevents the Insights section from loading.

---

## UPRN match proposals

When the geocoder proposes a new address-to-UPRN match it can't confirm automatically, it creates a proposal for admin review.

Each proposal shows the address text and the proposed UPRN side by side. Accept to apply the link permanently or reject to discard it. Batch accept and reject are available for high-confidence sets.

---

## Google Maps API key

Configure a Google Maps API key for address-level geocoding. Without a key, the system uses Nominatim, which is less precise for individual addresses.
