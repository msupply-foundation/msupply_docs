+++
title = "Activities"
description = "Activity and campaign management"
date = 2025-06-11T16:20:00+00:00
updated = 2026-12-08T00:00:00+00:00
draft = false
weight = 6
sort_by = "weight"
template = "docs/page.html"

[extra]
toc = true
top = false
+++

The Activities section (previously called Campaigns) is where you can view and manage activities. This allows you to associate stock lines with a particular activity and distinguish it from regular stock. An example is within a vaccine supply chain, where vaccines may be allocated to regular stock or be part of a vaccination drive (a campaign).

Each activity has a kind:

- **Campaign**: a time-limited activity such as a vaccination drive
- **Routine**: ongoing, regular activity

## Viewing activities

Choose `Manage` > `Activities` in the navigation panel.

You will be presented with a list of activities:

![campaign list](images/campaign_list.png)

The following columns are shown:

| Column   | Description                                   |
| :------- | :-------------------------------------------- |
| **Name** | The name of the activity                      |
| **Code** | The code of the activity                      |
| **Kind** | The kind of activity: `Campaign` or `Routine` |

Click on an activity to edit it. To delete activities, tick their checkboxes and click `Delete`.

## Adding a new activity

To add a new activity, click the `New activity` button in the top right.

You can now enter a name (required), an optional code and the kind of activity (`Campaign` or `Routine`).

From this screen, click

- `Save` to save, or
- `Cancel` at any time to revert your changes

![create campaign](images/create_campaign.png)

Adding, editing and deleting activities needs permission to edit central data.

## Assigning an activity

You can assign an activity to a stock line in the [Stock](/docs/inventory/stock-view/#creating-a-new-stock-line-positive-adjustment) page.
