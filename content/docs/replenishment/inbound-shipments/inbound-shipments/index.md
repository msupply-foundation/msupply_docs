+++
title = "Inbound Shipments"
description = "Receiving stock from suppliers."
date = 2022-03-19
updated = 2022-03-19
draft = false
weight = 4
sort_by = "weight"
template = "docs/page.html"

[extra]
toc = true
top = false
+++

Inbound shipments can be used to receive stock from suppliers.

If you have used mSupply in the past, you may be familiar with the term **Supplier Invoice** instead of inbound shipment.

All received goods should be recorded in mSupply either by:

- Manually creating an inbound shipment (manual inbound shipment)
- Working with an inbound shipment that has been created automatically as a result of a stock transfer from another store in your mSupply

## Viewing inbound shipments

### Go to the Inbound Shipments menu

![Go to inbound shipments](images/is_gotois.png)

To access the **inbound shipment** menu:

1. Go to the `Replenishment` menu in the navigation panel
2. Click on `inbound shipment`

### Inbound shipments list

First thing you see is a list of existing inbound shipments.

The inbound shipments list shows these columns:

| Column           | Description                                                                                                  |
| :--------------- | :----------------------------------------------------------------------------------------------------------- |
| **Supplier**     | Name of the supplier, with the shipment colour and an icon showing whether it is a store or an external supplier |
| **Status**       | Current status of the shipment                                                                               |
| **#**            | Number of the shipment                                                                                       |
| **Linked order** | The purchase order (PO) or internal order (IO) the shipment is linked to, if any                             |
| **Created**      | Creation date of the shipment                                                                                |
| **Delivered**    | Date when the shipment was delivered (hidden by default)                                                     |
| **Comment**      | An icon shows if the shipment has a comment                                                                  |
| **Reference**    | This will contain the supplier invoice number if it was created automatically (hidden by default)            |
| **Total**        | Total value of the shipment (hidden by default)                                                              |

You can show the hidden columns, or hide others, with the `Edit columns` button at the top of the table.

<div class="note">
Existing statuses will still show if you already have inbound shipments in your system before you configure invoice statuses for your store.
</div>

The list displays a fixed number of shipments per page. If you have more shipments than that, use the page controls at the bottom of the list to move between pages. To change the number of rows per page, open the table `Settings` at the top of the table and choose `Rows per page`. Your choice is remembered.

### Filter inbound shipments

You can filter the list of shipments by supplier, invoice number, type (manual, from internal order or from purchase order), status, reference, linked order, created date or delivered date. This can be useful if you're looking for one particular shipment!

![Inbound shipments filter](images/is_filter.png)

For example, to filter by supplier, click on `Add filter`, select `Supplier` and start typing some or all of a supplier name. All the shipments for this supplier will appear in the list.

![](images/is_filter_list.png)

### Exporting inbound shipments

The list of inbound shipments can be exported to a comma separated file (csv) or an Excel file. Click the arrow on the `Export` button (on the right, at the top of the page), choose `Export CSV` or `Export Excel`, and the file will be downloaded.

![Export button](images/export.png)

The export includes all the inbound shipments that match your current filters, not just the current page.

### Delete an inbound shipment

You can delete a shipment from the inbound shipment list.

1. Select the shipment that you want to delete by checking the box on the left end of the list. You can select more than one shipments to be deleted. You can even select them all using the master checkbox in the list headers.

2. The `Actions` footer will display at the bottom of the screen when a shipment is selected. It will display the number of shipments selected and the actions which can be taken. Click `Delete`.

3. Click `Delete` in the confirmation window. The deleted shipments disappear from the list.

<div class="note">
A verified shipment cannot be deleted. If a shipment has already been received, the confirmation warns you that deleting it also removes the stock it added. If some of the selected shipments cannot be deleted, a window tells you which.
</div>

### Copy an inbound shipment

If you regularly receive similar shipments from the same supplier, you can make a copy of an existing shipment instead of building a new one from scratch.

You can do this from two places:

- **From the list:** select a **single** shipment by checking the box on the left, then click `Make a copy` in the `Actions` footer at the bottom of the screen.
- **From an open shipment:** click `Make a copy` in the information panel on the right.

