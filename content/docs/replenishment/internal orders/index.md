+++
title = "Internal Orders"
description = "Requesting stock from your suppliers."
date = 2022-03-19
updated = 2022-03-19
draft = false
weight = 42
sort_by = "weight"
template = "docs/page.html"

[extra]
toc = true
top = false
+++

Internal Orders go by several other names in certain countries or systems:

- Requisitions
- Orders
- Report & Requisition
- R&R

Internal Orders are a way to support users in requesting new stock from another store.

## Viewing Internal Orders

If you would like to order some stock from your supplier:

1. Navigate to the `Replenishment` menu
2. Tap on `Internal Orders`

![Internal Order: nav](images/intord_access.png)

You will see a list of all existing Internal Orders:

![Internal Order: list](images/intord_list.png)

You can filter the list by the name, requisition number, status or created date of the Internal Orders. Click `Add filter` and choose the filter you want to use:

![Internal Order: filter](images/intord_filter.png)

<div class="tip">
If you are using program requisitions, the list also shows the `Program`, `Order type` and `Period` columns. Sorting by `Order type` is helpful for quickly finding emergency orders. See <a href="/docs/programs/requisitions/">Program Requisitions</a> for full details on emergency orders.
</div>

You can sort the list using the column headers:

1. Tap the column header of the column that you want to sort. The column is sorted in ascending order.
2. Tap the column header again and column will be sorted in the opposite order.

## Creating a new Internal Order

### Select a supplier

1. Click on the `New order` button (top right corner):

![Internal Order: new order](images/intord_newreqbutton.png)

2. A `New order` window opens, inviting you to select a supplier in the `Supplier name` field:

![Internal Order: select supplier](images/intord_selectsupplier2.png)

3. Select a supplier from the list. If you are creating a program order, also choose the `Program`, `Order type` and `Period`. If you don't choose a program, the order is a general order. You can also choose a `Master list` to fill the order from.
4. Click `Create`. Your new order opens:

![Internal Order: newly created order](images/intord_newintord.png)

### Defining Reorder threshold MOS (Minimum MOS)

The _Reorder threshold MOS_ (previously known as _Minimum MOS_) is used in the calculation of the **Suggested Quantity**. If the MOS for an item is greater than the _Reorder threshold MOS_ then the system will not calculate a suggested quantity value. See the <a href="#suggested-quantity">Suggested Quantity</a> section for more detail.

If you have a threshold value set you can also filter the list of items on this internal order by ticking the `Hide stock over minimum` filter, next to the `Code or name` search above the list of items. This will hide items for which you have stock levels over this threshold.

<div class="imagetitle">
In the below example, we have set our Reorder threshold MOS to 1 month.
</div>

![MinMOS](images/intord_minmos.png)

### Defining Target MOS (Maximum MOS)

The _Target MOS_ (Months of Stock, previously known as _Maximum MOS_) is the stock level you want to hold **after this order arrives**, expressed in months of average consumption. mSupply uses it to calculate the **Suggested Quantity** for every item on the order:

- The **target quantity** for an item is `Target MOS x AMC`
- The **suggested quantity** is the difference between that target and your current stock on hand (see the <a href="#suggested-quantity">Suggested Quantity</a> section for the full rules)

For example, with a _Target MOS_ of `3` and an AMC of 200 units, the target quantity is 600 units. If you have 250 units in stock, mSupply suggests ordering 350 units.

#### Where the default value comes from

When you create a new internal order, mSupply sets the _Target MOS_ from two of your store's properties:

<code>Target MOS = Supply interval + Stock safety buffer</code>

- **Supply interval (months between deliveries)**: how often your store receives stock. Your stock has to last until the next delivery arrives.
- **Stock safety buffer (months)**: extra cover for late deliveries or higher than usual demand.

For example, a store that receives a delivery every 2 months and keeps a 1 month safety buffer gets a default _Target MOS_ of `3`.

If no supply interval is set for your store, the default _Target MOS_ is `1` month.

Both properties are set on the Open mSupply central server under `Manage` > `Stores`. See <a href="/docs/manage/facilities/#store-properties">Store Properties</a> for how to edit them, and <a href="/docs/manage/stock-thresholds/#population-forecasting-thresholds">Stock Thresholds</a> for more on what they mean.

#### Changing the value on an order

You can change the _Target MOS_ on an individual order, before or after adding items. Changing it recalculates the suggested quantity for every item already on the order.

<div class="imagetitle">
In the below example, we are setting our Target MOS to 3 months.
</div>

![MaxMOS](images/intord_maxmos.png)

The _Target MOS_ cannot be set lower than the _Reorder threshold MOS_. The two settings work as a pair: the threshold decides **whether** an item needs ordering, and the target decides **how much** to order.

