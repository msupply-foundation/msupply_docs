+++
title = "Customer Returns"
description = "Receiving returned stock from your customers"
date = 2022-03-19T18:20:00+00:00
updated = 2026-12-08T00:00:00+00:00
draft = false
weight = 44
sort_by = "weight"
template = "docs/page.html"

[extra]
toc = true
top = false
+++

A Customer Returns is used to record stock which is returned by a customer.

It is important to be able to receive goods back from a customer without it being counted as goods coming from a supplier. If your customer issues the goods to you on an Outbound Shipment, and you then receive it through an Inbound Shipment, then those goods will be counted as part of your store's 'supply' from suppliers, which is not correct. A Customer Return is the right way to receive goods back from a customer.

If you have used mSupply in the past, you may be familiar with the term **Customer Credit** instead of Customer Return.

All goods returned by a customer should be recorded in mSupply with a Customer Return. They are created automatically, as a result of a Supplier Return created by another store in Open mSupply, and can also be entered manually.

## Viewing Customer Returns

### Open the Customer Returns Menu

Choose `Distribution` > `Customer Returns` in the navigation panel.

![go to Customer Return](images/gotoir.png)

You will be presented with a list of Customer Returns if some have been created already.

From this screen you can:

- View a list of Customer Returns
- Create a new Customer Return
- Export Customer Returns to a `.csv` file

### Customer Return list

1. The list of Customer Returns is divided into 6 columns:

| Column        | Description                    |
| :------------ | :----------------------------- |
| **Name**      | Name of the Customer           |
| **Status**    | Current Status of the return   |
| **Number**    | Reference Number of the return |
| **Created**   | Creation date of the return    |
| **Comment**   | A comment icon, if the return has a comment |
| **Reference** | Customer reference             |

1. The list can display a fixed number of returns per page. The total number of returns is shown as `N rows` at the top right of the list.
2. If you have more returns than the current limit, you can navigate to the other pages by tapping on the page number or using the right or left arrows at the bottom of the page.
3. You can also select a different number of rows to show per page from the table settings (the gear icon).

### Search by Customer Name

You can filter the list of returns by customer name or by status. This can be useful if you're looking for one particular return!

For example: click `Add filter` and choose `Name` to filter by the customer name. Type the name of a customer in the `Name` field. All the returns for this customer will appear in the list. To remove all the filters, click `Clear all`.

![Customer Return filter](images/ir_filter.png)

### Exporting Customer Returns

The list of Customer Returns can be exported to a comma separated file (csv). Simply click the `Export CSV` button (on the right, at the top of the page)

![Export CSV button, with its arrow for exporting to Excel](images/export.png)

and the file will be downloaded. The arrow beside the button lets you export to Excel instead. The export function will download all Customer Returns, not just the current page, if you have more returns than the current page limit.

### Delete a Customer Return

You can delete a return from the Customer Return list.

1. Select the return that you want to delete by checking the box on the left end of the list. You can select more than one return to be deleted. You can even select them all using the master checkbox in the list headers.

2. Click the `Delete` button which appears at the bottom of the page. `Clear selection` deselects all returns.

3. A confirmation window asks you to confirm the number of returns to be deleted. Click `OK` to delete them.

<div class="note">
You can't delete a Customer Return once it has been <code>VERIFIED</code>. Deleting a return that has been <code>RECEIVED</code> also removes the stock it added to your inventory.
</div>

![Inbound list: delete](images/delete-customer-return.png)

## Creating a Customer Return

Customer Returns are created automatically, when a Supplier Return is created by another store. If needed, they can also be created manually, as explained below.

### Create from Outbound Shipment

