---
description: Give walk-in volunteers temporary access to a task without a full account.
icon: qrcode
---

# Field access codes

Field access codes are QR codes that give temporary access to a specific task without a full user account. They're used for walk-in volunteers, leaflet delivery teams and short-term event helpers.

---

## Creating a code

Go to **Field access → Create code** and configure:

- **Task**: which task the code unlocks, a door-knock round, a leaflet round or an event check-in
- **Identity policy**: how much information the volunteer must provide before getting access
  - Anonymous: no details required
  - Name required: first and last name
  - Contact details required: name, phone and email
  - Existing user: must be a registered user. The code acts as a login shortcut.
- **Expiry**: when the code expires, by date and time or after N claims
- **Data exposure**: what the volunteer can see, such as addresses, contact history or notes
- **Offline mode**: whether the device can cache the round for use without connectivity

---

## Generating the QR code

Once created, the code has a printable page with the QR code, a short URL and the expiry date. Print it and hand it out, or embed it in an email.

---

## The volunteer's experience

When a volunteer scans the code:

1. They land on the claim page.
2. If the identity policy requires details, they enter them.
3. They go straight to the task, the street list, the map and so on.

No account needed. The system records who claimed the code, when and from which device.

---

## Revoking a code

Revoke a code at any time from the code detail page. From that point, scanning it shows a message that the code is no longer active.

---

## Claim audit

The code detail page shows all claims: device ID, claim time and, if identity was required, the volunteer's name and contact details.
