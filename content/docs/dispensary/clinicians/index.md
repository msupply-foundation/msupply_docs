+++
title = "Clinicians"
description = "View and Manage CLinicians."
date = 2022-03-19
updated = 2026-12-08T00:00:00+00:00
draft = false
weight = 2
sort_by = "weight"
template = "docs/page.html"

[extra]
toc = true
top = false
+++

The list of all available clinicians can be viewed on this page.

## Viewing Clinicians

To use clinicians, ensure that your store is set to `Dispensary` mode (see the [virtual stores](https://docs.msupply.org.nz/other_stuff:virtual_stores#store_type) documentation for how to do this).

### Open the Clinicians Menu

Click on `Dispensary` > `Clinicians` in the navigation panel.

![Dispensary navigation menu showing Clinicians option](/docs/dispensary/images/clinicians_dispensary_menu.png)

You will be presented with a list of clinicians visible to your store.

### Clinicians List

![Clinicians list view showing columns for Code, First name, Last name, Initials, Mobile, and Gender](/docs/dispensary/images/clinicians-list-view.png)

1. The list of clinicians is divided into 8 columns:

| Column         | Description                   |
| :------------- | :---------------------------- |
| **Code**       | The code of the clinician     |
| **First name** | First name                    |
| **Last name**  | Last name                     |
| **Initials**   | The clinician's initials      |
| **Mobile**     | The clinician's mobile number |
| **Gender**     | Gender                        |

2. The list can display a fixed number of clinicians per page. The total number of clinicians is shown as `N rows` at the top right of the list.

![Row count showing the total number of clinicians in the list](../../images/list_showing.png)

3. If you have more clinicians than the current limit, you can navigate to the other pages by tapping on the page number or using the right or left arrows (bottom right corner). The page numbers only appear when there is more than one page.

![Page navigation controls with page numbers and arrows](../../images/list_pagenumbers.png)

4. You can also select a different number of rows to show per page from the table settings (the gear icon at the top right of the list).

![Table settings open from the gear icon, showing the rows per page selector](../../images/rows-per-page-select.png)

## Creating Clinicians

You will need the permission [Can Add Clinicians](/docs/settings/permissions/) to be able to add a new clinician.

Currently, clinicians can only be created from a prescription - either while creating a <a href="/docs/dispensary/dispensing/#creating-a-dispensing-record">new dispensing record</a> or editing an <a href="/docs/dispensary/dispensing/#changing-the-clinician">existing one.</a> They can also be created from a <a href="/docs/dispensary/prescriptions/#creating-a-prescription">prescription</a>.

<div class="note">

Support for adding and editing clinicians outside of the prescriptions module will be available in future versions of Open mSupply

</div>
