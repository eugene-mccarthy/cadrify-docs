---
description: User management, group structure, background jobs, and data quality tools.
icon: gear
---

# Admin and data operations

---

## User management

Manage all users in your organisation at `/auth/users`:

- **Create a user** — sends an invite email
- **Activate or deactivate** a user
- **Reset a password**
- **Assign roles**
- **Cancel outstanding invites**

---

## Group and geography management

Manage the group hierarchy and geographic assignments:

- Create child groups (sub-branches)
- Assign wards, LADs, and constituencies to groups by GSS code search
- Remove geography assignments
- View the group tree

Once a ward is assigned to a group, all organisers in that group can run campaigns in that ward.

---

## Background jobs

The job runner dashboard shows all registered background jobs. You can:

- Start a job manually
- See the status of running jobs (with progress where the job reports it)
- Cancel a running job

Job progress streams in real time — no need to reload.

---

## Democracy Club sync

The admin panel shows the Democracy Club integration status:

- Last successful sync date
- Cursor position (how far through DC's event stream the sync has consumed)
- Record counts (elections, candidates, polling stations)

---

## Geography file status

Shows which boundary files are loaded (ward, LAD, constituency) and when last updated. Missing boundaries prevent map views from working.

---

## Census data status

Shows which census datasets have been imported (OA-level population, ethnicity, age, housing tenure) and when. Missing census data prevents the Insights section from showing.

---

## UPRN match proposals

When the geocoder proposes a new address-to-UPRN match it can't confirm automatically, it creates a proposal for admin review.

Each proposal shows the address text and the proposed UPRN side by side. Admins accept (apply the link permanently) or reject (discard the proposal). Batch accept/reject is available for high-confidence sets.

---

## Google Maps API key

Admins can configure a Google Maps API key for per-address geocoding. Without a key, the system falls back to Nominatim, which is less precise for individual addresses.
