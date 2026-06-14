---
description: Give walk-in volunteers temporary access to a task without a full account.
icon: qrcode
---

# Field access codes

Field access codes are QR codes that give temporary access to a specific task without requiring a full user account. They're used for walk-in volunteers, leaflet delivery teams, and short-term event helpers.

---

## Creating a code

Go to **Field access → Create code** and configure:

- **Task** — what the code unlocks: a door-knock round, leaflet round, or event check-in
- **Identity policy** — how much information the volunteer must provide:
  - *Anonymous* — no details required
  - *Name required* — first and last name before access
  - *Contact details required* — name, phone, and email before access
  - *Existing user* — must be a registered user; the code acts as a login shortcut
- **Expiry** — when the code expires (by date/time or after N claims)
- **Data exposure** — what the volunteer can see (addresses, contact history, notes)
- **Offline mode** — whether the device can cache the round for use without connectivity

---

## Generating the QR code

Once created, the code has a printable page showing:

- The QR code itself
- A human-readable short URL
- The expiry date

Print it and hand it out, or embed it in an email.

---

## Volunteer claim flow

When a volunteer scans the QR code:

1. They land on the claim page.
2. If the identity policy requires details, they enter them before proceeding.
3. They go straight to the assigned task — the street list, map, etc.
4. They can work without creating an account.

The system records who claimed the code, when, and from which device.

---

## Revoking a code

Revoke a code at any time from the code detail page. From that point, scanning it shows a "this code is no longer active" message.

---

## Claim audit

The code detail page shows all claims: device ID, claim time, and (if identity was required) the volunteer's name and contact details.
