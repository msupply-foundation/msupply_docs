+++
title = "Program Indicators"
description = "Program Indicators"
date = 2023-05-19T00:00:00+00:00
updated = 2023-05-19T00:00:00+00:00
draft = false
weight = 62
sort_by = "weight"
template = "docs/page.html"

[extra]
lead = "Collecting data metrics across mSupply stores"
toc = true
top = false
+++

The term 'Program Indicators' refers to a set of configurable survey questions which can be answered as part of a program requisition. They are recorded against the period of the program requisition and used for reporting purposes.

## Enabling Program Indicators

Program Indicators are configured on the mSupply central server. See
documentation
[here](https://docs.msupply.org.nz/items:programs#adding_indicators_to_a_program).

## Internal Orders

1. Create a [program Internal
   Order](/docs/programs/requisitions/#creating-a-program-internal-order).
2. Click on the `Indicators` tab

![Indicators tab](images/internal_order_indicator_tab.png)

<div class='note'>
The <code>Indicators</code> tab is only shown on a program Internal Order that is not an emergency order, whose supplier is an mSupply store, and whose program has indicators.
</div>

3. Click on one of the indicators in the `Indicators` list on the left. The first indicator is selected when you open the tab. Each indicator is shown as its code and name, for example `Regimen Code1 - Patients on first-line regimen`.

![Indicators edit](images/internal_order_indicator_edit.png)

From here you can enter in the data, as configured for each indicator of this
program. Each value is saved automatically shortly after you stop typing; there is no save button. Once the Internal Order has been sent, the values can no longer be edited.

If your store is a supplying store and the store preferences `Use consumption &
stock from customers for internal orders` and `Show extra fields on requisitions` are enabled

![Use consumption & stock from customers for internal orders](images/consumption_data_pref.png)

then you will also see a table showing summarised indicator data from your customer stores for the period. The table has a row for each customer store, with the customer's `Name`, a column for each value of the indicator (for example `Value` and `Comment`), and the `Date`.
![Indicator info](images/indicator_info_table.png)

The `Previous` and `Next` buttons at the bottom allow you to navigate between the
indicators.

## Manual Customer Requisitions

Manual Customer Requisitions can be made to other stores as a fallback if the Open mSupply store is not able to create a requisition itself (e.g. if
the tablet or laptop used by that store is no longer operational).

The process of entering program indicators is as follows:

1. Create a manual requisition to another store as described [here](/docs/distribution/requisitions/#manual-requisition)
2. Click on the `Indicators` tab

![Indicators tab](images/indicators.png)

<div class='note'>
As for Internal Orders, the <code>Indicators</code> tab is only shown on a program requisition that is not an emergency requisition, whose customer is an mSupply store, and whose program has indicators.
</div>

3. Click on one of the indicators in the `Indicators` list on the left

![Indicators edit](images/indicators_edit.png)

From here you can enter in the data, as configured for each indicator of this program. As for Internal Orders, each value is saved automatically, and you can use the `Previous` and `Next` buttons to move between indicators. The values can be edited while the requisition is `New`. There is no table of customer data on a customer requisition.

<div class='note'>
    Indicator lines which don't have a value are not displayed. If an indicator has been made inactive after values were recorded for it, it is still shown on that requisition with the message <code>This indicator has been disabled by your administrator</code>, and its values can't be edited.
</div>