On program orders the _Target MOS_ is set by the program's order type and cannot be changed on the order.

<div class="note">
A store can lock the <em>Target MOS</em> so that every general internal order uses the value calculated from its supply interval and safety buffer. This is controlled by the store preference <code>Allow changing target months of stock on internal orders</code>, which is on unless it has been turned off. When it is off for a store that has a supply interval, the <em>Target MOS</em> on general internal orders cannot be changed. See <a href="/docs/manage/facilities/#store-preferences">Store Preferences</a>.
</div>

### Adding a single item

Tap on `Add item` to add a single item to your order.

![Internal Order: add item](images/add-item.png)

First select the item you want to add to your order. You can also type some or all of an item name (or code) to look for a specific item.

Once an item is selected, you should see the following information on the page. Click `Save` to save the line. When you are editing an existing line, `Save & next` saves it and moves on to the next line.

![Internal Order: edit item](images/edit-item.png)

- **Unit**: the unit which is defined on the item (e.g. Tablet, Vial)
- **Default pack size**: the default pack size of the item
- **Doses per unit**: (shown only if this item is a vaccine) this is the number of doses per unit e.g. per Vial
- **Our stock on hand**: how much stock the store currently has available
- **AMC/AMD**: Average Monthly Consumption/Average Monthly Distribution. How much stock your store uses each month on average (based on a configurable number of months, default is set to 3 months)
- **MOS (forecast demand)**: Months of Stock - how many months the current stock will last, at the line's forecast monthly demand
- **MOS after this order**: how many months of stock you will have once the requested quantity arrives

