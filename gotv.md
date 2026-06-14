---
description: Manage polling stations, tellers, and knock-up rounds on polling day.
icon: ballot-check
---

# Get out the vote (GOTV)

GOTV workflows are used on polling day and in the days leading up to it. The campaign must have a linked Democracy Club ballot with a confirmed polling date before GOTV features are available.

---

## Polling stations

### Importing stations

An organiser triggers a sync with Democracy Club. The sync fetches every polling station for the ward — including address and which electors vote there.

### Teller coverage blocks

Each polling station has a timeline of coverage blocks — typically one per hour or two-hour slot on polling day. An organiser assigns teller volunteers to blocks. Volunteers can also sign themselves up to open blocks.

---

## Telling

When you're on a teller shift, open your teller view. You'll see a search field and a register number input.

As voters arrive:

1. Enter the elector's polling number (from their polling card) or search by name.
2. The system marks that elector as having voted.

This data feeds directly into the knock-up calculation.

---

## Knock-up rounds

A knock-up round is a list of known supporters who have not yet voted. The organiser generates one from the campaign's known supporters, excluding anyone already marked as voted by tellers.

Knock-up rounds are assigned to volunteers in the same way as canvass rounds.

---

## Knock-up field view

Your street list shows electors to visit. For each address, record an outcome:

| Outcome | Meaning |
|---|---|
| Voted (went/going) | Elector has voted or is heading out |
| Not in | No answer |
| Away for the day | Known to be out |
| Unwell | Unable to get to the polls |
| Hostile | Does not want a visit |
| Dead | Register entry is outdated |

"Voted" and "Dead" addresses are automatically removed from further visits.

### Knock cooldown

After a visit, the same address won't reappear for a configurable period (e.g. 2 hours). Your organiser sets this in GOTV settings.

---

## GOTV dashboard

Organisers see:

- **Turnout percentage** — teller marks as a proportion of known supporters
- **Voted count** vs total known supporters
- **Knock-up progress** — addresses visited and remaining
- **Teller coverage** — which stations have a teller right now