<div class="note">You can only copy <b>one</b> shipment at a time. If you select more than one in the list, the <code>Make a copy</code> button is disabled. You also need permission to edit inbound shipments.</div>

A confirmation appears, for example _"This will create a copy of Shipment #15 from Central Medical Stores."_ Click `Make a copy`, and a new shipment is created and opened for you.

The copy is always created as a brand new shipment with the status `New`, so you can review and change it before receiving it. The following is carried over from the original shipment:

- the **supplier**, and the supplier reference
- the **comment** (prefixed so you can see where it came from, for example _"Copied from shipment #15 (...)"_)
- transport details, charges, tax and currency
- the **lines**: each item, along with its batch, expiry date, pack size, quantity, prices and location

The following is **not** carried over, so that the copy behaves like a fresh shipment:

- the status (the copy always starts at `New`) and all of the original dates
- the invoice number (a new one is generated)
- the `On Hold` setting (the copy is not on hold)
- any link to a purchase order or to the original shipment

<div class="warning">If an item on the original shipment is no longer in your catalogue, it cannot be copied. The shipment is still created, and a message tells you how many lines were skipped, for example <i>"2 lines were skipped because their items are no longer in the catalogue."</i></div>

<div class="note">A <a href="#cancelled-shipments">cancellation</a> can't be copied: <code>Make a copy</code> isn't shown on it. The shipment it cancels can still be copied.</div>

## Creating a new manual inbound shipment

1. Go to `Replenishment`> `Inbound shipment`
2. Press the `New shipment` button, in the top right corner
3. A new window `Suppliers` opens, inviting you to select a supplier

### Select a Supplier

1. In the `Suppliers` window, type as much of a supplier name as you want in the `Supplier name` field, then select your supplier from the list.

<div class="tip">
You can tell if a supplier is also using Open mSupply in their store. If they do, you will see icon like this <img src="images/is_msupplystoreicon.png" alt="Store" style="width:auto"> next to the supplier code. 
</div>

<div class="imagetitle">
In the below example, we are receiving stock from <b>Tamaki Central Medical Store</b>. 
</div>

![](images/is_select_supplier.png)

