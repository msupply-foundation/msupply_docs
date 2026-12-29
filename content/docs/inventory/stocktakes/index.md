+++
title = "Stocktakes"
description = "Counting and adjusting stock."
date = 2022-03-19T18:20:00+00:00
updated = 2022-03-19T18:20:00+00:00
draft = false
weight = 63
sort_by = "weight"
template = "docs/page.html"

[extra]
lead = "Counting and adjusting stock"
toc = true
top = false
+++

Open mSupply will automatically keep track of your stock levels for you, as you receive and distribute it. But sometimes data gets entered incorrectly or stock goes out without anyone making an entry in the system.

Of course, we try not to let that happen but, if it does happen, we can make corrections. The easiest way to maintain accurate stock records in the system is to do a regular **Stocktake**.

In Open mSupply, you can easily do a stocktake for:

- A full inventory
- A limited range of items
- A single item

## Viewing Stocktakes

To view your stocktakes, go to `Inventory` and then `Stocktakes` in the navigation panel:

![Stocktake: nav](images/stocktake_gotost.png)

This brings up a list of all your stocktakes:

![Stocktake: list](images/stocktake_stocktakelist.png)

For each stocktake you can see:

| Column          | Description                                                                                                                                                                                       |
| :-------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **#**           | The number of the stocktake                                                                                                                                                                       |
| **Status**      | The status of the stocktake. _New_: a currently active stocktake. _New (On Hold)_: an active stocktake that has been put on hold and can't be edited. _Finalised_: the stocktake is complete and can no longer be edited |
| **Description** | The description of the stocktake (e.g. March Stocktake)                                                                                                                                           |
| **Created**     | The date the stocktake was created                                                                                                                                                                |
| **Comment**     | An icon shows when the stocktake has a comment. Hover over it to read the comment                                                                                                                 |

Use `Add filter` above the list to narrow it down, for example by status. The `Export CSV` button exports the list; its arrow offers an Excel export as well.

<div class="warning">
There is little point in keeping old stocktakes with status = <code>NEW</code>, and it can even be quite dangerous, especially if you are about to create a new stocktake containing the same items. If time has passed since the stocktake was created, then the snapshot and actual quantities are almost certainly incorrect. For good housekeeping reasons, it is good practice to delete old <code>NEW</code> stocktakes.
</div>

## Initial stocktake

The first stocktake recorded on a facility should be an initial stocktake. This is designed for ease of use entering stock into your store in Open mSupply for the first time.

When your store has no stocktakes yet, the stocktake list shows a message with an `initial stocktake` link. Click the link, then confirm with `Create initial stocktake`.

![Stocktake: initial](images/stocktake_initial_stocktake.png)

<div class="tip">
You can only create an initial stocktake if there are no stocktakes previously created for your store.
</div>

