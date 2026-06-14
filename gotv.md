---
description: Manage polling stations, tellers and knock-up rounds on polling day.
icon: ballot-check
---

# Get out the vote (GOTV)

GOTV tools are for polling day and the days leading up to it. Before any GOTV features appear, the campaign must have a linked Democracy Club ballot with a confirmed polling date. See [Campaigns](campaigns.md#linking-to-an-election).

---

## Polling stations

### Importing stations

From the campaign's GOTV tab, click **Sync polling stations**. This pulls in every polling station for the ward from Democracy Club, including its address and the electors assigned to vote there.

{% hint style="info" %}
**Screenshot:** The polling stations tab, showing a list of stations with their addresses and elector counts, plus a Sync polling stations button.
{% endhint %}

### Teller coverage timeline

Each polling station has a timeline showing coverage slots across polling day — typically one slot per hour or per two-hour block. Organisers create coverage by assigning teller volunteers to open slots. Volunteers can also sign themselves up to any open slot.

{% hint style="info" %}
**Screenshot:** The coverage schedule for a polling station, showing hourly slots across the day. Filled slots show the teller's name; empty slots have an Assign button.
{% endhint %}

---

## Telling

When you're on telling duty at a polling station, open your teller assignment. You'll see a search field and a polling number input.

As each voter arrives at the polling station:

1. Enter the number from their polling card (their polling number), or type their name to search.
2. Confirm — the system marks that elector as having voted.

That data feeds the knock-up calculation directly: anyone marked as voted is removed from knock-up rounds automatically.

{% hint style="info" %}
**Screenshot:** The teller view, showing the polling number input at the top and a list of recently marked voters below.
{% endhint %}

---

## Knock-up rounds

A knock-up round is a list of known supporters who haven't voted yet. The organiser generates one from the campaign's known supporters, excluding anyone the tellers have already marked as voted.

Knock-up rounds are assigned to volunteers the same way as canvass rounds — from the GOTV rounds page within the campaign.

---

## Knocking up

Your street list for a knock-up round shows the electors to visit. At each address, record an outcome.

{% hint style="info" %}
**Screenshot:** The knock-up street list on mobile, showing addresses with elector names and outcome buttons.
{% endhint %}

| Outcome | When to use it |
|---|---|
| Voted, going now | The elector says they've voted or are heading to the polls |
| Not in | No answer at the door |
| Away for the day | Known to be out all day |
| Unwell | Cannot get to the polling station |
| Hostile | Does not want a visit |
| Dead | The register entry is out of date |

Electors marked as voted or dead are removed from the list automatically. They won't appear in future knock-up rounds.

### Knock cooldown

After you visit an address, it won't reappear on knock-up lists until a configurable period has passed. Your organiser sets the cooldown in the campaign's GOTV settings — for example, two hours between visits to the same door.

---

## GOTV dashboard

The organiser's GOTV dashboard shows:

- **Turnout percentage**: teller marks as a proportion of known supporters
- **Voted count vs total known supporters**
- **Knock-up progress**: addresses visited and remaining
- **Teller coverage**: which stations have a teller on duty right now

{% hint style="info" %}
**Screenshot:** The GOTV dashboard, showing the turnout percentage ring, voted count, knock-up progress bar and a coverage grid showing each polling station and whether it's currently covered.
{% endhint %}
