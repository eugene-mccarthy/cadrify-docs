---
description: User management, group structure, background jobs and data quality tools.
icon: gear
---

# Admin and data operations

The Admin section is for users with the **Admin** role. Find it under **Admin** in the sidebar.

---

## User management

Go to **Admin → Users** to manage everyone in your organisation.

{% hint style="info" %}
**Screenshot:** The users list, showing a table of users with columns for name, email, role, group and status, and an Invite user button at the top right.
{% endhint %}

From here you can:

- **Invite a user**: enter their email address and assign a role. They'll receive an invitation email with a setup link.
- **Activate or deactivate**: suspend access without deleting the account. A deactivated user cannot log in but their history is preserved.
- **Reset a password**: the user is prompted to set a new one on next login.
- **Assign roles**: see [Roles and permissions](roles-and-permissions.md).
- **Cancel an invite**: withdraw an outstanding invitation before it's been accepted.

---

## Group and geography management

Go to **Admin → Groups** to build and maintain the group hierarchy.

{% hint style="info" %}
**Screenshot:** The group tree view, showing the organisation at the top with child groups nested below, and an Edit button on each group.
{% endhint %}

From a group's edit page you can:

- Create child groups (sub-branches)
- Assign wards, local authority districts and constituencies to the group by searching for the GSS code or name
- Remove geography assignments
- View the full group tree

Once a ward is assigned to a group, all organisers in that group can run campaigns in that ward.

---

## Background jobs

Go to **Admin → Jobs** to manage long-running background tasks such as register imports, integration syncs and geocoding batches.

{% hint style="info" %}
**Screenshot:** The jobs dashboard, showing a list of registered job types with Run, Cancel and Progress buttons.
{% endhint %}

From here you can:

- Start a job manually
- Watch a running job's live progress, streamed in real time
- Cancel a running job

---

## Democracy Club sync

Go to **Admin → Integrations → Democracy Club** to see the status of the Democracy Club integration.

{% hint style="info" %}
**Screenshot:** The Democracy Club integration status panel, showing last sync date, cursor position and record counts for elections, candidates and polling stations.
{% endhint %}

The panel shows:

- Last successful sync date
- Cursor position: how far through Democracy Club's event stream the sync has consumed
- Record counts for elections, candidates and polling stations

---

## Geography file status

Go to **Admin → Data → Geography** to see which boundary files are loaded.

The table shows ward, local authority district and constituency boundaries, and when each was last updated. If a boundary file is missing, map views won't work for that geography level.

---

## Census data status

Go to **Admin → Data → Census** to see which census datasets are imported.

Missing census data prevents the Insights section from loading demographic charts and benchmarks.

---

## UPRN match proposals

When the geocoder identifies a possible address-to-UPRN match it can't confirm automatically, it creates a proposal for admin review.

Go to **Admin → Data → UPRN proposals**.

{% hint style="info" %}
**Screenshot:** The UPRN proposals list, showing each proposed match as a pair of columns: the text address on the left and the candidate UPRN and its mapped address on the right, with Accept and Reject buttons.
{% endhint %}

For each proposal, review the address text and the candidate UPRN side by side, then:

- **Accept**: apply the link permanently
- **Reject**: discard the proposal

Batch accept and reject are available for high-confidence sets.

---

## Google Maps API key

Go to **Admin → Settings → Geocoding** to configure a Google Maps API key for address-level geocoding.

Without a key, the system uses Nominatim, which is less precise for individual addresses but works at no cost. If precise address geocoding matters for your canvassing, add a Google Maps key here.
