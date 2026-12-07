+++
title = "Home"
description = "Open mSupply Introduction."
date = 2022-03-17T18:20:00+00:00
updated = 2022-03-17T18:20:00+00:00
draft = false
weight = 10
sort_by = "title"
template = "docs/page.html"

[extra]
lead = "The landing page"
toc = true
+++

## What's on display?

The `Home` page is the first page you see when you open a store. You can come back to it at any time by clicking `Home` in the main menu, or by pressing `Alt+D` (`Option+D` on a Mac).

![The home page](images/dashboard.png)

You can see some statistics for shipments and stock. Each panel is only shown if you have permission to view the records it counts, and some statistics are only shown when the related store preference is set.

- Replenishment
  - Inbound Shipments (inbound shipments that are not linked to a purchase order)
    - **Today**: Shows the number of inbound shipments created today
    - **This week**: The number created during the current week
    - **Not delivered**: Number of inbound shipments that have yet to be delivered
  - External inbound shipments (inbound shipments that are linked to a purchase order)
    - **Today**, **This week** and **Not delivered**: The same statistics as above, for external inbound shipments
  - Internal Orders
    - **Draft**: Shows the number of Internal Orders in `Draft` status
  - The `New inbound shipment` button at the bottom of the panel creates a new inbound shipment
- Distribution
  - Outbound Shipments
    - **Have not been shipped**: The number of Outbound Shipments that have not been set to `Shipped` (or later) status
  - Requisitions
    - **New**: The number of new Requisitions
    - **Emergency**: The number of new emergency Requisitions. Only shown when the store preference `Open mSupply: Uses program module` is on, and highlighted when there are any
  - The `New outbound shipment` button at the bottom of the panel creates a new outbound shipment
- Inventory Management
  - Expiring stock
    - **Expired batches**: The number of stock lines in the current store which have expired
    - **Batches expiring in a month**: The number of stock lines in the current store which will expire within the month
    - **Batches expiring in between 30 days and 90 days**:
      - The number of stock lines in the current store with expiry dates between 30 and 90 days from today (inclusive)
      - **Calculation:** Count Stocks where: `Expiry Date >= today + 30 days` **and** `Expiry Date <= today + 90 days`
    - **Batches expiring in _first threshold_ days to _second threshold_ days**:
      - Shows the number of stock lines in the current store that will expire between the first and second threshold days from today
      - Thresholds are set as [store preferences](/docs/manage/facilities/#available-preferences). Requires either the first or second preference to be set for this statistic to display.
      - **Calculation:** Count Stocks where: `Expiry Date >= today + first threshold` **and** `Expiry Date <= today + second threshold`

  - Stock levels
    - **Out of stock (items used in last _N_ months)**:
      - Uses the [Number of months to check for consumption when calculating out of stock products preference](/docs/manage/facilities/#available-preferences) to identify products which have been used recently. Only products that have consumption within the specified number of months are included. The statistic is only shown when this preference is set.
      - **Calculation:** Product is counted if `Stock on Hand = 0` and `Total Consumption > 0` during the selected period.
    - **Out of stock (all items)**: The item is visible in this store, but has no stock recorded
    - **Products at risk of being out of stock**:
      - Uses the [Number of months threshold to show low stock alerts for products](/docs/manage/facilities/#available-preferences) to determine the threshold for this statistic. The statistic is only shown when this preference is set. Hover over the information icon beside it to see an explanation.
      - **Calculation:** Product is counted if `Months of stock < Number of months threshold to show low stock alerts for products preference`.
    - **Items with less than _N_ months of stock**: Which is based on the average monthly consumption (AMC) for this item in the current store. _N_ is the store's understock threshold
    - **Items with more than _N_ months of stock**: As above, based on AMC for the item in the current store. _N_ is the store's overstock threshold. If the [Number of months threshold to show overstock alerts for products](/docs/manage/facilities/#available-preferences) preference is set, an extra statistic with the same wording counts the items with more months of stock than that preference
    - **Total items**: A count of the number of items in this store
  - The `Order more` button at the bottom of the panel creates a new internal order

- Prescriptions (only shown in dispensary stores, to users with the `View/edit prescription` permission)
  - Prescription
    - **Ready to dispense**: The number of [prescriptions](/docs/dispensary/prescriptions/) which have been sent to the pharmacy and are waiting to be dispensed
    - **Dispensed this week**: The number of prescriptions dispensed since Monday of the current week
  - The `New prescription` button at the bottom of the panel creates a new prescription

Clicking on the headings (e.g. `Inbound Shipments`, `Outbound Shipments` etc) will take you to the list of those items.
In addition, clicking on the text beside an item (e.g. `Have not been shipped`) will take you to a view which gives you a list which is filtered to show all the records which match the condition listed.
