+++
title = "Supplier Returns"
description = "Returning stock to your suppliers."
date = 2022-03-19
updated = 2022-03-19
draft = false
weight = 45
sort_by = "weight"
template = "docs/page.html"

[extra]
toc = true
top = false
+++

Supplier Returns can be used to return stock to a supplier.

It is important to be able to return goods to a supplier without it being counted as goods being issued to a customer. If you just issue goods to your supplier through an Outbound Shipment, then those goods will be counted as part of your store's 'issuance' (consumption). A Supplier Return is the right way to return goods to a supplier.

If you have used mSupply in the past, you may be familiar with the term **Supplier Credit** instead of Supplier Return.

## Viewing Supplier Returns

### Open the Supplier Returns Menu

Choose `Replenishment` > `Supplier Returns` in the navigation panel.

![gotooor](images/gotoor.png)

You will be presented with a list of Supplier Returns (if you don't see any, you are probably just starting!).

From this screen you can:

- View a list of Supplier Returns
- Create a new Supplier Return
- Export Supplier Returns to a `.csv` file

### Supplier Return list

1. The list of Supplier Returns is divided into 6 columns:

| Column        | Description                    |
| :------------ | :----------------------------- |
| **Name**      | Name of the Supplier           |
| **Status**    | Current Status of the return   |
| **Number**    | Reference Number of the return |
| **Created**   | Creation date of the return    |
| **Comment**   | A comment icon, if the return has a comment |
| **Reference** | Supplier reference             |

1. The list can display a fixed number of returns per page. The total number of returns is shown as `N rows` at the top right of the list.

![Page](images/list_showing.png)

3. If you have more returns than the current limit, you can navigate to the other pages by tapping on the page number or using the right or left arrows (bottom right corner). The page numbers only appear when there is more than one page.

![Page](images/list_pagenumbers.png)

4. You can also select a different number of rows to show per page from the table settings (the gear icon at the top right of the list).

![Rows per page](images/rows-per-page-select.png)

### Search by Supplier Name

You can filter the list of returns by supplier name or by status. This can be useful if you're looking for one particular return!
Click `Add filter` and choose `Name` to filter by the supplier name:

![Supplier Return filter](images/or_filter.png)

Type the name of a supplier in the `Name` field. All the returns for this supplier will appear in the list.

### Exporting Supplier Returns

The list of Supplier Returns can be exported to a comma separated file (csv). Simply click the `Export CSV` button (on the right, at the top of the page)

![Export button](images/export.png)

and the file will be downloaded. The export function will download all Supplier Returns, not just the current page, if you have more returns than the current page limit.

### Delete a Supplier Return

You can delete a return from the Supplier Return list.

1. Select the return that you want to delete by checking the box on the left end of the list. You can select more than one return to be deleted. You can even select them all using the master checkbox in the list headers.

2. A footer appears at the bottom of the screen when a return is selected. It shows the number of returns selected and the actions which can be taken. Click `Delete`. `Clear selection` deselects all returns.

3. A confirmation window asks you to confirm the number of returns to be deleted. Click `Delete` to delete them, or `Cancel` to keep them.

<div class="note">
You can only delete Supplier Returns if they have not been <code>SHIPPED</code>. Deleting a return that has been <code>PICKED</code> returns its stock to your store.
</div>

![Outbound list: delete](images/delete_supplier_return.png)

## Creating a Supplier Return

### Create from Inbound Shipment

Often, you will be returning goods that you received via an Inbound Shipment. In this case, you can [create a Supplier Return from the Inbound Shipment](/docs/replenishment/inbound-shipments/inbound-shipments/#returning-stock-from-an-inbound-shipment) itself.

### Create manually

1. Go to `Replenishment` > `Supplier Return`.

2. Press the `New return` button, in the top right corner

![New Return](images/clicknewreturn.png)

3. A new window `Supplier name` opens, inviting you to select a supplier.

#### Select a Supplier

1. In the `Supplier name` window, start typing the supplier's name in the `Supplier name` field. Matching suppliers are listed below it, and you can select your supplier from the list.

<div class="imagetitle">
In the below example, we are wanting to return stock to <b>Ravenclaw District Store</b>. 
</div>

![Search supplier list](images/or_select_supplier.png)

<div class="tip">
You can tell if a supplier is also using Open mSupply in their store. If they do, you will see an icon like this <img src="images/is_msupplystoreicon.png" alt="Store" style="width:auto"> before the supplier code. 
</div>

2. Once you click on a supplier, your Supplier Return is automatically created

<div class=imagetitle>
If everything went well, you should see the name of your supplier in the top left corner and the status should be <code>NEW</code> 
</div>

![Supplier Return: created](images/or_created.png)

### Enter a Supplier Reference

Once your Supplier Return has been created, you can enter a supplier reference in the `Supplier reference` field, if they have one (eg. _PO#1234567_)

### View or edit the Supplier Return Information Panel

The Information Panel allows you to see or edit information about the Supplier Return. It is divided into multiple sections:

- Additional Info
- Related Documents
- Transport Details

We are planning to add more sections in the future as Open mSupply grows.

#### How to open and close the Information Panel?

To open the Information Panel, you can tap on the `More` button, located in the top right corner of the Supplier Return view.

You can close by tapping on the `X Close` button, on the top right corner of the information panel.

#### Additional Info

In the **Additional Info** section, you can:

- See who created the Supplier Return (name of the user)
- View and edit the Supplier Return color. To edit the color, tap on the coloured circle and select a color from the pop-up
- Write or edit a comment

#### Related Documents

In the **Related Documents** section, you can see other related transaction documents for the Supplier Return.

If your Supplier Return was created from an **Inbound Shipment**, the reference number of the Inbound Shipment would appear in this section.

In the future, we would also include other documents such as transportation documents or pick slips.

#### Transport Details

In this section, you can see or edit a transport reference number (eg. a booking or a tracking reference number).

#### Actions

1. **Delete:** You can tap on the `Delete` button to delete the return. You can only delete Supplier Returns if they have not been <code>SHIPPED</code>.
2. **Copy to Clipboard**: You can tap on the `Copy to clipboard` button to copy the invoice details to the clipboard.

### Supplier Return Status Sequence

The status sequence is located at the bottom left corner of the Supplier Return screen.

The current status is highlighted in orange, passed statuses are shown in black and next statuses appear in grey.

<figure>
<img src="images/or_statussequence2.png" alt="Supplier Return Status Sequence (New)" style="width:100%">
<figcaption align="center">Status Sequence: current status is <code>NEW</code>.</figcaption>
</figure>

<figure>
<img src="images/or_statussequence.png" alt="Supplier Return Status Sequence (Shipped)" style="width:100%">
<figcaption align="center">Status Sequence: current status is </i><code>SHIPPED</code>.</figcaption>
</figure>

There are 5 status for the Supplier Return:

| Status        | Description                                                                                                                                           |
| :------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| **New**       | This is the first status when you create a return. Goods are reserved (no longer available for other shipments) but are still part of your inventory. |
| **Picked**    | Return is picked and is now ready to ship. Goods are no longer part of your inventory.                                                                |
| **Shipped**   | Return has been shipped                                                                                                                               |
| **Received**  | Your supplier has received the return                                                                                                                 |
| **Verified**  | Your supplier has verified the quantity of the return. Goods are now part of their inventory.                                                         |

If you hover over the status sequence, a `Status history` window appears. You can see the date when a return was updated from one status to another.

<div class="imagetitle">
The status history of a return that has been created, picked and shipped
</div>

![Outbound status: hover](images/is_statussequence_hover.png)

### Hold checkbox

Located on the bottom left corner, on the left of the status sequence.

Checking the `Hold` checkbox prevents the Supplier Return from being updated to the next status. You are asked to confirm before the hold is turned on or off. It isn't shown once the return has been <code>SHIPPED</code>.

![Outbound checkbox](../../images/holdcheckbox.png)

### Confirm button

To return to the Supplier Returns list, use the breadcrumb at the top of the page.

#### Confirm Button

The `Confirm` button updates the status of a return. The status which you can confirm depends on the current status of the return and follows the sequence shown below.

When managing a Supplier Return, you can only confirm the Picked and Shipped statuses.

| Confirm...          | Current Status | Next Status |
| :------------------ | :------------- | :---------- |
| **Confirm Picked**  | New            | Picked      |
| **Confirm Shipped** | Picked         | Shipped     |

You don't have to update a return to the next status in the sequence. You can choose to skip `Picked` to go directly to `Shipped` for example.

If the return is on hold, the button reads `Release hold & confirm` followed by the status.

As demonstrated below, tap on the down arrow of the `Confirm` button and select the status you want the return to be updated to. Only the statuses the return can still move to are listed.

![Skip Status](images/or_confirm_skip_status.png)

## Adding lines to a Supplier Return

Tap on the `Add item` button (top right corner).

![Add Item button](images/or_additembutton.png)

### Select an Item

A new window opens, with an item search box at the top (`Enter item code or name`). You can look up an item by:

- Reading through the list of available items
- or by typing some or all of the item name
- or by typing some or all of an item code

Once your item is highlighted, tap on the name or press `Enter`. The window also shows the supplier (`Return to`) and the `Supplier reference`.

![Select an item](images/or_additem.png)

#### List of available batches:

In the `Select quantity` step, you see a list of batch numbers that you have in store for this item:

- **Batch**: Batch number. It is a designation given to products made in the same manufacturing run.
- **Expiry**: Expiry date of the batch (format: DD/MM/YYYY)
- **Unit**: The unit of the item
- **Pack size**: Number of units per pack
- **Quantity available for return**: Number of packs available (not already allocated to other shipments or returns)
- **On hold**: Indicates whether the stock line is on hold
- **Quantity to return**: Number of packs to be returned

<div class="note">
Stock lines that are <b>on hold</b> will be shown in the list but are disabled and cannot be selected for return.
</div>

![List of available batch numbers](images/or_additem_listofbatches.png)

### Return a quantity of packs

As you can see above, initially the quantity of packs to return from each batch will be 0. You can adjust this to return some or all of the available stock in that batch.

<div class="imagetitle">
In the example below, we are returning all 9 packs of the first batch in the list, and just 5 packs from the second batch.
</div>

![Set quantities to return](images/or_addquantities.png)

#### Warnings

You may see one or more warning messages on this screen:

![return quantity warning!](images/or_addquantities_warning.png)

If you forget to enter a quantity to return for any batch and click `Next step`, you will see this warning message at the bottom of the window. You'll need to add a quantity to return from at least one batch. You can click `Cancel` if you no longer want to return any of this stock.

### Select reason

<div class="note">

Return reasons are configured on the mSupply central server via **[options](https://docs.msupply.org.nz/preferences:options)**

</div>

When you are happy with the quantities, you can press the `Next step` button. The list of batches will be filtered to only include the batches you set a return quantity for. In this `Select reason` step, you can choose a `Reason` for returning each batch, and add a `Comment`.

![Provide return reasons](images/or_additem_returnstep.png)

### Confirm

When you are happy with the quantities and reasons, you can press on:

- the `Save` button. Your item will be added to the Supplier Return. The quantities for each batch will be reserved for this return.
- the `Save & next` button to add another item right away
- the `Back` button, to go back to the `Select quantity` step

## Editing a Supplier Return Line

To edit a return line, tap on it. The same window as for adding an item opens, except that the item is already chosen and can't be changed.

### Edit a Return Line

<div class="note">
 <b></b> You can edit a return line if the return has a status lower than <code>SHIPPED</code>. 
</div>

1. Open the Supplier Return you want to edit.
2. Tap on the line you want to edit. The same window as for adding an item appears. At this stage you can:
   - Edit quantity to return for each batch
   - Click `Next step` to view/adjust the reasons and comments

If you set the Quantity to Return to `0`, that line will be removed from the return.

If you set all return quantities to `0`, and click `Next step` you will see this warning message. It is informing you that no return quantities were provided; from here you can click `Next step` again to confirm, in which case the window will close and all lines for that item will be removed.

![no quantities warning!](images/or_edit_noquantities.png)

<div class="note">
 <b></b> When editing a return line, you cannot change the item. You would need to delete the return line and create a new one. 
</div>

### Delete a Return Line

1. Open the Supplier Return you want to edit.
2. Select the line(s) you want to delete by checking the box(es) on the left of the list.
3. Click the `Delete` button which appears at the bottom of the page. `Clear selection` deselects all lines.

<div class="tip">
 <b></b> You can delete multiple lines at once. Be sure to review what is selected before performing the Delete action. 
</div>

## Processing a Supplier Return

### Confirming Supplier Return picking

Picking refers to the process where individual items are picked from a fulfilment facility (usually a warehouse or a pharmacy store).

Once a return has been created, the next step is to go get the items to prepare the actual return. To help with that, you are able to generate a **pick slip** document. A pick slip indicates:

- The items to be picked
- The quantity and batch numbers for each item
- If you manage your inventory with storage locations, where the items are located

Once all items are picked and packed. You can then confirm the picking of the return to indicate that it is ready to be dispatched.

To confirm that a return has been picked, tap on the `Confirm Picked` button.

![Alt Text](images/or_confirmpicked.png)

Once picking is confirmed:

- Return status is now `PICKED`
- Goods are no longer part of your inventory
- You are now invited to confirm the shipping via the `Confirm Shipped` button
- If your supplier is also using mSupply, then an **Customer Return** has been generated and is now visible to your supplier

At this stage, you are still able to edit return lines, to add items or to delete existing lines. However, if picking has been confirmed, you need to make sure to inform your fulfilment facility of any change so they can make sure that the return is still correct.

### Confirming the Supplier Return shipping

The last step to return stock with a Supplier Return is to confirm that stock has been shipped.

To confirm that a Supplier Return has been shipped, tap on the `Confirm Shipped` button.

Once shipping has been confirmed:

- Return status is now `SHIPPED`
- You can no longer edit return lines
- You can no longer delete the return
- Your supplier is able to mark the return as `RECEIVED` once they receive the return

### Tracking Progress of Supplier Returns

If your supplier is also using mSupply, you will be able to see when they receive your returns:

- status will become `RECEIVED` when goods are received: your supplier confirmed that they received your return
- status will become `VERIFIED` when the return has been verified by your supplier. Goods are now a part of their inventory.

## Viewing a Supplier Return

When viewing a specific return, each batch on the return is listed on its own row.

If you do not have enough room on your screen, or simply aren't interested in some of the columns shown, you have the option of hiding which columns are shown in this view.

Click on the `Edit columns` button (an icon) which is at the top right of the table. This gives a list of the columns available: click the eye icon of a column to show or hide it. You can also move and pin columns, and `Show all`, `Hide all` or `Reset order`. The options chosen are stored for the current browser, so next time you view a Supplier Return, you will see the selected columns only.

<div class="imagetitle">
In the below example, we are hiding the pricing columns (`Pack cost price` and `Line total`)
</div>

![Hide columns](images/or_filter_columns.png)
