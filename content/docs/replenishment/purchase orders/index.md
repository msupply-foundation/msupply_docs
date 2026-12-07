+++
title = "Purchase Orders"
description = "Requesting stock from external suppliers."
date = 2025-09-26
updated = 2025-09-26
draft = false
weight = 10
sort_by = "weight"
template = "docs/page.html"

[extra]
toc = true
top = false
+++

Purchase Orders can be used to order stock from external suppliers.

## Preferences

### Use Purchase Orders

The `Purchase Orders` menu is available to any user who has the `View purchase orders` [user permission](/docs/settings/permissions/) in the store. To create and edit purchase orders, the user also needs the `Edit purchase orders` permission.

The purchase order settings for a store are in the `Procurement` group of the [store preferences](/docs/manage/facilities/#store-preferences):

![Store preference](images/po_store_pref.png)

- `Authorise purchase orders`: see [Authorise Purchase Orders](#authorise-purchase-orders) below
- `Inbound shipment (external) lines must be authorised`: see [Line Authorisation](/docs/replenishment/inbound-shipments/external-inbound-shipments/#line-authorisation)

### Authorise Purchase Orders

Authorisation is required if the `Authorise purchase orders` preference is on. It is set as a [Global preference](/docs/manage/global-preferences/), and can be changed for a single store in the store's `Procurement` preferences: `Global` follows the global preference (the button shows its current value, for example `Global: Off`), while `On` and `Off` override it for that store.

When authorisation is required, the next purchase order status after `New` is `Ready for approval`. Only a user with the `Authorise purchase orders` permission can confirm the next status, `Approved`.

## Permissions

### Authorise Purchase Orders

Any users who should be able to authorise purchase orders should have the [user permission](/docs/settings/permissions/) `Authorise purchase orders` enabled.

Having this permission enabled will allow the user to move the purchase order status from `Ready for approval` to `Approved` if authorisation is required. A user without it who clicks `Confirm Approved` sees the message `You do not have permission to authorise purchase orders`.

## Viewing Purchase Orders

### Go to the Purchase Orders Menu

With the `View purchase orders` permission, you will be able to access the **Purchase Orders** menu:

![Go to Purchase Orders](images/po_navigation.png)

1. Go to the `Replenishment` menu in the navigation panel
2. Click on `Purchase Orders`

### Purchase Orders list

The first thing you see is a list of existing Purchase Orders.

The Purchase Orders list is divided into the following columns:

| Column                      | Description                                                    |
| :-------------------------- | :------------------------------------------------------------- |
| **Supplier**                | Name of the Supplier                                           |
| **Number**                  | Purchase Order Number                                          |
| **Created**                 | Created date                                                   |
| **Confirmed**               | Date the purchase order was approved                           |
| **Sent**                    | Sent date                                                      |
| **Requested delivery date** | Requested delivery date                                        |
| **Status**                  | Current status                                                 |
| **Target months**           | Target months supply                                           |
| **Total cost**              | Total cost of the purchase order, in its currency              |
| **Currency**                | Currency of the purchase order                                 |
| **Lines**                   | Number of lines on the purchase order                          |
| Comment icon                | Shown if the purchase order has a comment; hover over it to read it |

### Filter Purchase Orders

You can filter the list of purchase orders by supplier, number, status, confirmed date, requested delivery date, and sent date. This can be useful if you're looking for one particular order!

The `Supplier` filter is always shown on the filter bar. To add another filter, click `Add filter` and choose it from the list.

![Purchase Orders filter](images/po_filter.png)

For example, to filter by supplier name, start typing some or all of a supplier name in the `Supplier` field. All the purchase orders for this supplier will appear in the list. To remove all the filters, click `Clear all`.

![Filtered results](images/po_filtered.png)

### Exporting Purchase Orders

The list of Purchase Orders can be exported to a comma separated file (csv). Simply click the `Export CSV` button (on the right, at the top of the page) and the file will be downloaded. The arrow beside the button lets you export to Excel instead.

![Export button](images/po_export.png)

The export function will download all the Purchase Orders that match your current filters, not just the current page.

### Delete a Purchase Order

You can delete an order from the Purchase Order list.

1. Select the purchase order that you want to delete by checking the box on the left end of the list. You can select more than one purchase order to be deleted. You can even select them all using the master checkbox in the list headers.

2. A footer will display at the bottom of the screen when a purchase order is selected. It shows the number of purchase orders selected (`N Selected`) and the actions which can be taken. Click `Delete`. `Clear selection` deselects all purchase orders.

3. A confirmation window asks you to confirm the number of purchase orders to be deleted. Click `OK` to delete them.

You can also delete a single purchase order from the `Actions` section of its [Information Panel](#view-or-edit-the-purchase-order-information-panel).

<div class="note">
You can only delete Purchase Orders with a status of <code>New</code> or <code>Ready for approval</code>.
</div>

## Outstanding Purchase Order Lines

To see the lines currently outstanding on purchase orders, tap on the `Outstanding lines` button at the top of the Purchase Orders list.

This will take you to a list of lines currently outstanding. These are lines that have been sent to the supplier, but are yet to be received or are partially received.

<div class="tip">
Tapping on a line will take you to the purchase order. Here you can view the lines on the purchase order, and close lines for receipt.
</div>

The list of outstanding lines can be exported with the `Export CSV` button.

### Outstanding Purchase Order Lines Columns

| Column                     | Description                                        |
| :------------------------- | :------------------------------------------------- |
| **PO number**              | Purchase Order Number                              |
| **PO reference**           | Supplier reference                                 |
| **Created by**             | User who created the purchase order                |
| **Supplier code**          | Code for the supplier                              |
| **Supplier name**          | Name for the supplier                              |
| **Item name**              | Name of the outstanding item                       |
| **PO confirmed**           | Date the purchase order was approved               |
| **Expected delivery date** | Expected delivery date of the line                 |
| **Requested units**        | Quantity of units ordered in this purchase order   |
| **Total received**         | Quantity of units received to this purchase order  |
| **Outstanding units**      | Outstanding number of units in this purchase order |

## Creating a new Purchase Order

1. Go to `Replenishment`> `Purchase Orders`
2. Press the `New purchase order` button, in the top right corner
3. A new window `Suppliers` opens, inviting you to select a supplier
4. When a supplier is selected, the purchase order is created and opened

### Select a Supplier

1. In the `Suppliers` window, start typing the name of a supplier in the `Supplier name` field. Matching suppliers are listed below it, and you can select your supplier from the list.

<div class="tip">
Purchase orders can only be created for external suppliers – this is a supplier that is _not_ a store in your mSupply system
</div>

<div class="imagetitle">
In the below example, we are ordering stock from <b>Banner Pharmacaps Ltd</b>.
</div>

![](images/po_supplier.png)

2. Once you have selected a supplier, your Purchase Order is created.

<div class="imagetitle">
If everything went well, you should see the name of your supplier in the <code>Supplier name</code> field (top left) and the current status should be <code>New</code> (bottom left). The order has no lines yet.
</div>

![New Purchase Order](images/po_new_order.png)

### Edit the Supplier Name

If you have selected the wrong supplier, you can change it by selecting another supplier from the `Supplier name` dropdown list:

![](images/po_change_supplier.png)

### Enter a Supplier Reference

Once your Purchase Order has been created, you can capture a supplier reference in the `Supplier reference` field, if they have one (eg. PO#1234567)

### Enter a requested delivery date

Enter the requested delivery date for the purchase order in the `Requested delivery date` field. If any item(s) needs a different date, this can be added when creating or editing the item.

### Enter an expected delivery date

Enter the expected delivery date for the purchase order, provided by the supplier, in the `Expected delivery date` field. If any item(s) needs a different date, this can be added when creating or editing the item.

The field shows the latest expected delivery date of the purchase order's lines, so it is only available once the order has lines. Unlike the other fields at the top of the purchase order, it can still be changed after the order has been sent, until it is `Finalised`.

<div class="note">
If the lines on the purchase order have different requested (or expected) delivery dates, changing the date at the top of the purchase order has no effect. Edit the lines directly instead.
</div>

### Foreign currencies

You can select a foreign currency for the purchase order. This will usually be in your supplier's currency. Click on the `Currency` dropdown menu and select the currency that you would like to use for the purchase order. The `Foreign exchange rate` for the currency is shown beside it and can't be edited.

The currency can't be changed once the purchase order has been approved.

<div class="tip">See the <a href="/docs/introduction/faq/#is-there-support-for-my-currency">currency support question</a> for the list of codes supported</div>

### View or edit the Purchase Order Information Panel

The Information Panel allows you to see or to edit information about the Purchase Order. It is divided in multiple sections:

- Pricing
- Other
- Dates
- Actions

#### How to open and close the Information Panel ?

To open the Information Panel, you can tap on the `More` button, located in the top right corner of the Purchase Order view. The panel is titled `Details`.

You can close it by tapping on the `X` button, on the top right corner of the information panel.

![Information Panel](images/po_information_panel.png)

#### Pricing

In the **Pricing** section, you can see the `Final cost` of the Purchase Order: what the order costs, with every discount included.

The same figure is shown as the `Order total` at the bottom of the Purchase Order screen, just above the status sequence, after the `Subtotal` of the lines. If the order has service lines, their cost is shown as `Charges` between the two.

#### Other

In the **Other** section, you can:

- Select a donor
- Select a shipping method (if you have this <a href="https://docs.msupply.org.nz/issuing_goods:issuing_goods_customer_invoice?s%5B%5D=shipping&s%5B%5D=method#shipping_method">configured in mSupply</a>)
- Write or edit a comment

<div class="note">
Configuring donors is done in the mSupply central server. This <a href="https://docs.msupply.org.nz/receiving_goods:donors?s[]=donor#adding_or_editing_donors">documentation page</a> will tell you how.
</div>

#### Dates

In this section, you will see key dates for the Purchase Order.

- Confirmed: the date the purchase order was approved (read only)
- PO sent: can be entered by hand until the purchase order is `Sent`. Confirming the `Sent` status records the actual date
- Contract signed
- Advance paid

`Contract signed` and `Advance paid` can still be edited once the purchase order is `Sent`, until it is `Finalised`.

#### Actions

- `Delete`: deletes the purchase order. Only available while the purchase order is `New` or `Ready for approval`
- `Cancel purchase order`: only shown once the purchase order is `Sent`. Cancelling can't be undone: the lines are closed and nothing more can be received against the purchase order. Its status becomes `Cancelled`

### Purchase Order Status Sequence

The status sequence is located at the bottom left corner of the Purchase Order screen.

The current status is highlighted in orange, passed statuses are shown in black and next statuses appear in grey.

<figure> 
    <img src="images/po_statussequence1.png" alt="Purchase Order Status Sequence (Sent)" style="width:100%">
    <figcaption align="center">Status Sequence: current status is <code>Sent</code>.</figcaption>
</figure>

There are 5 statuses for the Purchase Orders (although you might see a smaller number, if Authorisation is not required):

| Status                 | Description                                                                                                                       | mSupply | Lines editable |
| :--------------------- | --------------------------------------------------------------------------------------------------------------------------------- | :-----: | :------------: |
| **New**                | This is the first status when you create a new Purchase Order                                                                     |   nw    |       ✓        |
| **Ready for approval** | The order is ready to be approved by someone with authorisation (applies only if the Authorise purchase orders preference is on) |   sg    |       ✓        |
| **Approved**           | The purchase order is ready to send to the supplier                                                                               |   cn    |     Partly     |
| **Sent**               | The purchase order has been sent to the supplier. Purchase order lines will be updated to the `Sent` status                       |   cn    |     Partly     |
| **Finalised**          | When you confirm that the order has been received. Purchase order lines will be updated to the `Closed` status                    |   fn    |                |

See [Editing a Purchase Order line](#editing-a-purchase-order-line) for the fields which can be edited at each status.

A `Sent` purchase order can also be cancelled from the [Information Panel](#actions). Its status then becomes `Cancelled`, which is shown in place of `Finalised` in the status sequence.

The Ready for approval status only applies if the Authorise purchase orders preference is turned on. If the preference is off, purchase orders will progress from New status to Approved.

You'll see that the status bar has only the status values which apply depending on Authorisation preferences.

<figure align="center">
    <img src="images/po_statussequence2.png" alt="Purchase Order Status Sequence (Approved)" style="width:60%"> 
    <figcaption align="center">Status Sequence: current status is <code>Approved</code>.</figcaption>
</figure>

If you hover over the status sequence, a `Status history` window appears. You can see the date when a purchase order was updated from one status to another.

<div class="imagetitle">
The status history of a purchase order that has been created, approved and sent
</div>

![Purchase order status: hover](images/po_status_dates.png)

### Confirm button

The `Confirm` button, at the bottom right of the Purchase Order screen, is the button to update the status of a purchase order. It is labelled with the next status, for example `Confirm Approved`. The status which you can confirm depends on the current status of the purchase order and follows the sequence shown below.

When managing a Purchase Order, you can only confirm the next status which is shown on the button. Statuses cannot be skipped.

| Current Status         | Next Status (If Authorisation is on) | Next Status (If Authorisation is off) |
| :--------------------- | :----------------------------------- | ------------------------------------- |
| **New**                | Ready for approval                   | Approved                              |
| **Ready for approval** | Approved                             | N/A                                   |
| **Approved**           | Sent                                 | Sent                                  |
| **Sent**               | Finalised                            | Finalised                             |
| **Finalised**          |                                      |                                       |

Purchase orders must proceed through the statuses in the exact order. The system will always show you the next available status on the button. There is no button once the purchase order is `Finalised` or `Cancelled`.

<div class="note">
You can't change the status of a purchase order until it has at least one line and every line has a requested quantity.
</div>

Clicking on the confirm button will show a prompt to proceed, which may have further information. Click `OK` to confirm the new status, or `Cancel`. When you finalise a purchase order, the prompt warns you that no more items can be received against it (and that any lines with outstanding quantities will be closed for receiving); click `Finalise anyway` to go ahead.

![](images/po_confirm.png)

## Adding lines to an Purchase Order

To add a line, tap on the `Add item` button located in the top right corner of your screen.

A new `Add item` window opens.

<div class="note">
Lines can only be added while the Purchase Order is at <code>New</code> or <code>Ready for approval</code> status.
</div>

![Purchase order: add item button](images/po_add_item.png)

### Select an Item

In the `Add item` window, click on the `Item` field. You can look up an item by:

- Reading through the list of available items
- or by typing some or all of an item name
- or by typing some or all of an item code

Once your item is highlighted, tap on the name or press `Enter`.

![Add Item list](images/po_add_item_list.png)
![Add Item by name](images/po_add_item_name.png)
![Add Item by code](images/po_add_item_code.png)

### Item details

Once an item is selected, a number of fields with information about the item are shown, grouped in sections. You can update most fields while the purchase order is at New or Ready for approval status. Some fields are editable at later statuses, or are only for viewing additional information.

| Section            | Field                          | Description                                                                                                        |
| :----------------- | :----------------------------- | :----------------------------------------------------------------------------------------------------------------- |
|                    | **Line status**                | The status of this line (read only).                                                                               |
| **Quantity**       | **Order quantity (Packs)**     | The number of packs you are ordering.                                                                              |
|                    | **Pack size**                  | The number of units per pack (by default, pack size is 1).                                                         |
|                    | **Order quantity (_unit_)**    | A read-only field with the number of units ordered, named after the item's unit, for example `Order quantity (Tablet)`. |
| **Delivery dates** | **Requested**                  | Requested delivery date for this item. It can be different to the requested delivery date for the purchase order. |
|                    | **Expected**                   | Expected delivery date for this item.                                                                              |
| **Pricing**        | **Per pack, before discount**  | The base price per pack in the selected currency.                                                                  |
|                    | **Discount**                   | The discount percentage that applies to this item.                                                                 |
|                    | **Per pack, after discount**   | The discounted price per pack in the selected currency.                                                            |
|                    | **Per unit, after discount**   | A read-only field with the discounted price per unit.                                                              |
|                    | **Line total**                 | A read-only field with the calculated cost of all packs for this item, after any item discount is applied.         |
| **Item**           | **Supplier item code**         | The item code used by the supplier. Leave blank if not applicable.                                                 |
|                    | **Manufacturer**               | Select a manufacturer from the dropdown list.                                                                      |
| **Notes**          | **Comment (for supplier)**     | Free text field for a comment regarding this item.                                                                 |
|                    | **Note (internal)**            | Free text field for including internal notes about this item.                                                      |

Beside the `Item` field you can see how many units of the item are in stock in your store and how many are on order elsewhere. When you edit an existing line, these are shown as `Stock on hand` and `On order elsewhere` in the `Item` section.

<div class="imagetitle">
In the below example, we are ordering 50 packs of 100 for item <i>030063 - Acetylsalicylic Acid 100mg tabs</i> with a price of $35 per pack and an item discount of 5%. 
</div>

![Add Item quantities](images/po_additem_quantities.png)

<div class="note">The 'on order elsewhere' figure is a count of how many units of the same item are in other purchase orders with status 'Sent'</div>

### Confirm item and quantities

When you're done, you can add the new line by tapping on `Save`. To add another line, tap on the `Add item` button again.

Otherwise, you can tap on `Cancel` and your changes won't be saved.

## Adding lines to a Purchase Order using a Master List

Click the arrow beside the `Add item` button and select `Add from master list`.

<div class="note">
The option will be disabled if the status of the Purchase Order is anything other than <strong>New</strong> or <strong>Ready for approval</strong>
</div>

![Add Item button](images/po_add_button_masterlist.png)

A new `Master lists` window opens. This allows you to select the required master list. Simply click on one of the lists (if you have some available).

![Add Item button](../../images/add-item-master-lists.png)

Click `OK` on the prompt (`Do you want to add all of the items from this master list?`):
![Add Item button](../../images/add-item-master-list-prompt.png)

You will then have placeholder lines added to your purchase order, which will then look like this:

![Add Item button](images/po_placeholder_lines.png)

The imported rows will have zero for the number of packs value, and are therefore highlighted with a tinted background and a coloured bar on the left, with zero quantities and pricing. You can follow the steps for editing these lines, as detailed above. You won't be able to change the status of the purchase order until every line has a requested quantity.

## Adding lines to a Purchase Order using an Import

Click the arrow beside the `Add item` button and select `Import lines`.

<div class="note">
The option will be disabled if the status of the Purchase Order is anything other than <strong>New</strong> or <strong>Ready for approval</strong>
</div>

![Add Item button](images/po_add_button_import.png)

This will open the `Import purchase order lines` window, which has three steps: `Upload`, `Review` and `Import`. Click on `Download a template.` to download a csv
template which can be used to import purchase order lines.

Data will need to be converted into the format of the csv template provided in order for Open mSupply to be able to process and upload this data.

When you are ready, drag and drop the csv file into the window or click on the `Browse files` button to select the file from your computer.

![](images/po_download_template.png)

##### Upload Errors

After uploading your CSV file, your data will be validated and displayed to you in the `Review` step. At this step, if the data in your uploaded file is not valid, you will see an error message and won't be able to continue to the import step: the `Import` button stays disabled.

![](images/po_upload_file.png)

If you upload a file type other than CSV, you'll see an `Invalid file` message straight away. Other common mistakes are a price value or calculation that results in an invalid number. You'll see these errors in the `Error message` column.

You can use the `Export` button at the bottom of the window to download a CSV file which includes the error messages, to investigate what went wrong.

Once you have corrected the errors, close the window with `Cancel` and import the corrected file again.

When there are no errors, click `Import` to add the lines to the purchase order.

![](images/po_upload_lines.png)

## Editing a Purchase Order line

To edit a Purchase Order line, simply tap on it. An `Edit line` window appears, with the same fields as the `Add item` window.

<div class="note">
Most fields are editable when the Purchase Order is at <code>New</code> or <code>Ready for approval</code> statuses. At later statuses different fields are available to edit. 
</div>

| Field                                     | New or Ready for approval | Approved | Sent |
| :---------------------------------------- | :-----------------------: | :------: | :--: |
| **Order quantity (Packs)**                |             ✓             |          |      |
| **Pack size**                             |             ✓             |          |      |
| **Pricing per pack and item discount**    |             ✓             |          |      |
| **Supplier item code**                    |             ✓             |          |      |
| **Manufacturer**                          |             ✓             |          |      |
| **Requested delivery date**               |             ✓             |    ✓     |      |
| **Expected delivery date**                |             ✓             |    ✓     |  ✓   |
| **Comment and note**                      |             ✓             |    ✓     |  ✓   |

Nothing can be edited on a line which has been closed, or once the purchase order is <code>Finalised</code>. The line status can't be edited in this window: use the <a href="#other-line-actions"><code>Closed for receipt</code></a> action instead.

When editing a line, click `Save` to save your changes, or `Save & next` to save them and open the next line.

<div class="note">
When editing a purchase order line, you cannot change the item. You would need to delete the line and create a new one. 
</div>

### Delete a Purchase Order line

1. Open the Purchase Order that you would like to edit
2. Make sure that the status is `New` or `Ready for approval`
3. Select the line(s) you want to delete by checking the box(es) on the left of the list
4. Click the `Delete` button which appears at the bottom of the page.
5. A confirmation window asks you to confirm the number of lines to be deleted. Click `Delete` to delete them.

![Delete purchase order line](images/po_delete_lines.png)

<div class="tip">
You can delete multiple lines at once. Be sure to review what is selected before performing the Delete action. 
</div>

### Other line actions

If you have selected some lines by checking the box on the left of the list there are several actions which are possible. These affect the selected lines only.

| Action             | Effect                                                                                                                                                                                                                  |
| ------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Delete             | As described above, this deletes the selected line(s). This action is only available when the Purchase Order is at `New` or `Ready for approval` status                                                                 |
| Closed for receipt | This will set the `Line status` to `Closed` on all of the selected lines, after you confirm. No more stock can be received against closed lines. This action is only available when the Purchase Order is at `Sent` status |
| Clear selection    | Will clear the selection checkboxes                                                                                                                                                                                     |

## Purchase Order Tabs

A Purchase Order has the tabs `General` (its lines), `Inbound shipment`, `Details`, `Documents`, `Custom fields` and `Log`.

### Inbound shipment

This tab shows any [External Inbound Shipments](/docs/replenishment/inbound-shipments/external-inbound-shipments/) that are linked to this purchase order, with their `Number`, `Supplier`, `Status`, `Supplier reference`, `Created` and `Received` dates. You can tap on a shipment to open it.

![Goods received tab](images/po_goods_received_tab.png)

### Details

Additional details about the purchase order can be entered here. The following fields are available to edit:

- Authorising officer 1
- Authorising officer 2
- Additional instructions
- Supplier's agent
- Heading message
- Freight condition

![Details tab](images/po_details_tab.png)

### Documents

The `Documents` tab shows documents which have been uploaded for the purchase order, in the `Uploaded documents` list (`File name`, `Uploaded by`, `Uploaded`, `Version` and `Size`). Click on a file name to open it.

To add a document, drag and drop it into the `Upload documents` area at the top of the tab, or click on the `Browse files` button to select the file from your computer.

Documents can be added and removed until the purchase order is `Sent`.

![Documents tab](images/po_documents_tab.png)
![Documents modal](images/po_documents_modal.png)

### Log

The `Log` tab shows the activity log of this purchase order.

This records all user actions which have been taken for the purchase order using the Open mSupply system, with their `Date`, `Time`, `User`, `Event` and `Details`.

![Log tab](images/po_log_tab.png)