2. Once you have selected a supplier, your inbound shipment is created and opened. (If your store can link internal orders, you may first be asked to choose one: see [Linking an internal order](#linking-an-internal-order).)

<div class="imagetitle">
If everything went well, you should see the name of your supplier in the top left corner and current status should be <code>New</code>.
</div>

![New manual inbound shipment](images/is_newinboundshipment.png)

### Edit the Supplier Name

If you have selected the wrong supplier, you can change it in the `Supplier name` field by selecting another one from the dropdown list:

![](images/is_choose_supplier.png)

### Enter a Supplier Reference

Once your inbound shipment has been created, you can capture a supplier reference in the `Reference` field, if they have one (eg. PO#1234567)

### View or edit the inbound shipment Information Panel

The Information Panel allows you see or to edit information about the inbound shipment. It is divided in multiple sections:

- Additional info
- Related documents
- Charges
- Transport details (only for shipments transferred from another store)
- Actions

<div class="omsupdate">
We are planning to add more sections in the future as Open mSupply grows. 
</div>

#### How to open and close the Information Panel ?

To open the Information Panel, you can tap on the `More` button, located in the top right corner of the inbound shipment view.

You can close it with the close button at the top right of the information panel.

#### Additional info

In the **Additional info** section, you can:

- See and change the donor (if you have [donor tracking](#track-stock-by-donor) enabled)
- See who last edited the inbound shipment, and when it was created
- View and edit the inbound shipment colour. To edit the colour, tap on the coloured circle and select a colour from the pop-up
- Write or edit a comment

#### Related documents

In the **Related documents** section, you can see other related transaction documents for the inbound shipment.

If your inbound shipment was created to fulfil an **Internal Order**, or is linked to a **Purchase Order**, a link to that order appears in this section.

In the future, we would also include other documents such as temperature records, transportation documents or pickslips.

#### Charges

In this section, you will see the totals for the shipment:

- **Stock charges**: the sub total of the items on the shipment, the tax and the total. You can edit the tax rate (%) by clicking on the pencil icon
- **Service charges**: the total of any service charges
- **Currency**: the currency of the shipment and its rate (see [Foreign Currencies](#foreign-currencies) below)
- **Grand total**

#### Service charges

You can add **Service charges** if you wish to add other charges such as `Freight Costs`. Note: Service charges must be in your Master List for you to use them. To add Service charges:

1. Open the `Service charges` tab of the inbound shipment, and tap on the `Add charge` button. A new window opens.
2. Tap on the `Add charge` button on the new window. A new line appears in the list of charges. You tap on `Cancel` if you do not wish to add anything.
3. **Name:** select a service charge in the dropdown list. You can customise the list of available charges. Contact your administrator.
4. **Comment:** You can add a comment to provide further details about the new charge
5. **Amount:** Enter the amount of the charge
6. **Tax:** Enter a % of tax for the charge
7. **Total:** The total field is automatically calculated based on the Amount and the Tax percentage
8. **Delete:** You can tap on the `Delete` icon to delete the charge
9. Tap on `Save`

#### Foreign Currencies

If your store is issuing in foreign currencies follow [these instructions](https://docs.msupply.org.nz/other_stuff:currencies) in the central server documentation to set it up. You will also need to enable the store preference `Store: Able to issue in foreign currency`. This preference is compatible with Open mSupply `v1.7.0+`.

![Store preference](../../../images/store-pref-issue-in-foreign-currencies.png)

The pencil icon next to `Currency` in the `Charges` section of the information panel will become active once the above instructions have been followed, and only if the supplier is not a store. Click on this icon and change to the currency of the shipment. The currency rate can also be edited if you and the supplier have agreed on a different rate.
![](images/is_change_foreign_currency.png)

The information panel then also shows the `Foreign currency total`. You can see the foreign currency prices in the line details as well: in the `Pricing & additional info` section of a line, the `Pack cost price` and `Line total` are also shown in the foreign currency, with the currency code in brackets (for example `Line total (AUD)`).

![Line with Foreign Currency Pricing](images/is_line_with_foreign_currency.png)

<div class="tip">See the <a href="/docs/introduction/faq/#is-there-support-for-my-currency">currency support question</a> for the list of codes supported</div>

#### Transport Details

This section is shown for shipments transferred from another store. You can see the shipping method, the expected delivery date and the transport reference number (eg. a booking or a tracking reference number).

#### Actions

1. **Delete:** You can tap on the `Delete` button to delete the shipment
2. **Make a copy:** see [Copy an inbound shipment](#copy-an-inbound-shipment)
3. **Copy to clipboard**: You can tap on the `Copy to clipboard` button to copy the shipment details to the clipboard.

### inbound shipment Status Sequence

The status sequence is located at the bottom left corner of the inbound shipment screen.

The current status is highlighted in orange, passed statuses appear in black and next statuses in grey.

<figure>
    <img src="images/is_statussequence1.png" alt="inbound shipment Status Sequence (New)" style="width:100%">
    <figcaption align="center">Status Sequence: current status is <code>Received</code>.</figcaption>
</figure>

There are 6 statuses for the inbound shipments (although you might see a smaller number, depending on the type of shipment ):

| Status        | Description                                                                                                        | mSupply | Editable |
| :------------ | ------------------------------------------------------------------------------------------------------------------ | :-----: | :------: |
| **New**       | This is the first status when you create a new manual inbound shipment                                             |   nw    |          |
| **Picked**    | Supplier has confirmed that shipment is picked and ready to ship (applies only to automatically created shipments) |   nw    |          |
| **Shipped**   | Shipment has been shipped and goods are now in transit (applies only to automatically created shipments)           |   nw    |          |
| **Delivered** | When you confirm that the shipment has been delivered.                                                             |   sg    |    ✓     |
| **Received**  | When you confirm that the shipment has been validated. Goods are now part of your inventory.                       |   cn    |    ✓     |
| **Verified**  | When you have verified the inbound shipment                                                                        |   fn    |          |

<div class="note">
Statuses will default to the previously available status if you have limited the available statuses in your store preferences. 
</div>

#### Cancelled shipments

A shipment that was cancelled in mSupply shows `Cancelled` in place of its status in the inbound shipments list, and its status sequence ends with a `Cancelled` step, dated when it was cancelled.

mSupply cancels a shipment by adding a **cancellation**: a copy of the shipment with the same number, whose lines take the received stock back out of your store. The cancellation is not shown in the list. To open it, use the item's [ledger](/docs/catalogue/items/#ledger).

<div class="note">Lines from mSupply that take stock back out of your store can be viewed but not edited, selected or deleted, even on a shipment you can still edit.</div>

You probably noticed that two of the status values only apply to automatically created shipments. These are created by the system when another store in the system creates an Outbound Shipment to deliver stock to your store. If this is the case you'll see a message near the top of the page:

![Automatic IS message](images/is_message_automatic.png)

Note that this message appears differently if the status is `Delivered` or `Verified`

![Automatic IS message: delivered](images/is_message_automatic_delivered.png)

If, however, you've created an inbound shipment manually, then the following message shows:

![Manual IS message](images/is_message_manual.png)

and you'll see that the status bar has only the status values which apply to this type of shipment.

<figure align="center">
    <img src="images/is_statussequence2.png" alt="inbound shipment Status Sequence (New & manual)" style="width:60%">
    <figcaption align="center">Status Sequence: current status is </i><code>New</code>.</figcaption>
</figure>

If you hover over the status sequence, a `Status history` window appears. You can see the date when a shipment was updated from one status to another.

<div class="imagetitle">
The status history of a manual shipment
</div>

![Inbound status: hover 2](images/is_statussequence_hover1.png)

<div class="imagetitle">
The status history of an automatic shipment
</div>

![Inbound status: hover](images/is_statussequence_hover2.png)

### Hold checkbox

Located on the bottom left corner, on the left of the status sequence.

Checking the `Hold` checkbox prevents the inbound shipment from being updated to the next status. You are asked to confirm when you check or uncheck it.

![Inbound hold checkbox](../../../images/holdcheckbox.png)

### Confirm button

To return to the inbound shipments list, use the breadcrumb at the top of the screen or the navigation menu.

The `Confirm` button is the button to update the status of a shipment. The status which you can confirm depends on the current status of the shipment and follows the sequence shown below.

When managing an inbound shipment, you can confirm it as Delivered, Received or Verified.

| Confirm...            | Current Status        | Next Status |
| :-------------------- | :-------------------- | :---------- |
| **Confirm Delivered** | New (manual), Shipped | Delivered   |
| **Confirm Received**  | Delivered             | Received    |
| **Confirm Verified**  | Received              | Verified    |

You don't have to update a shipment to next status in the sequence. You can choose to skip some of them to go directly to `Confirm Verified` for example.

As demonstrated below, tap on the down arrow of the `Confirm` button and select the status you want the shipment to be updated to. Only the statuses you can move to are listed.

![](images/is_skipstatus.png)

## Adding lines to an inbound shipment

To add a line, tap on the `Add item` button located in the top right corner of your screen.

A new `Add item` window opens.

![Inbound: add item button](images/is_additem_button.png)

### Select an Item

At the top of the `Add item` window, you can look up an item by:

- Reading through the list of available items
- or by typing some or all of an item name
- or by typing some or all of an item code

Once your item is highlighted, tap on the name or press `Enter`.

![Add Item list](../../../images/adding-an-item-all.png)
![Add Item by name](../../../images/adding-an-item-name.png)
![Add Item by code](../../../images/adding-an-item-code.png)

If you are using the desktop client or Android app, you can also use [barcode scanning](../barcode-scanning) to add items by scanning the product barcode.

### Batch details

Each batch you receive is shown as a card. At the top of the card, type the **Batch** number. Leave it blank if the item is not managed with batch numbers.

In the card, you can update the following fields:

1. **Packs received**: The number of packs you are receiving
2. **Packs shipped**: The number of packs sent by the supplier (read-only on shipments transferred from another store)
3. **Difference**: The difference between the packs shipped and the packs received
4. **Received pack size**: The number of units per pack (by default, pack size is 1)
5. **Shipped pack size**: The pack size sent by the supplier
6. **Expiry**: The expiry date of the batch. Leave blank if not applicable
7. **Location**: A storage location for the batch (see [Location](#location) below)

<div class="note">If you switch the window to the table view, the number of units received is also shown, with its heading replaced by the name of the unit defined for this item. For example, if the unit is 'Tablet' then the heading will show 'Tablets received'.</div>

If you save a batch without a batch number or expiry date, you are asked whether you want to enter it or continue without it.

**Additional vaccine columns**

The batch card will have extra fields shown when certain preferences are enabled. These preferences are controlled in [Manage > Stores](/docs/manage/facilities/#store-preferences).

The additional fields available with the `Display vaccine in doses` preference on are:

1. **Doses per unit**: The number of doses per unit.
2. **Doses Received**: The number of doses you are receiving. This can be entered manually or calculated based on Pack Size x Packs x Doses

![Doses columns](images/is_doses_columns.png)

The additional field available with the `Manage Vvm Status For Stock` preference on is:

8. **VVM status**: The current VVM Status for the batch.

![VVM status column](images/is_vvm_status_column.png)

<div class="note">
VVM Statuses must also be configured in mSupply by adding a status to the <a href="https://docs.msupply.org.nz/cold_chain_equipment:configure">Vaccine vial monitor list</a>. 
</div>

Selecting a VVM Status in an inbound shipment will generate a VVM Status log. One log will be recorded per batch for the inbound shipment (at shipment status Delivered). Logs can be viewed and edited by selecting the item in `Stock` and selecting the `Status History` tab.

#### Adding Batches

If you are receiving more than one batch number for the same item, you can tap on the `Add batch` button at the top of the window. Each batch has its own card, with buttons to duplicate or delete the batch.

<div class="imagetitle">
In the below example, we are receiving 2 batch numbers for the same item with a different pack size. 
</div>

![Add Item quantities](images/is_additem_quantities.png)

### Pricing & additional info

Each batch card has a `Pricing & additional info` section. Click on it to expand it. In the pricing fields, you can update the following (all are optional):

- **Pack cost price**: The purchasing price per pack of the item (default value is 0)
- **Pack sell price**: The selling price per pack of the item (default value is 0)
- **Line total** (read-only): Total purchasing value for the batch (`[Packs received] x [Pack cost price]`)

<div class="imagetitle">
In the below example, the pricing section of a batch is expanded. 
</div>

![Add Item pricing](images/is_additem_pricing.png)

<div class="tip">The <code>Received pack size</code> and <code>Pack sell price</code> will default to the values specified as <a href="https://docs.msupply.org.nz/items:item_basics:tab_storage?s%5B%5D=preferred&s%5B%5D=pack&s%5B%5D=size#preferred_pack_size">Preferred pack size</a> and <a href="https://docs.msupply.org.nz/items:item_basics:tab_general#default_sell_price_of_preferred_pack_size">Default sell price of preferred pack size</a> if these have been specified for the current item.</div>

#### Pricing on Transferred Shipments

When an Inbound shipment is transferred (the result of an Outbound shipment from another store) the pricing for the incoming stock may already be calculated. There are several ways this pricing can be configured.

The following logic is used to determine the sell price on inbound transfer invoices:

1. If a `default sell price per pack` is set for the item in the receiving store, this price is always used. If the pack size of the inbound invoice line differs from the pack size of the default sell price, the price is adjusted accordingly.

2. If the item has a `margin` set instead, this margin is added to the cost price (the outbound invoice sell price). This margin could be either:

- A margin for the item (configured in the item settings for the receiving store in mSupply)
- A margin for items received from the supplier (set on the supplier's store in mSupply)

  Which of these margins has priority is determined by the [Global preference](/docs/manage/global-preferences/) `Item margin overrides supplier margin`. If this preference is enabled, the item margin is used, otherwise the supplier margin is used. If only one of these margins is set, it is used regardless of the global preference setting.

3. If neither a default sell price nor a margin is set, the inbound invoice line sell price will be the same as the outbound invoice line sell price.

These calculated prices are editable when receiving the inbound shipment, up until it is verified.

### Additional info

The `Pricing & additional info` section also has the following fields:

- **Donor**: A donor, if configured to track donors. See [Track stock by donor](#track-stock-by-donor) for details.
- **Program** and **Activity**: If you have a campaign configured (see [Campaigns](/docs/manage/campaigns/)) or if the item is part of a program which is visible in this store then you can associate the stock line with a campaign or program.
- **Manufacture date**
- **Item variant** and **Manufacturer**: If [Item Variants](/docs/catalogue/items/#item-variants) are configured, you can view and edit the manufacturer for each line. If an item variant is selected, the manufacturer will be automatically set from the variant. Otherwise, you can manually enter a manufacturer.
- **Volume per pack**
- **Note**: This is a free text field that can be used to add a comment about the shipment line.

#### Location

Simply select a storage location from the `Location` field of the batch card.

![Add Item location](images/is_additem_location.png)

<div class="note">
Don't know the storage location yet? You don't have to capture it right away. You can update the storage location at any time if you haven't confirmed the verification yet. 
</div>

### Confirm item and quantities

When you're done, you can add the new line by tapping on:

- `Save` (or press `Alt`+`S`) if you don't want to add another line to your shipment
- `Save & next` (or press `Enter`) if you have other lines to create

Otherwise, you can tap on `Cancel` (or press `Esc`) and your changes won't be saved.

## Adding lines to an inbound shipment using a Master List

Tap on the arrow beside the `Add item` button (top right corner) and select `Add from master list`.

<div class="note">
This option will be disabled if the status of the inbound shipment is anything other than <strong>New</strong>, or if the shipment is linked to a purchase order.
</div>

![Add Item button](images/is_add_from_master_list_button.png)

A new `Add from master list` window opens. Select the required master list in the `Master list` field (if you have some available), then click `Add`.

![Add Item button](../../../images/add-item-master-lists.png)

You will then have placeholder lines added to your shipment, which will then look like this:

![Add Item button](images/is-after-master-list.png)

The imported rows will have zero for the number of packs received, with no batch, expiry or location. You can follow the steps for editing these lines, as detailed above.

## Editing an inbound shipment line

To edit an inbound shipment line, simply tap on it. The same window as for `Add item` opens, except that the item is already chosen and cannot be modified.

### Edit a Shipment Line

<div class="note">
 <b></b> you can edit a shipment line if the shipment has a status lower than <code>Verified</code>. 
</div>

1. Open the inbound shipment you want to edit
2. Tap on the line you want to edit. An identical window to `Add item` appears. At this stage, you can change any of the batch details, for example the number of packs received

<div class="note">
 <b></b> When editing a shipment line, you cannot change the item. You would need to delete the shipment line and to create a new one. 
</div>

### Delete a Shipment line

1. Open the inbound shipment that you would like to edit
2. Make sure that status is not yet `Verified`
3. Select the line(s) you want to delete by checking the box(es) on the left of the list
4. Click the `Delete` button which appears at the bottom of the page.
5. Click `Delete` in the confirmation window.

![Delete inbound shipment line](images/is_delete_lines.png)

<div class="tip">
You can delete multiple lines at once. Be sure to review what is selected before performing the Delete action. 
</div>

### Other line actions

If you have selected some lines by checking the box on the left of the list there are several actions which are possible. These affect the selected lines only.

| Action                     | Effect                                                                                                                                             |
| -------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| Delete                     | As described above, this deletes the selected line(s)                                                                                              |
| Set quantities to 0        | This will set the `Packs received` value for all the selected lines to zero                                                                        |
| Change location            | Opens a window which allows you to choose a storage location for all the selected lines                                                            |
| Program / activity         | Opens a window which allows you to choose a program and activity (campaign). This will be associated with all the selected lines                   |
| Return selected lines      | Opens a window which lets you return some or all of the selected lines. This is only possible if the status of the shipment is `Received` or later |
| Clear selection            | Will clear the selection checkboxes                                                                                                                |

## Upload Documents

You may have related documents you wish to upload and store with an inbound shipment. These could be delivery notes, transport documents, temperature records etc.

The inbound shipment view includes a `Documents` tab. From here, drag and drop files onto the upload area, or click `Browse files` and select the files to upload:

![Upload Document tab and button](images/is_upload_document.png)

Uploaded documents are listed below the upload area. Click on a file name to open or download it, or click the trash icon to remove it:

![Download or Delete Document](images/is_download_delete_document.png)

## Receiving stock with an inbound shipment

### Confirm the delivery of the shipment

Whether your inbound shipment is **manual** or **automatic**, the first step to receive the goods is to confirm the delivery.

At this stage, you don't have to check if quantities or other information are correct, you just have to acknowledge that you have received the goods from your supplier.

To confirm that an inbound shipment has been delivered, click on the `Confirm Delivered` button.

Once you have done this:

- Shipment status is now `Delivered`

<div class="note">
In case your inbound shipment is <b>automatic</b>, you cannot confirm its delivery unless the supplier has confirmed its shipment. In other words, your shipment status has to be <code>SHIPPED</code> before you can confirm that you have received the goods. 
</div>

<div class="note">
Any unallocated lines with a 0 number of packs value will automatically be removed for you when you confirm delivery.
</div>

### Receive goods on the inbound shipment

Once the shipment has been marked as `Delivered` items on the shipment can be physically inspected to confirm the correct items and quantities have been delivered.

Once you have inspected the goods which are part of the shipment, you can confirm the Shipment as `Received` by tapping on the `Confirm Received` button.

Once you have done this:

- Shipment status is now `Received`
- The items on the shipment are added to your stock on hand and are available for distribution

<div class="note">If a batch has been distributed (for example is part of an outbound shipment) then you are not permitted to edit the details. It is a good idea to check incoming stock and adjust the details on the shipment as soon as you can after the shipment arrives.</div>

### Verify your inbound shipment

Verification is the last step to receive goods in mSupply. At this stage, you can check what you have received and make sure that that information in mSupply are correct.

You have the possibility to verify the following information:

- Batch numbers and their expiry dates
- Quantity of packs and pack size
- Pricing information: cost and sell prices

You can also capture where received goods are to be stored in the `Location` field of each batch.

Once all information have been captured or verified, you can confirm the Shipment as `Verified` by tapping on the `Confirm Verified` button.

Once you have done this:

- Shipment status is now `Verified`
- You can no longer edit shipment lines

## Returning stock from an inbound shipment

Sometimes, you might need to return stock that you received via an inbound shipment. You can do this by creating an [Supplier Return](/docs/replenishment/supplier-returns/).

1. Open the inbound shipment for which you would like to return some or all of the stock
2. Make sure that status is at least `Delivered`
3. Select the line(s) you want to return by checking the box(es) on the left of the list
4. Click the `Return selected lines` button which appears at the bottom of the page.

![Process return inbound shipment line](images/return-inbound-shipment-line.png)

#### Select quantity to return

A `Return items` window will open, containing each line you selected to return. Above the list, it shows the supplier the stock is returned to, and a `Supplier reference` field you can edit:

|              Column               | Description                                                                                                                                                                                      |
| :-------------------------------: | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|             **Code**              | Item code                                                                                                                                                                                        |
|             **Name**              | Item name                                                                                                                                                                                        |
|             **Batch**             | Batch number. It is a designation given to products made in the same manufacturing run.                                                                                                          |
|            **Expiry**             | Expiry date of the batch (format: MM/YYYY)                                                                                                                                                       |
|             **Unit**              | Unit of the item                                                                                                                                                                                 |
|           **Pack size**           | Number of units per pack                                                                                                                                                                         |
| **Quantity Available for Return** | Number of packs available. This means the number of packs not already allocated to other shipments or returns, so the quantity could be less than the quantity received in the inbound shipment. |
|            **On hold**            | Whether the batch is on hold                                                                                                                                                                     |
|      **Quantity to Return**       | Number of packs to be returned                                                                                                                                                                   |

![Alt Text](images/is_return_select_quantity.png)

The `Quantity to Return` values will initially be `0`: you can adjust this to return some or all of the available stock.

#### Warnings

If you forget to enter a quantity to return for any batch and click `Next step`, you will see the warning _"Please add some quantities to return before proceeding to the next step"_. You'll need to add a quantity to return from at least one batch. You can click `Cancel` if you no longer want to return any of this stock.
![Alt Text](images/is_selectquantity_warning.png)

#### Provide reasons

Once you are happy with your quantities to return, you can click `Next step`. The list of batches will be filtered to only include the batches you provided a return quantity for. In this view, you can provide a reason for returning each batch, and an additional comment.

![Alt Text](images/is_return_lines.png)

#### Confirm

When you are happy with the quantities and reasons, you can press on:

- the `Save` button. A Supplier Return will be created, and you will be redirected to view it. The quantities of stock selected to return will be reserved for the new return.
- the `Back` button, to go back to the `Select quantity` step

## Viewing an inbound shipment

When viewing a specific shipment, each batch on the shipment is listed separately.

If you do not have enough room on your screen, or simply aren't interested in some of the columns shown, you have the option of hiding which columns are shown in this view.

Click on the `Edit columns` button which is at the top of the table. This gives a list of the columns available, where you can choose the columns you want to see. The options chosen are stored for the current browser, so next time you view an inbound shipment, you will see the selected columns only.

![Hide columns](images/is_show_hide_columns.png)

## Track stock by donor

You can track stock by donor throughout the system. A donor can be linked to an inbound shipment and you can also specify the donor for each line on the shipment.

To begin, enable the [Global preference](/docs/manage/global-preferences/) for `Allow tracking of stock by donor`. Then configure some donors in the mSupply central server. This [documentation page](https://docs.msupply.org.nz/receiving_goods:donors?s[]=donor#adding_or_editing_donors) will tell you how.

Once you have enabled the preference and have some donors configured, open the [information panel](#view-or-edit-the-inbound-shipment-information-panel) of your inbound shipment

Here you can view the currently allocated donor and add or change a donor. Click the pencil icon to show the `Donor` window:

![Edit donor](images/edit_donor.png)

When selecting a donor you have the option to specify how this will affect lines on the shipment:

- `Assign to all lines`: the selected donor is linked to every line on the shipment
- `Update lines that already have a donor`: the selected donor replaces the existing donor if one is assigned to a line
- `Assign only to lines with no donor`: only lines with no donor will be linked to this donor
- `Apply to new lines only`: existing lines are not changed

Click `Save` to apply the donor.

When editing a line on the shipment, the `Pricing & additional info` section of each batch will have a `Donor` selection if you have the preference enabled:

![Donor per line](images/edit_line_donor.png)

Simply select the donor for that stock line.

## Linking an internal order

If the [store preference](/docs/settings/configuration/#store-preferences) `Can manually link requisition to supplier invoice` is enabled in the current store, then it is possible to link a manually created inbound shipment to an internal order.

This allows you to create a link between the internal order and inbound shipment and also lets you easily add all items which are on the order to this inbound shipment.

### How to link an internal order

Ensure that the store preference mentioned above is enabled.

Click the `New shipment` button to create a new manual inbound shipment and select a supplier as usual. With the preference enabled, if this store has internal orders for the selected supplier, you will then see a `Link internal order` window showing them.

<div class="note">Only orders in the <i>Sent</i> status are shown in the list</div>

![Select internal order](images/linked_internal_orders.png)

From this window you can

- Click **Cancel** to stop creating the inbound shipment
- Click **Next** to continue creating without linking an internal order
- Click on one of the internal orders in the table: this will link the order to the newly created inbound shipment

### Working with a linked inbound shipment

A link to the internal order is shown in the _Related documents_ section of the information panel:

![Related documents link](images/linked_related_docs.png)

and a corresponding link is shown on the internal order, allowing you to quickly move between the two.

Once the shipment and order are linked you are able to add lines from the internal order to the shipment.
Click the arrow beside the **Add item** button to expand it and view the other options:

![Add from internal order](images/linked_add_from_order.png)

Click the option **Add from internal order**.

An `Add lines from internal order` window is shown which lists all of the item lines in the internal order, with the quantity requested. You can then click the checkboxes to select which lines to add to the shipment.

<div class="tip">You can click the top checkbox to select or deselect all lines</div>

![Add lines from internal order](images/linked_add_lines.png)

Click the **Select** button to add the lines to the shipment.