Often, you will be processing the return of goods that you sent via an Outbound Shipment. In this case, you can [create a Customer Return from the Outbound Shipment](/docs/distribution/outbound-shipments/outbound-shipments/#process-return-of-stock-from-an-outbound-shipment) itself.

### Create manually

1. Go to `Distribution` > `Customer Returns`.

2. Press the `New return` button, in the top right corner

![New Return](images/ir_newreturn.png)

3. A new window `Customer name` opens, inviting you to select a customer.

#### Select a Customer

1. In the `Customer name` window, start typing the customer's name in the `Customer name` field. Matching customers are listed below it, and you can select your customer from the list.

<div class="imagetitle">
In the below example, we are wanting to receive returned stock from <b>Slytherin Health Centre</b>. 
</div>

![Create Customer Return](images/ir_create.png)

<div class="tip">
You can tell if a customer is also using Open mSupply in their store. If they do, you will see a house icon like this <img src="images/is_msupplystoreicon.png" alt="Store" style="width:auto"> next to the customer code. Customers who are not using Open mSupply have a truck icon instead.
</div>

2. Once you click on a customer, your Customer Return is automatically created

If everything went well, you should see the name of your customer in the top left corner and the status should be <code>NEW</code>

### Enter a Customer Reference

Once your Customer Return has been created, you can enter a customer reference in the `Customer reference` field, if they have one (eg. _PO#1234567_)

### Customer Return Information Panel

The Information Panel allows you to see or edit information about the Customer Return. It is divided into multiple sections:

- Additional Info
- Related Documents
- Transport Details

We are planning to add more sections in the future as Open mSupply grows.

#### How to open and close the Information Panel?

To open the Information Panel, you can tap on the `More` button, located in the top right corner of the Customer Return view.

You can close by tapping on the `X Close` button, on the top right corner of the information panel.

#### Additional Info

In the **Additional Info** section, you can:

- See who created the Customer Return (name of the user)
- View and edit the Customer Return color. To edit the color, tap on the coloured circle and select a color from the pop-up
- Write or edit a comment

#### Related Documents

In the **Related Documents** section, you can see other related transaction documents for the Customer Return.

If your Customer Return was created from an **Outbound Shipment**, the reference number of the Outbound Shipment would appear in this section.

In the future, we would also include other documents such as transportation documents or pick slips.

#### Transport Details

If your Customer Return was created automatically, via a Supplier Return from another store, you will see a Transport Details section. Here, you can see a transport reference (e.g. a booking or tracking number.)

#### Actions

1. **Delete:** You can click the `Delete` button to delete the return. You can't delete a Customer Return once it is <code>VERIFIED</code>.
2. **Copy to Clipboard**: You can click the `Copy to Clipboard` button to copy the invoice details to the clipboard.

### Customer Return Status Sequence

The status sequence is located at the bottom left corner of the Customer Return screen.

The current status is highlighted in orange, passed statuses are shown in black and next statuses appear in grey.

There are 5 status for the Customer Return:

| Status        | Description                                                                                                           |
| :------------ | --------------------------------------------------------------------------------------------------------------------- |
| **New**       | This is the first status when you create a new manual Customer Return                                                 |
| **Picked**    | Customer has confirmed that the return is picked and is ready to ship (only applies to automatically created returns) |
| **Shipped**   | Return has been shipped and goods are now in transit (applies only to automatically created returns)                  |
| **Received**  | When you confirm that the return has been received                                                                    |
| **Verified**  | When you have verified the Customer Return                                                                            |

You probably noticed that two of the status values only apply to automatically created returns. These are created by the system when another store in the system creates a Supplier Return to return stock to your store. If this is the case you'll see a message near the top of the page:

![Automatic IS message](images/ir_message_automatic.png)

Note that this message appears differently if the status is `Received` or `Verified`

![Automatic IS message: delivered](images/ir_message_automatic_delivered.png)

If, however, you've created an Customer Return manually, then the following message shows:

![Manual IS message](images/ir_message_manual.png)

and you'll see that the status bar has only the status values which apply to this Customer Return.

![Manual status sequence](images/ir_statussequence_manual.png)

If you hover over the status sequence, a return history window appears. You can see the date when a return was updated from one status to another.

<div class="imagetitle">The status history of a manual return</div>

![Inbound status: new](images/ir_status_sequence_hover_manual.png)

<div class="imagetitle">
The status history of an automatic return that has been created, picked, shipped and received
</div>

![Inbound status: hover](images/ir_status_sequence_hover_auto.png)

### Hold checkbox

Located on the bottom left corner, on the left of the status sequence.

Checking the `Hold` checkbox prevents the Customer Return from being updated to the next status. It isn't shown once the return can no longer be edited.

![Inbound checkbox](../../images/holdcheckbox.png)

### Confirm button

To return to the Customer Returns list, use the breadcrumb at the top of the page.

#### Confirm Button

The `Confirm` button updates the status of a return. The status which you can confirm depends on the current status of the return and follows the sequence shown below.

When managing a Customer Return, you can only confirm it as Received or Verified.

| Confirm...           | Current Status | Next Status |
| :------------------- | :------------- | :---------- |
| **Confirm Received** | Shipped        | Received    |
| **Confirm Verified** | Received       | Verified    |

For manual Customer Returns, you don't have to update to the next status in the sequence. You can choose to skip `Received` to go directly to `Confirm Verified`.

If the return is on hold, the button reads `Release hold & confirm` followed by the status.

As demonstrated below, tap on the down arrow of the `Confirm` button and select the status you want the return to be updated to.

![Skip Status: click](images/ir_confirm_skip_status_1.png)
![Skip Status: menu](images/ir_confirm_skip_status_2.png)

## Adding lines to a Customer Return

Tap on the `Add item` button (top right corner).

![Add Item button](images/ir_additembutton.png)

### Select an Item

A new window opens, with an item search box at the top. You can look up an item by:

- Reading through the list of available items
- or by typing some or all of the item name
- or by typing some or all of an item code

Once your item is highlighted, tap on the name or press `Enter`. The window also shows the customer (`Return from`) and the `Customer reference`.

#### Select quantities step

In the `Select quantity` step, you can enter the following fields:

- **Batch**: Batch number. It is a designation given to products made in the same manufacturing run.
- **Expiry**: Expiry date of the batch (format: DD/MM/YYYY)
- **Pack size**: Quantity of units per pack
- **Packs issued**: Number of packs that were issued in the Outbound Shipment
- **Quantity returned**: Number of packs to be returned
- **Volume per pack (m³)**: The volume of one pack

If the item is already on the return, its batches are listed. If you are receiving more than one batch number for the same item, you can add lines with the `Add batch` button, beside the item search.

![List of batches](images/ir_list_of_batches.png)

#### Warnings

You may see one or more warning messages on this screen.

If you forget to enter a `Quantity returned` for any batch and click `Next step`, you will see this warning message at the bottom of the window. You'll need to add a returned quantity for at least one batch. You can click `Cancel` if you no longer want to process the return of any of this stock.

![return quantity warning!](images/ir_addquantities_warning.png)

### Select reason

<div class="note">

Return reasons are configured on the mSupply central server via **[options](https://docs.msupply.org.nz/preferences:options)**

</div>

When you are happy with the batch info and return quantities, you can press the `Next step` button. The list of batches will be filtered to only include the batches you set a return quantity for. In this `Select reason` step, you can choose a `Reason` for the return of each batch, and add a `Comment`.

![Provide return reasons](images/ir_additem_returnstep.png)

### Confirm

When you are happy with the quantities and reasons, you can press on:

- the `Save` button. Your item will be added to the Customer Return
- the `Save & next` button to add another item right away
- the `Back` button, to go back to the `Select quantity` step

## Editing a Customer Return Line

To edit a return line, tap on it. The same window as for adding an item opens, except that the item is already chosen and can't be changed.

### Edit a Return Line

<div class="note">
 <b></b> You can edit a return line if the return is not yet <code>VERIFIED</code>. 
</div>

1. Open the Customer Return you want to edit.
2. Tap on the line you want to edit. The same window as for adding an item appears. At this stage you can:
   - Edit batch info
   - Edit quantity returned for each batch
   - Click `Next step` to view/adjust the reasons and comments

If you set the Quantity returned to `0`, that line will be removed from the return.

If you set all return quantities to `0`, and click `Next step` you will see this warning message. It is informing you that no return quantities were provided; from here you can click `Next step` again to confirm, in which case the window will close and all lines for that item will be removed.

![no quantities warning!](images/ir_edit_noquantities.png)

<div class="note">
 <b></b> When editing a return line, you cannot change the item. You would need to delete the return line and create a new one. 
</div>

### Delete a Return Line

1. Open the Customer Return you want to edit.
2. Select the line(s) you want to delete by checking the box(es) on the left of the list.
3. Click the `Delete` button which appears at the bottom of the page.
4. A confirmation window asks you to confirm the number of lines to be deleted. Click `OK` to delete them.

<div class="imagetitle">
In the below example, we are deleting two lines
</div>

![Deleting customer return lines - selected lines](images/delete-customer-return-line-selected.png)

<div class="tip">
 <b></b> You can delete multiple lines at once. Be sure to review what is selected before performing the Delete action. 
</div>

## Receiving a Customer Return

### Confirming the delivery of the return

Whether your Customer Return is **manual** or **automatic**, the first step to receive the returned goods is to confirm the delivery.

At this stage, you don't have to check if quantities or other information are correct, you just have to acknowledge that you have received the returned goods from your customer.

To confirm that a Customer Return has been received, click on the `Confirm Received` button.

Once you have done this:

- Goods are now part of your inventory
- Return status is now `RECEIVED`

<div class="note">
In case your Customer Return is <b>automatic</b>, you cannot confirm its delivery unless the customer has confirmed its shipment. In other words, your return status has to be <code>SHIPPED</code> before you can confirm that you have received the returned goods. 
</div>

### Verify your Customer Return

Verification is the last step to receive returned goods in mSupply. At this stage, you can check what you have received and make sure that the information in mSupply is correct.

You have the possibility to verify the following information:

- Batch numbers and their expiry dates
- Quantity of packs and pack size
- Return reasons

Once all information has been captured or verified, you can confirm the Customer Return as `VERIFIED` by tapping on the `Confirm Verified` button.

Once you have done this:

- Customer Return status is now `VERIFIED`
- You can no longer edit return lines
- You can no longer delete the return

## Viewing a Customer Return

When viewing a specific return, each batch on the return is listed on its own row.

If you do not have enough room on your screen, or simply aren't interested in some of the columns shown, you have the option of hiding which columns are shown in this view.

Click on the `Edit columns` button (an icon) which is at the top right of the table. This gives a list of the columns available: click the eye icon of a column to show or hide it. You can also move and pin columns, and `Show all`, `Hide all` or `Reset order`. The options chosen are stored for the current browser, so next time you view a Customer Return, you will see the selected columns only.

![Hide column button](../../images/table_filter_button.png)

<div class="imagetitle">
In the below example, we hide the batch, expiry and unit columns
</div>

![Hide columns](images/ir_filter_columns.png)