- **Suggested**: the number of units which mSupply suggests that your order to reach your stock target quantity
- **Requested**: the number of units that you request from your supplier
- **Pack/unit/dose selector**: a drop down to choose between ordering in units, packs, or doses, depending on your store preferences. See [Requesting a quantity](#requesting-a-quantity) for details.
- **Activity**: the activity this line is for, if any
- **Comment**: any comments you want to add to the order
- **Forecast**: the forecast for this line: its `Method` (`AMC`, `Population` or `Ancillary ratio`), the `Monthly demand` it gives and the `Target stock` (monthly demand x Target MOS)

Additionally, if you have are viewing a program order, and have the store preference `Use consumption & stock from customers for internal orders` enabled in your store then you will see some additional fields:

- **Short expiry**: how many units of this item have an expiry date within the next 3 months
- **Stock arriving**: how much stock has been added by shipments within the period of this internal order
- **Outgoing**: how much has been taken out of stock by shipments within the period of this internal order
- **Losses**: how much has been taken out of stock by stocktakes or inventory adjustments within the period of this internal order
- **Additions**: how much has been added to stock by stocktakes or inventory adjustments within the period of this internal order
- **Days out of stock**: the number of days within the period in which the store had no stock of this item

You can also see the following charts. The consumption history chart is shown first. The target quantity and stock evolution charts are in the `Additional charts` section, which you click to open.

- **Target quantity**: In this chart, you will see the following information:
  - The _Target Quantity_ for the item. This is calculated as: Target MOS x AMC.
  - Your current _Stock on Hand_ (in grey)
  - The _Suggested Order Quantity_ calculated by mSupply
  - Markers for the _Reorder threshold MOS_ and the _Target MOS_

<div class="imagetitle">
In the below example, our target quantity is 60 units which is the equivalent of 3 months of stock (3 x 20 = 60 units). Our stock on hand (in grey) is 40 units. This is more than our reorder threshold of 20 units (1 month), so mSupply does not suggest an order.
</div>

![Stock Distribution](images/intord_charts_stockdistri.png)

<div class="imagetitle">
In the below example, the target quantity is 90 units. Since we already have 210 units in stock (in grey), the suggested quantity is zero.
</div>

![Stock Distribution 2](images/intord_charts_stockdistri2.png)

- **Consumption History (monthly)**: this chart shows the monthly consumption up to 12 months in the past (in grey), the current AMC (in dark grey), the projected consumption (in orange) and the moving average (blue line):

![Consumption](images/intord_charts_consumption.png)

- **Stock evolution (past & projected)**: this chart shows your past stock level and your projected stock level, along with lines for the maximum and minimum stock levels:

![Stock Evolution](images/intord_charts_stockevolution.png)

If you have the global preference [`Display population based forecasting`](/docs/manage/global-preferences/)
enabled, you can choose `Population` as the forecast `Method` and see the population based forecasting calculation in the `Forecast` section. When population based forecasting is turned off, the `Population` option is disabled with the message `Population-based forecasting is turned off`.

![Population based forecasting](images/population_based_forecasting_display.png)

### Requesting a quantity

The drop down next to the **Requested** field allows you to switch between entering quantities in **units**, **packs**, or **doses**. When you change the selection, the values for stock on hand, AMC and suggested quantity are displayed in units, packs, or doses to match the selector.

The available options depend on your store preferences. The `packs` option is available when the store preference `Order in packs` is enabled. For vaccine items, the `doses` option is available when the store preference `Manage vaccines in doses` is enabled. If both preferences are enabled, the `packs` option is selected by default.

### Adding items using a master list

If your organisation is using Master Lists, you can add multiple items at once using your store's master lists. It is particularly useful when you have a lot of items in your order and you don't want to add them all one by one.

1. Tap on the arrow next to the `Add item` button and choose `Add from master list`
2. Select a master list in the `Master lists` window. You can type in the `Search by name` field to find it.
3. A dialog window opens asking you whether you want to add all of the items from this master list. Tap `OK` if you wish to proceed.

All the items of the master list are now listed in your order. If you had previously added single item, it will add items that are not already there.

Tap on an order line to change the **Requested Quantity** or tap on the `Use
suggested quantities` button to automatically copy the values in the **Suggested Quantity** column into the **Requested Quantity** column.

![Internal Order: add from master list](images/intord_addfromml.png)

<div class="note"> 
Master Lists are defined and assigned to stores at the central server level. You can only see the master lists that are visible to your store. 
<br>Also be aware that if you are using programs functionality, only master lists which are not part of a program can be selected.
<br> <br>
If you don't find the master list you are looking for and if you want to create a new one, please contact your administrator.
</div>

<div class="tip">
You can create Internal Orders from multiple master lists by repeating above actions with another master list. 
</div>

### Reading the Internal Order's list

When you add items (using a master list or not), the item is added to the order's table. The following information is provided for each order line:

| Column                    | Description                                                                                                                                                                                                    |
| :------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Code**                  | Code of the item                                                                                                                                                                                               |
| **Name**                  | Name of the item                                                                                                                                                                                               |
| **Unit**                  | Unit of the item e.g. Tablet, Capsule, Vial                                                                                                                                                                    |
| **Doses per unit**        | If the store preference `Manage vaccines in doses` is enabled for your store, this column is added. It shows the number of doses per unit e.g. Vial, if the item in this row is a vaccine and `-` if it isn't. |
| **DPS**                   | Default pack size of the item                                                                                                                                                                                  |
| **Available stock**       | Stock on Hand: how much stock is currently available in your store                                                                                                                                             |
| **AMC**                   | Average Monthly Consumption: how much stock your store uses each month on average (based on a configurable number of months, defaults to 3 months)                                                             |
| **MOS (forecast demand)** | Months of Stock: how many months the available stock will last at the line's forecast monthly demand                                                                                                           |
| **Target stock**          | This is the stock you are aiming for. Calculated as: monthly demand (the AMC, for the `AMC` forecast method) x Target MOS                                                                                      |
| **Suggested quantity**    | How much stock mSupply suggests that you order. This is calculated as: (AMC x Target MOS) - SoH                                                                                                                |
| **Requested**             | This is set to zero by default. This is the quantity of units you are ordering from your supplier.                                                                                                             |
| **Activity**              | The activity the line is for, if one has been chosen in the line editor                                                                                                                                        |

<div class="note">Population based forecasting for vaccine items is available as a built-in feature. To enable it, turn on the <a href="/docs/manage/facilities/#available-preferences">Use population based forecasting</a>. You can then configure population numbers, safety buffer, forecasting interval, target demographics and vaccine courses. When enabled, you can choose <code>Population</code> as the forecast method for a line in the line editor, and its target stock is calculated using the population served by this store. Store-level wastage and coverage rates can also be configured per store on vaccine courses, allowing forecasting calculations to use store-specific wastage and coverage rates instead of global defaults.</div>

#### Suggested Quantity

The value for the suggested quantity will be zero if any of these conditions are true:

- The AMC value is `0`
- The _Target MOS_ value is `0`
- The number of months of stock for the item is more than the _Reorder threshold MOS_

If none of these conditions are true then the suggested quantity is given by the following formula:

`(Target MOS - MOS) * AMC`

and then rounded up to the nearest whole number.

### Ancillary items

If items in your order have ancillary supplies configured (see [Ancillary Supplies](/docs/catalogue/items/#ancillary-supplies)), a notification banner will appear at the top of the order:

![Ancillary items banner](images/intord_ancillary_banner.png)

This tells you that related supplies are missing from your order, or that the quantities of supplies already in your order need to be updated.

There are two situations:

- **Items need to be added**: one or more ancillary supply lines are missing from the order entirely.
- **Quantities need to be updated**: ancillary supply lines are already in the order, but the quantities are out of date (for example, because you changed the requested quantity of a principal item after the ancillary items were added).

**Viewing what will change**

Click `Details` on the banner to see exactly which items will be added or updated and what quantities will be used.

![Ancillary items details](images/intord_ancillary_details.png)

**Adding missing ancillary items**

Click `Add` on the banner to add all missing ancillary supply lines to the order. The system automatically calculates the required quantities based on the ratio configured for each item.

After adding, if any quantities still need updating (because a the requested quantity of the principal item has since changed), the banner will reappear showing that an update is needed.

**Updating ancillary item quantities**

If you have already added ancillary items and then changed the requested quantity of a principal item, the banner reappears with an `Update` button. Click the button to recalculate and refresh the quantities of the ancillary lines.

<div class="tip">
Ancillary item lines in the order list will have an info icon (<img src="images/link.png" alt="info icon"/>) showing after their name. Hover over this to display which principal item caused this ancillary item to be included, for example <code>Ancillary of: DPT Vaccine</code>.
</div>

![Tooltip showing principal item](images/intord_ancillary_item_link_detail.png)

### Printing an Internal Order

When viewing a specific Internal Order, simply click the `Export/Print` button which is on the top right of the page.

![Print button](../../images/print_button.png)

A `Select a form` window opens, listing the reports defined for the `Requisition` report type. Select a form, then:

- Click `Print` to print it
- Click `Download PDF` to save it as a PDF file

![Print menu](images/intord_print_menu.png)

### Sending an Internal Order

You will need the permission [Can confirm Internal Order as Sent](/docs/settings/permissions/) to be able to send an Internal Order:

1. Tap on the `Confirm Sent` button (bottom right corner)
2. A dialog window opens asking you whether you are sure to want to send the order. Tap on `OK` to proceed
3. Status of your order is now `Sent` and the order is no longer editable

<div class="warning">
Ensure that your order is correct before sending it to your supplier. Once `Sent`, no further changes can be made to the order. 
</div>

## Approving Internal Orders

### Remote approval process

Some stores may require their requisitions to be approved by specific users before they can be fulfilled. For a full description of this process refer to the mSupply [Remote Authorisation](https://docs.msupply.org.nz/other_stuff:remote_authorisation) documentation.

To do this:

- In the requesting store, enable the store preference `Include requisitions from this store in supplier's remote authorisation process`
- In the supplying store, enable the store preference `Use remote authorisation for response requisitions`

For further detail on configuring store preferences, refer to the [mSupply documentation](https://docs.msupply.org.nz/other_stuff:virtual_stores#preferences_tab) on the topic.

When configured in this way, the requesting store will see an additional `Auth status` column in the Internal Order list, showing the approval status (`None`, `Pending` or `Approved`, for example):

![Internal Order: approval status columns](images/internal_order_list_with_approval.png)

And when viewing a specific Internal Order that has an auth status other than `None`, there are `Approved packs` and `Approval comment` columns showing the approved quantity and a comment entered by the approver, if there is one:

![Internal Order detail with approval columns](images/internal_order_detail_approval.png)

Similarly, the supplying store will have an additional `Auth status` column in the requisition list view showing the approval status:

![Internal Order detail with approval columns](images/intord_list_approval.png)

And finally, a specific requisition will also have new columns, `Approved units` and `Approval comment`, for the approved quantity and an approval comment, if one has been entered by the approver:

![Internal Order detail with approval columns](images/intord_detail_approval.png)

### Local approval process

Another option for implementing an approval step for Internal Orders is to enable what is called 'local approval'. With this, you can allow only certain users to change the status of an Internal Order to `Sent`. To allow a user to change the status of an Internal Order to `Sent`, they require the permission `Can confirm Internal Order as Sent` to be enabled.

To set the permission, edit the user within mSupply and change to the `Open mSupply permissions` tab, shown below:

![Internal Order detail with approval comment](images/mSupply_intord_permission.png)

Without this option checked, the user will not be able to update the Internal Order status to `Sent` and the order is unable to be processed.

On changing the status to `Sent`, the user's details are added to the comment field; this can be seen when viewing the Internal Order, in the `Additional info` section of the side panel (click `More` to open it):

![Internal Order detail with approval comment](images/intord_approval_comment.png)

and is also shown to the approver in the remote authorisation web application if that is being used.

The additional text is of the form:

`Approved by [user's full name]. Email: [user's email address] and Phone Number: [user's phone number].`

These details are taken from the user, as configured in mSupply. Refer to the [Managing Users](https://docs.msupply.org.nz/admin:managing_users#details_tab) section on how to do this.
