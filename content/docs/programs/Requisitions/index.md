+++
title = "Requisitions"
description = "Program based requisitions"
date = 2023-05-19
updated = 2023-05-19
draft = false
weight = 61
sort_by = "weight"
template = "docs/page.html"

[extra]
lead = "Program based Requisitions"
toc = true
top = false
+++

You can manage Internal Orders by program within Open mSupply. This involves using some special settings for master lists. In this method, a program is an extension to a master list. A program includes a standard list of items as well as:

- **Order Types**: defined categories setting the maximum number of orders and quantity of stock to be ordered per period
- **Period Schedules**: defined time intervals when orders can be placed; schedules and periods must be set up before creating programs
- **Regimen Data**: a defined list of additional information that may need to be provided by a customer when making a program requisition

Examples of items commonly managed by programs include Malaria, HIV and TB medicines and medical supplies.

The configuration changes needed when setting up a program are made on the central server. See the documentation below for an explanation:

- [Creating a program](https://docs.msupply.org.nz/items:programs#creating_a_program)

On a [standalone Open mSupply Central Server](/docs/getting-started/central-server/), with no legacy mSupply central server, you set up a program by importing it: the master list, the name tags given to its stores, the period schedule and periods, its program settings and its order types. See [Import and export](/docs/manage/central-data/#programs).

## Creating a program Internal Order

Let's create a program based Internal Order.

1. Click on the `New order` button (top right corner):

![Internal Order: new order](images/intord_newreqbutton.png)

2. The `New order` window opens. If you have programs configured, it also has `Program`, `Order type` and `Period` fields:

![Internal Order: new program order](images/new_internal_order.png)

Here, you can select the:

- Supplier name
- Program
- Order type
- Period

Programs are listed with the store tag that connects them to your store, for example `District Store (district)`. If you don't select a program, the order is a general order, and you can choose a `Master list` to fill it from instead.

The programs and order period you see will be affected by the store tags and program preference. [Click here to find out how to connect a program to a store](https://docs.msupply.org.nz/items:programs#connecting_a_program_to_a_store). Only the first five historic and future periods are available for selection.

3. For a program order, only when you have selected all of the above, can you click `Create` and continue.

<div class="note">The supplier you select affects which programs are available, and the program you select affects which order types and periods are available for selection. Changing the program or order type clears the selections below it.</div>

### Emergency Orders

Emergency orders are designed for urgent, unplanned stock needs, for example, when a facility unexpectedly runs out of a critical medicine and cannot wait for the next scheduled ordering period. They allow facilities to quickly request a small number of essential items outside the normal ordering cycle.

When selecting an `Order type` in the `New order` window, emergency order types are displayed with a special emergency icon next to their name, making them easy to distinguish from normal order types.

Unlike normal orders, emergency orders have a **maximum item limit**. This limit is configured per program and restricts how many different items you can include in a single emergency order.

<div class="warning">
If you try to add more items than the allowed maximum for an emergency order, the system will display an error message and prevent you from adding further items. This limit ensures that emergency orders remain focused on the most critical needs. If you need to order many items, a normal program order is more appropriate.
</div>

<div class="note">
Not all programs support emergency orders. Whether an emergency order type is available depends on how the program has been configured on the central server. See the <a href="https://docs.msupply.org.nz/items:programs#creating_a_program">program configuration documentation</a> for details on setting up order types, including emergency orders and their item limits.
</div>

## Differences when using program requisitions

### Internal Orders

There are several areas where you'll see additional information when using a program based Internal Order.

![Internal Order: program order](images/internal_order_detail.png)

1. The `Add item` button, and the `Add from master list` option in its drop down, are disabled. Items in a program based Internal Order are configured by the program.
2. A message explaining that you also cannot edit the supplier, or the `Reorder threshold MOS` and `Target MOS` values, on a program based Internal Order. These values are configured by the program.
3. The `Program info` section, telling you which order type, program and period this
   Internal Order is for. This side panel can be opened by clicking the `More`
   button in the top right of the page.

#### Extra Requisition Fields

In program based Internal Orders, it is possible to display additional columns of data for
reporting and forecasting purposes. These columns are calculated and are not
editable. To enable these columns, your store needs the store preference `Use consumption &
stock from customers for internal orders`, as described in the [mSupply Desktop
documentation](https://docs.msupply.org.nz/other_stuff:virtual_stores#preferences_tab).

![Use consumption & stock from customers for internal orders](images/consumption_data_pref.png)

Enabling the preference will show the extra columns in the list of items on a program based Internal Order:

<!-- TODO: Calculations (currently aren't calculated)  -->

| Column                | Description                                                                                                  |
| :-------------------- | :----------------------------------------------------------------------------------------------------------- |
| **Initial SOH**       | The customer's stock on hand at the start of the program period                                              |
| **Incoming**          | The customer's incoming stock in units for this item                                                         |
| **Outgoing**          | The customer's outgoing stock in units for this item                                                         |
| **Losses**            | Inventory Adjustment                                                                                         |
| **Additions**         | Inventory Adjustment                                                                                         |
| **Short expiry**      | Sum of available stock for the item which has an expiry date after the program end date                      |
| **Days out of stock** | The number of days within the period in which the store had no stock of this item                            |
| **Reason**            | A reason will be provided if there is a difference between the suggested quantity and the requested quantity |

With the preference enabled, the `AMC` column is headed `Area AMC` instead.

When you click on a line, the line editor window will also show the extra fields: `Stock arriving`, `Outgoing`, `Losses`, `Additions`, `Days out of stock`, `Short expiry` and `Area AMC`. See [Adding a single item](/docs/replenishment/internal-orders/#adding-a-single-item) for a description of each field.

![Program Requisition Line Edit](images/internal_order_extra_fields_edit.png)

### Requisitions

The Requisitions list view has gained some additional columns, showing the program related data:

![Requisition: list](images/requisition-list.png)

- **Program**: the name of the program this Internal Order was created for
- **Order type**: the name of the order type (e.g., Normal or Emergency)
- **Period**: the name of the period selected

If your store uses the programs module, you can filter the requisition list to show only emergency requisitions: click `Add filter`, choose `Emergency` and select `Yes`. This is useful for warehouse staff who want to quickly find and prioritise emergency orders from customers.

#### Manual Program Requisitions

Program Requisitions can also be created manually. This would typically be for customers who do not use mSupply, or in exceptional circumstances for other mSupply stores. It is **strongly** advised not to do this for customers that are mSupply Stores, unless their device is destroyed or mSupply is otherwise not operable. The risk is creating duplicate requisitions and indicator data for periods and schedules if users at the customer store are also entering the same data into mSupply.

See the configuration steps above, and also the [Customer
tag](https://docs.msupply.org.nz/names:adding_and_editing#tags_tab)
documentation to find out how to set up programs and add tags to customers.

On the Requisitions page, click on the `New requisition` button (top right
corner).

![New Requisition](images/add_requisition_button.png)

If you have programs set up, the `New requisition` window has two tabs, `Program` and `General`:

![New Program Requisition](images/add_program_requisition.png)

From the `Program` tab, you can create a Program Requisition by selecting the:

- Customer name
- Program
- Order type
- Period

If the customer is an mSupply store, a warning tells you that entering a requisition for this store may result in duplicates if the store also submits an internal order.

Only when you have selected all of the above, can you click `Create`.

You will now be redirected to the Requisition detail page. The lines will be
pre-populated with the items from the program; this means that you cannot add
items manually to the Requisition.

#### Extra Requisition Fields

In program requisitions it is possible to collect many additional columns of data
for reporting and forecasting purposes. You will need the `Show extra fields on
requisitions` store preference, as described in the [mSupply Desktop
documentation](https://docs.msupply.org.nz/other_stuff:virtual_stores#preferences_tab).

![Show extra fields on requisitions preference](images/show_extra_fields_on_requisitions.png)

Enabling the preference will show the extra columns in the list of items on a program requisition:

| Column                | Description                                                                                                  |
| :-------------------- | :----------------------------------------------------------------------------------------------------------- |
| **Initial SOH**       | The customer's stock on hand at the start of the program period                                              |
| **Incoming**          | The customer's incoming stock in units for this item                                                         |
| **Outgoing**          | The customer's outgoing stock in units for this item                                                         |
| **Losses**            | Inventory Adjustment                                                                                         |
| **Additions**         | Inventory Adjustment                                                                                         |
| **Available**         | Initial stock on hand + incoming stock +/- inventory adjustment - outgoing stock                             |
| **Short expiry**      | Sum of available stock for the item which has an expiry date after the program end date                      |
| **Days out of stock** | The number of days within the period in which the customer had no stock of this item                         |
| **AMC**               | The customer's average monthly consumption for this item                                                     |
| **MOS**               | Months of stock for the item                                                                                 |
| **Reason**            | A reason will be provided if there is a difference between the suggested quantity and the requested quantity |

When you click on a line, the line editor window will also contain the extra fields, which you can edit while the requisition is `New`. Here, `Incoming` is the customer's incoming stock, `Their avail. stock` is the customer's available stock and `Customer AMC/AMD` is the customer's average monthly consumption or distribution. The `My store` and `Customer` tabs at the bottom switch between charts for your store's stock and the customer's.

Click `Save` to save the line, or `Save & next` to save it and move on to the next line.

![Program Requisition Line Edit](images/program_requisition_line_edit.png)

An additional `Program info` section will be visible in the side panel (click `More` to open it) showing the program
information: the order type, program and period.

![Requisition: detail](images/requisition-detail.png)
