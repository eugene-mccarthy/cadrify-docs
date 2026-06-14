---
description: Manage polling stations, tellers and knock-up rounds on polling day.
icon: ballot-check
---

# Get out the vote (GOTV)

GOTV tools are for polling day and the days leading up to it. The campaign must have a linked Democracy Club ballot with a confirmed polling date before any of this becomes available.

---

## Polling stations

### Importing stations

An organiser triggers a sync with Democracy Club. The sync fetches every polling station for the ward, including its address and the electors registered to vote there.

### Teller coverage blocks

Each polling station has a timeline of coverage blocks, typically one per hour or per two-hour slot on polling day. Organisers fill blocks by assigning teller volunteers. Volunteers can also sign themselves up to any open block.

---

## Telling

When you're on telling duty, open your teller view. You'll see a search field and a register number input.

As voters arrive:

1. Enter the elector's polling number from their polling card, or search by name.
2. The system marks that elector as having voted.

That data feeds the knock-up calculation directly.

---

## Knock-up rounds

A knock-up round is a list of known supporters who haven't voted yet. The organiser generates one from the campaign's known supporters, excluding anyone already marked as voted by tellers.

Knock-up rounds are assigned to volunteers the same way as canvass rounds.

---

## Knocking up

Your street list shows the electors to visit. At each address, record an outcome.

| Outcome | When to use it |
|---|---|
| Voted, going now | Elector has voted or is heading out |
| Not in | No answer |
| Away for the day | Known to be out |
| Unwell | Can't get to the polls |
| Hostile | Doesn't want a visit |
| Dead | Register entry is outdated |

Electors marked as voted or dead are removed from further visits automatically.

### Knock cooldown

After a visit, a configurable period passes before the same address reappears. Your organiser sets this in GOTV settings, for example two hours between visits to the same door.

---

## GOTV dashboard

The organiser sees:

- Turnout percentage: teller marks as a proportion of known supporters
- Voted count vs total known supporters
- Knock-up progress: addresses visited and remaining
- Teller coverage: which stations have a teller on duty right now