An initial stocktake will have placeholder lines for all items visible to your store. As all items counted are being added for the first time, [entering reasons](#entering-reasons) is not required of you on this stocktake.

## Creating a New Stocktake

Let's start a new stocktake. To do so, click the `New stocktake` button at the top right of the stocktake list.

![Stocktake: new](images/stocktake_newstocktake.png)

A `New stocktake` window appears, with three types of stocktake to choose from:

- **Full stocktake**: count every item in your store. The `Include` option chooses between `Items with stock on hand` (the default) and `All items`, which also adds items with no stock recorded in the system.

![Stocktake: New modal](images/stocktake_newmodal.png)

- **Filtered stocktake**: narrow down the items included by `Master list`, `Location` or `Items expiring before`. The `Include` option works as for a full stocktake.

![Stocktake: new filtered](images/stocktake_new_filtered_stocktake.png)

- **Blank stocktake**: create a stocktake with no lines. You can add items manually once the stocktake is created.

![Stocktake: new blank](images/stocktake_new_blank_stocktake.png)

<div class="note">
If the <a href="/docs/manage/facilities/#store-preferences">Manage VVM status for stock</a> store preference is enabled, a VVM status filter will also be available.
</div>

The window shows roughly how many lines the stocktake will have. Click `Create stocktake` when you are ready.

The stocktake will then be created and stock lines will be used to populate the values for batch, expiry, pack size and `Packs snapshot`. Lines that haven't been counted yet are tinted and marked `Not counted`, until a value is entered for `Packs counted`.

![Stocktake with placeholders](images/stocktake-placeholders.png)

<div class="tip">
Don't worry if an item is missing from your newly created stocktake. You will have the possibility to add more items to your stocktake afterwards. 
</div>

### Blind stocktakes

By default, a stocktake shows the expected (snapshot) number of packs next to each line as you count. A **blind stocktake** hides these expected figures while counting, so staff record only what they physically count without being influenced by what the system expects. This helps reduce counting bias and gives you a more honest measure of how accurate your stock records are.

When counting a blind stocktake, the snapshot and difference values are hidden. The expected quantities and the calculated difference are still recorded behind the scenes, and become visible again once the stocktake is finalised, so you can review the variance and it is still captured in the [stocktake variance report](/docs/getting-started/reports/).

To enable the blind stocktake feature, enable the `Enable blind stocktake` store [preference](/docs/manage/facilities/#available-preferences). The `New stocktake` window then shows a message that blind stocktake is enabled.

#### Vaccines

If you have the [Manage vaccines in doses](/docs/manage/facilities/#store-preferences) store preference enabled you will see a `Doses counted` column. A `Doses per unit` column, showing the number of doses per unit (e.g. `Vial`) for vaccine items, is also available: it is hidden by default, and you can show it from the table's column settings.

![Vaccine line](images/stocktake-vaccine-table.png)

### Entering counted packs

To start entering stocktake data for an item, click on the stocktake row you would like to edit. A window appears with a row for each batch of the item, where you can enter `Packs counted`. The rows also hold the other data for each batch, like the expiry date, pricing, location or manufacturer, in one wide table: scroll sideways to reach them.

Batches of the item that have stock in your store but aren't yet part of the stocktake are shown as unticked rows. Tick `Count this line` to include one.

Click `Save` to save your changes, or `Save & next` to save and move on to the next item.

If [Item Variants](/docs/catalogue/items/#item-variants) are configured, you can select a variant using the Item Variant selection panel, which displays variants as clickable cards showing the variant name, manufacturer, and VVM type (for vaccines). Selecting a variant will automatically set the manufacturer. You can also choose `Manual input` to enter a manufacturer manually.

![Stocktake edit window](images/stocktake_edit.png)

You can use the `Add batch` button to add more batches of a particular item during your stocktake. This will add a new blank row, where you can enter batch information and the counted number of packs.

![Stocktake add batch](images/stocktake_add_batch.png)

<div class="note">You are not able to edit the pack size of stocktake rows which are linked to an existing stock line. If you wish to repack, follow the instructions in <a href="/docs/inventory/stock-view/#repacking-stock">Repack</a>.</div>

### Entering reasons

If you have [inventory adjustment options](https://docs.msupply.org.nz/preferences:options?s[]=reasons) configured on your mSupply central server, then you are required to enter a reason when the `counted packs` specified does not match the snapshot packs.

For example, if you enter `74` for `Packs counted` on a batch with a snapshot of 79 packs, the row turns amber, shows `5 short` under the count, and asks you to choose a reason for the 5 missing packs. Select one of the negative inventory adjustment reasons:

![Stocktake reasons](images/stocktake_reasons.png)

Until every line that needs one has a reason, the bottom of the window says how many lines still need a reason:

![Stocktake reasons error](images/stocktake_reasons_error.png)

The rows that need a reason stay highlighted:

![Stocktake reasons error highlight](images/stocktake_reasons_error_highlight.png)

### Reason Types

There are several [reason types](https://docs.msupply.org.nz/preferences:options?s[]=reasons) configurable in mSupply. You'll have different options available depending on the type of adjustment you are making, and the type of item.

| Adjustment              | Item                   | Facility Type       | Reason types                              |
| :---------------------- | :--------------------- | :------------------ | :---------------------------------------- |
| **Inventory addition**  | Vaccine or non-vaccine | Store or Dispensary | Positive Inventory Adjustment             |
| **Inventory reduction** | Non-vaccine            | Store or Dispensary | Negative Inventory adjustment             |
|                         | Vaccine                | Store               | Closed Vial Wastage                       |
|                         |                        | Dispensary          | Closed Vial Wastage and Open Vial Wastage |

### VVM Status

You can update lots of information about the stock line as you do your stocktake, such as the batch number, expiry date, and location. If you are using the <a href="/docs/manage/facilities/#store-preferences">Manage VVM status for stock</a> store preference, you will also be able to update the VVM status of vaccine items.

![Stocktake VVM status](images/stocktake_change_vvm.png)

VVM status changes will be applied when you finalise the stocktake. You can view the status change in the stock line VVM status history.

### Adding items

If an item was not included in the generated stocktake rows when you created your stocktake, you can add it manually by clicking the `Add item` button at the top right of your screen.

![Stocktake add item](images/stocktake_add_item.png)

A window will appear, where you can select the item you would like to add to your stocktake.

![Stocktake add item window](images/stocktake_add_item_modal.png)

Once you select an item, stocktake rows will be generated for any batches of that item with stock, and you can carry out your stocktake data entry as above.

![Stocktake add item with batches](images/stocktake_newitem_with_batches.png)

If there are no batches with stock for that item, your batch list will be empty. The `Add batch` button will add a new blank row, where you can enter batch information and the counted number of packs.

![Stocktake add item no batches](images/stocktake_newitem_no_batches.png)

<div class="tip">When adding a batch the <code>Pack size</code> and <code>Pack sell price</code> will default to the value specified by the <a href="https://docs.msupply.org.nz/items:item_basics:tab_storage?s%5B%5D=preferred&s%5B%5D=pack&s%5B%5D=size#preferred_pack_size">Preferred pack size</a> and <a href="https://docs.msupply.org.nz/items:item_basics:tab_general#default_sell_price_of_preferred_pack_size">Default sell price of preferred pack size</a> if they have been specified for the current item.</div>

## Printing Stocktake sheet

When viewing a specific stocktake, click the `Export/Print` button at the top right of the page.

![Print button](../../images/print_button.png)

A `Select a form` window appears. Choose the report you want (for example a stocktake sheet, with or without the snapshot quantities, or a stocktake variance report), then click `Print` to print it, or `Download PDF` to save it as a PDF file.

![Print menu](images/stocktake_print_menu.png)

## Supporting documents

You can attach supporting documents to a stocktake - for example a signed validation sheet, a photo of a count, or a scanned tally sheet. This keeps the evidence for a count together with the stocktake record.

To add a document, open the stocktake's `Documents` tab, use the upload option and select the file you want to attach. Uploaded documents are listed with their **upload date** and **file size** so you can tell them apart at a glance.

## Filtering lines

The list of stocktake lines can get very long if you have a large stocktake. To make working with the stocktake easier to manage, you can filter the list by item name or code.

In the `Code or name` filter above the lines, simply enter some or all of an item code:

![Filter by code](images/stocktake_filter_code.png)

Or, enter some of an item's name:

![Filter by code](images/stocktake_filter_name.png)

You can also filter the lines by `Location` or `Expiry date`.

If you use [campaigns](/docs/manage/campaigns/), an `Activity` filter is available in the stocktake view so you can narrow down which stock belongs to which campaign.

If the [Allow tracking of stock by donor](/docs/manage/global-preferences/) global preference is enabled, you can also filter the lines by `Donor` to show only the lines for stock from a particular donor. Start typing the donor's name and choose it from the list. Remove the filter to see every line again.

While the `Donor` filter is on, opening a line shows only that donor's batches of the item, with a note above them saying so. A batch you add there starts with that donor.

## Bulk actions

Sometimes you may want to make changes to many or all of the lines in your stocktake. Bulk actions are available for some of these changes.

### Change location

Use the checkbox column to select the lines you wish to change the location for. A footer will display at the bottom of the screen when a stocktake line is selected. It shows the number of stocktake lines selected, the actions which can be taken, and a `Clear selection` button. Click `Change location`.

![Stocktake actions](images/change-location-stocktake-line.png)

This will bring up a `Change location` window where you can select which location you would like to move the stock lines to:

![Stocktake change location](images/stocktake_change_location.png)

Select a location and press `Apply`. All selected stock lines will now have an updated location.

### Reduce number of packs to 0

Use the checkbox column to select the lines you wish to reduce to 0. Click the `Reduce to 0` button which appears at the bottom of the page.

![Stocktake action reduce to 0](images/reduce-to-zero-stocktake-line.png)

This will bring up a `Reduce to 0` confirmation window:

![Stocktake reduce to 0](images/stocktake_reduce_0.png)

If [inventory adjustment reasons](https://docs.msupply.org.nz/preferences:options?s[]=reasons) are configured from the central server, you will also be required to supply the reason for reducing the stock level:

![Stocktake reduce to 0 select reason](images/stocktake_reduce_0_reason.png)

Select a reason and press `Apply`. All selected stock lines will now have a `Packs counted` value of 0.

### Deleting stocktake lines

Use the checkbox column to select the lines you wish to delete. A footer will display at the bottom of the screen when a stocktake line is selected, showing the number of lines selected and the actions which can be taken. Click `Delete`.

This will bring up a confirmation popup:

![Stocktake delete selected](images/stocktake_delete_selected_lines.png)

Once you press `Delete`, the selected lines will be deleted from the stocktake.

## Putting a stocktake on hold

While a stocktake is `New`, you can use the `On hold` switch at the bottom of the stocktake to stop any further changes to it, for example while the count is being checked. A stocktake on hold shows as `New (On Hold)` in the list, and can't be edited until you turn the switch off again.

## Finalising a stocktake

When counting is complete, click the `Finalised` button at the bottom right of the stocktake, then `Confirm Finalised`. Finalising applies the counted quantities (and any VVM status changes) to your stock. A finalised stocktake can no longer be edited.

The stocktake's details panel shows who entered, counted and verified it, along with its comment. Its `Actions` section lets you delete the stocktake while it is still `New` and not on hold.
