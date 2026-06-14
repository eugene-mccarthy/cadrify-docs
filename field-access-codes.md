---
description: Give walk-in volunteers temporary access to a task without a full account.
icon: qrcode
---

# Field access codes

Field access codes are QR codes that give a volunteer temporary access to a specific task — without needing a full user account. They're ideal for walk-in volunteers, leaflet delivery teams and short-term event helpers who won't be logging in regularly.

---

## Creating a code

Go to **Field access** in the sidebar, then click **New code**.

{% hint style="info" %}
**Screenshot:** The new field access code form, showing the task type selector, identity policy radio buttons, expiry fields and data exposure options.
{% endhint %}

Configure:

- **Task**: which task the code unlocks. Options are:
  - A door-knock round
  - A leaflet round
  - A GOTV knock-up round
  - A teller shift
  - A phonebanking campaign
  - An event check-in

- **Identity policy**: how much information the volunteer must provide before getting access
  - **Anonymous**: no details required
  - **Name required**: first and last name
  - **Contact details required**: name, phone and email
  - **Existing user**: the volunteer must have an account — the code acts as a login shortcut

- **Expiry**: when the code stops working. Set a date and time, a maximum number of claims, or both. Once either limit is reached, the code deactivates.

- **Data exposure**: what the volunteer can see when they open the task
  - **Full household**: addresses, elector names and contact history
  - **Filtered electors**: addresses and names, no history
  - **Addresses only**: street addresses with no elector details

- **Offline mode**: whether the task can be cached on the device so the volunteer can work without a mobile signal

---

## Generating the QR code

Once created, the code has a printable page showing the QR code, a short URL and the expiry date. Print it and hand it out on the day, or paste the link into an email.

{% hint style="info" %}
**Screenshot:** The printable QR code page, showing a large QR code, the short URL below it and the expiry date at the bottom.
{% endhint %}

---

## The volunteer's experience

When a volunteer scans the code:

1. They land on the claim page.
2. If the identity policy requires details, they enter them.
3. They go straight to the task — the street list, the map or the check-in screen.

No login or account needed. The system records who claimed the code, when and from which device.

{% hint style="info" %}
**Screenshot:** The claim page a volunteer sees after scanning, showing a name and email form (if identity is required) and a large Continue button.
{% endhint %}

---

## Revoking a code

To deactivate a code before it expires, go to the code's detail page and click **Revoke**. From that point, scanning it shows a message that the code is no longer active.

---

## Claim audit

The code detail page lists every claim: the claim time, device and, if identity was required, the volunteer's name and contact details.

{% hint style="info" %}
**Screenshot:** The claim audit table, showing claim time, device type, name and contact details for each volunteer who scanned the code.
{% endhint %}
