+++
title = "Demographics"
description = "Demographic indicators"
date = 2022-05-17T16:20:00+00:00
updated = 2026-12-08T00:00:00+00:00
draft = false
weight = 2
sort_by = "weight"
template = "docs/page.html"

[extra]
toc = true
top = false
+++

The Demographics section is where you can view and manage future projections for different Demographic Indicators. This population data can then be used to estimate the required cold storage capacity for upcoming immunization programs.

Demographics management is only available on the [Open mSupply Central Server](/docs/getting-started/central-server).

## Configuration

Currently, `Demographics` features are enabled as part of the `Vaccine` module.

To begin, enable the store preference for `mobile: Uses Vaccine Module` (see the [store preferences](https://docs.msupply.org.nz/other_stuff:virtual_stores#preferences_tab) documentation for how to do this).

## Viewing Demographics Indicators

Choose `Manage` > `Demographics` in the navigation panel.

![goto: demographics](images/goto_demographics.png)

You will be presented with a list of Demographic Indicators:

![indicators](images/indicators.png)

The following columns are shown:

| Column                   | Description                                                                                     |
| :----------------------- | :---------------------------------------------------------------------------------------------- |
| **Name**                 | The name of the demographic                                                                     |
| **Percentage**           | Percentage of the general population included in this demographic                               |
| **Current population**   | The calculated population of that demographic, based on the `Percentage`                        |
| **Year 1** to **Year 5** | Population projections for 5 future years, based on the growth percentage in each column header |

## Yearly growth percentage

For each year, you can enter the predicted population growth percentage in the box in that year's column header (next to `Year 1`, `Year 2` and so on). This can be a positive or negative number. As you edit the growth percentage, you will notice the population projections update.

- Click `Save` at the bottom of the screen once you are happy with your changes
- OR: Click `Cancel` at any time to revert your changes

## General population

All calculations are based on the current `General population`. To begin, enter the current population in the `Current population` column of the `General population` row:

![population](images/population.png)

## Adding a new indicator

To add a new demographic indicator, click the `New indicator` button in the top right.

This will add a new row to the table. You can now enter a name for the demographic, and the percentage of the population included.

- Click `Save` once you are happy with your changes
- OR: Click `Cancel` at any time to revert your changes

![add new indicator](images/add_indicator.png)

## Permissions & Restrictions

Demographics are only visible on the [Open mSupply Central Server](/docs/getting-started/central-server) and requires the [`mobile: Uses vaccine module`](https://docs.msupply.org.nz/cold_chain_equipment:mobile?s[]=vaccine#enable_the_vaccine_module_for_the_mobile_store) store preference.

![mSupply Store Preference Vaccine Module](images/vaccine_module.png)

To Create, Edit or Delete Demographics you need the `Can modify central data` permission, enabled in the [omSupply Permissions Tab](https://docs.msupply.org.nz/admin:managing_users?s[]=permission#open_msupply_permissions_tab) on your Central Store.

![Can Modify Central Data Permission](images/can_modify_central.png)
