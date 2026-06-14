---
description: Create and manage campaigns, the core organising container for a ward.
icon: flag
---

# Campaigns

A campaign is the container for all your organising work in a ward. Door-knocking rounds, GOTV, leaflet drops and phonebanking all live inside one.

---

## Campaign types

| Type | Purpose |
|---|---|
| Target | Active campaign with full functionality: canvassing, GOTV, leaflet drops, phonebanking and posters. |
| Non-target | No active canvassing. Supports paperwork completion only. |
| Multi-ward | An umbrella that groups a set of single-ward campaigns under one name and code. |

---

## Creating a campaign

Go to **Campaigns** in the sidebar, then click **New campaign**.

{% hint style="info" %}
**Screenshot:** The new campaign form, showing the name field, ward lookup, campaign type selector and group assignment dropdown.
{% endhint %}

Fill in:

1. **Name**: a short label for the campaign, for example "Holloway North 2026"
2. **Ward**: type a ward name to search and select
3. **Type**: target, non-target or multi-ward
4. **Group**: which of your groups owns this campaign

Most campaigns are single-ward. Multi-ward campaigns group a set of single-ward campaigns under one name.

---

## Campaign dashboard

The campaign dashboard shows at a glance how the campaign is performing.

{% hint style="info" %}
**Screenshot:** The campaign dashboard, showing total electors, doors knocked, the G-score bar chart, known voters count and round overview table.
{% endhint %}

It includes:

- **Total electors, doors knocked and conversations held**
- **G-score distribution**: how many electors are recorded as strong supporters, weak supporters, undecided, weak opposition or strong opposition
- **Known voters**: electors confirmed as supporters or certain to vote
- **Round overview**: how many rounds are active, how much each covers and when it was last knocked

The **trend chart** shows doors knocked per day or per week, so you can read momentum over time.

---

## Filters

Filters let you target a subset of electors before you create a round or assign phonebanking. For example, you could create a round that only includes electors not yet contacted, or supporters in a particular street.

{% hint style="info" %}
**Screenshot:** The filter builder, showing a set of condition rows (ward, last contact, G-score) connected by AND/OR logic, with a count preview at the bottom.
{% endhint %}

To build a filter:

1. Open the campaign and go to the **Filters** tab.
2. Use the drag-and-drop logic builder to add conditions. Each condition can be based on ward, G-score, last contact date, registration status and more.
3. A count preview shows how many electors match before you save.
4. Give the filter a name and save it.

Saved filters can be:

- Applied when generating a round, so only matching electors are included
- Used as the call list for a phonebanking campaign

When assigning a round to a door-knocker, you assign a filter from the dropdown list.

---

## Exporting a campaign summary

From the campaign dashboard, click **Export** to download:

- **XLSX**: elector data and canvass statistics in a spreadsheet
- **PDF**: a formatted summary sheet with trend graphs, suitable for sharing

---

## Linking to an election

Campaigns must be linked to a Democracy Club ballot before GOTV, verification and paperwork features become available.

To link: go to the campaign's **Settings** tab, click **Link ballot** and search for the election by ward name. Once linked, the election date appears on the dashboard and polling stations can be imported.

---

## Door-knocker performance (organisers only)

The **Canvasser intel** view shows a matrix of how each door-knocker is performing: contacts per hour, G-score distribution and persuasion rate. It's visible to organisers and admins only, never to volunteers.
