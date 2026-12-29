+++
title = "Stock"
description = "Stock"
date = 2022-03-19T18:20:00+00:00
updated = 2026-12-08T18:20:00+00:00
draft = false
weight = 62
sort_by = "weight"
template = "docs/page.html"

[extra]
toc = true
top = false
+++

One of the most important - but easiest - tasks in mSupply is to check how much stock you have on hand. When you create an Outbound Shipment and add an item, mSupply will tell you if you have enough stock. But at many other times, you might want to quickly check, and it is very simple to do so.

## Viewing stock

In the navigation panel, Go to `Inventory` and tap on the `Stock` submenu:

![Stock: nav](images/stock_gotostock.png)

A detailed list of your inventory appears:

![Stock: list](images/stock_viewstock.png)

| Column               | Description                                                                                                                                                                                    |
| :------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Code**             | Code assigned to this item in mSupply                                                                                                                                                          |
| **Name**             | This is the name by which mSupply will refer to the item                                                                                                                                       |
| **Master lists**     | Displays the name of all master lists which this item belongs to                                                                                                                               |
| **Batch**            | Batch number of the stock line                                                                                                                                                                 |
| **On hold**          | Shows whether the stock line is on hold                                                                                                                                                        |
| **Expiry date**      | Expiry date of the batch. Note that the date shows in a red font if there is less than four months from now until the expiry date.                                                             |
| **Manufacture date** | The manufacture date of the batch                                                                                                                                                              |
| **VVM Status\***     | <p style="margin-bottom: 0">Indicates the vaccine's viability.</p> <small>\*Enabled via the [Manage VVM status for stock](/docs/manage/facilities/#store-preferences) store preference</small> |
| **Location code**    | The code of the location where the item is stored in your facility                                                                                                                             |
| **Location name**    | The name of that location                                                                                                                                                                      |
| **Unit**             | The unit of measure for the item                                                                                                                                                               |
| **Pack size**        | The pack size of the item                                                                                                                                                                      |
| **Pack qty**         | Total quantity of stock in your store, in packs                                                                                                                                                |
| **SOH**              | Total quantity of stock in your store, in units                                                                                                                                                |
| **Available stock**  | Available stock on hand (not allocated for distribution), in units                                                                                                                             |
| **Pack cost price**  | Cost price per pack                                                                                                                                                                            |
| **Pack sell price**  | Sell price per pack                                                                                                                                                                            |
| **Total**            | Total value of SOH (`Pack qty x Pack cost price`)                                                                                                                                                    |
| **Manufacturer**     | The manufacturer of this stock item. Automatically set when an item variant is selected, or can be manually entered                                                                            |
| **Donor\***          | <p style="margin-bottom: 0">The donor of this stock line. Empty if the stock line has no donor.</p> <small>\*Enabled via the [Allow tracking of stock by donor](/docs/manage/global-preferences/) global preference</small> |
| **Supplier**         | Shows the source of this stock item                                                                                                                                                            |
| **Activity**         | The [campaign](/docs/manage/campaigns/) this stock is allocated to, if any                                                                                                                     |

### Looking for a specific item

There are a number of available filters, to help you find the stock you are looking for. Click `Add filter` to filter by master list, location, expiry date, on hold or VVM status. You can also use the `Search` filter to filter by item name, code or batch.

![Stock: filter](images/stock_filter.png)

By default, the list has an `Expiry status: Not expired` filter, so expired stock is hidden. Remove the filter, or use `Clear all`, to see all of your stock.

If you use [campaigns](/docs/manage/campaigns/), you can also filter the list by `Activity` to show only the stock allocated to a particular campaign, and sort the list by campaign using the `Activity` column header.

If the [Allow tracking of stock by donor](/docs/manage/global-preferences/) global preference is enabled, you can also filter the list by `Donor` to show only the stock from a particular donor. Start typing the donor's name and choose it from the list.

### Group by item

To reduce the number of rows displayed in the table you can click the `Group by item` icon in the toolbar at the top right of the table, next to the row count. Click it again to show the stock lines ungrouped.

![Stock: Group by item icon in the table toolbar](images/stock_group_by_item.png)

Doing so will group stock lines by the item. Each group row shows the item code and the number of stock lines in the group, and you can expand it to see the stock lines:

![Stock: filter](images/stock_grouped_by_item.png)

### Exporting Stock

The list of Stock can be exported to a comma separated file (csv) or an Excel file. Simply click the `Export CSV` button (on the right, at the top of the page) to download the file, or use its arrow to export to Excel:

![Export button](images/export.png)

The export function will download all stock lines, not just the current page.

The exported data includes the campaign (`Activity`) column, so you can report on stock by campaign in your spreadsheet. If the Allow tracking of stock by donor global preference is enabled, it also includes the `Donor` column. Exports also include the **store name and code** (in the data itself, in the download filename, and in the Excel sheet name), so it is clear which store the data came from when you are working with exports from several stores.

### Non standard items

What happens if a supplier sends you stock of an item which is not currently visible in your store?

In this case the following happens:

- The stock line for this item appears in your store and is visible in the Stock list
- The item now shows in your item list
- You are able to issue that stock in an outbound shipment or prescription

Note that the item will only show while you have stock on hand for it, so if you issue all of the stock it will no longer appear in your item list.

You also cannot order more of this item - it cannot be added the item to a manual inbound shipment or an internal order.

## Creating a new stock line (positive adjustment)

<div class="note">
It's rare that you should need to create a new Stock line in this way. Your stock should be introduced by Inbound Shipments, or adjusted via a Stocktake.
</div>

To create a new stock line (i.e., positive adjustment), click the `New stock` button in the top right of your screen.

![Stock: new](images/stock_new.png)

The `Stock line details` window will appear, where you can select the item you are creating this new stock line for.

![New stock line: select item](images/stock_new_item.png)

You can look up an item by:

- Reading through the list of available items
- Typing some or all of the item name
- Typing some or all of an item code

Click on the name, or use the arrow keys to navigate to your desired item and press `Enter`.

After selecting an item, you can enter the information for this new stock line. The fields are grouped into `Stock levels`, `Batch & dates`, `Pricing`, `Storage & pack` and `Supply chain` sections. You must at least provide a pack quantity and pack size.

![New stock line: enter details](images/stock_new_details.png)

See the [Campaigns](/docs/manage/campaigns/) page for details of how to configure campaigns.

<div class="tip">When adding a batch the <code>Pack size</code> and <code>Sell price</code> will default to the value specified by the <a href="https://docs.msupply.org.nz/items:item_basics:tab_storage?s%5B%5D=preferred&s%5B%5D=pack&s%5B%5D=size#preferred_pack_size">Preferred pack size</a> and <a href="https://docs.msupply.org.nz/items:item_basics:tab_general#default_sell_price_of_preferred_pack_size">Default sell price of preferred pack size</a> if they have been specified for the current item.</div>

There are some fields which only show if enabled:

### Reasons

If you have [inventory adjustment reasons](https://docs.msupply.org.nz/preferences:options?s[]=reasons) configured on your mSupply central server, then you are also required to enter a reason when creating a new stock line.

If this is the case, the `Reason` field is required:

![New stock line: enter reason](images/stock_new_reason.png)

### Item Variant

[Item Variants](/docs/catalogue/items/#item-variants) will be available for selection if they are configured in your system. When you select an item that has variants, a window asks whether the stock is one of them. It shows the variants as clickable cards with the variant name, manufacturer, cold storage type and VVM type (for vaccines). Click a card to select that variant, or click `No, enter values manually` to enter the details yourself.

Item variants include packaging information - if your new stock line has a
matching pack size, the `Volume per pack` field will be automatically populated.

![Item variant slide](images/item-variant-slide.png)

### Manufacturer

You can view and edit the manufacturer for a stock line. The manufacturer is shown as a read-only column in the stock list, and can be edited from the stock line detail view. If an item variant is selected, the manufacturer will be automatically set from the variant. Otherwise, you can manually enter a manufacturer.

### Volume per pack

Specify the volume of a single pack in cubic metres. This is used to calculate the available storage space when stock is stored in a location. Note that you will need to also record the volume of the location in order to see the [remaining capacity](/docs/inventory/locations/#assigning-locations-to-stock) of the location.

The `Total volume` field below shows you the calculated value of the volume used by this stock line, which is the volume per pack \* the number of packs (`Pack Qty`),

### Donor

If the [Allow tracking of stock by donor](/docs/manage/global-preferences/) global preference is enabled then you can allocate a donor to this stock line.

### Doses

If the [Manage vaccines in doses](/docs/manage/facilities/#store-preferences) store preference is enabled, the stock line details of a vaccine item show the number of doses next to the pack quantity and stock figures, for example `40 (1,200 Doses)`.

![New stock line: pack quantity with doses](images/pack_qty_with_doses.png)

Once you are happy with the batch information, click `OK`. This will save your new stock line by creating an `Inventory Adjustment`. You will be redirected to the Stock line details page.

## Viewing stock line details

To view the details on a specific batch, click that line from the `Stock` list view. You will be redirected to the Stock details page.

### Details tab

On the main `Details` tab, you can view and change the properties of this batch. The fields are grouped into the same sections as when creating a stock line.

![Stock detail tab](images/stock_detail_tab.png)

Once you are happy with your changes, press the `Save` button in the bottom right. You can also use the `Cancel` button to reset your changes. When there are no changes, the button reads `Close` and returns you to the stock list.

You'll note that you can't edit `Pack qty` or `Pack size` from this view; they are shown as read-only values along with `Available packs`, `Available stock` and `SOH`. You can do this via [Repacks](#repacking-stock) and [Adjustments](#adjusting-stock-level).

`On hold`: To hold a stock line, check the `On hold` checkbox. Once an stock line is held, it cannot be issued. It will still be included when calculating available stock, but held stock lines are unavailable for issue in both outbound shipments and prescriptions.

#### Updating barcode

When running the Android version of Open mSupply with a camera, there is an additional button shown next to the barcode field when editing a stock line:

![Scan button](images/stock-line-edit-scan.png)

Clicking this will start the camera to scan a barcode. With a hardware barcode scanner connected, there is no button: the scanner is always listening, so you can scan straight into the barcode field.
If a barcode is scanned successfully, then the barcode field is populated with the scanned value. If a QR code which has a batch and expiry information is scanned, then these fields on the stock edit window are also populated from the scanned code.

Once you have updated the barcode, this code is associated with the item, for this particular pack size. This item will now be automatically detected when adding items to an Outbound Shipment using a barcode scanner.

Barcodes updated in this way will also synchronised with other stores, which means that codes you scan here will allow other stores to automatically add these items to Outbound Shipments using a barcode scanner.

### Log tab

To see changes made to this stock line, you can click the `Log` tab. The list shows each event (for example `Inventory adjustment`, `Stock line edited` or `Repacked`) with the details of what changed, along with the date and time of the change and the user that made the change.

<div class="imagetitle" style="margin-bottom: 40px;">Log, showing changes made to this batch</div>

![Stock line log](images/stock_line_edit_log.png)

### Ledger tab

The `Log` tab shows changes relating to the batch, such as changes in location or pricing. The `Ledger` tab shows the stock movements for a particular stock line. These could be the result of Inbound/Outbound Shipments, Returns, Repacks or Inventory Adjustments. For each movement you can see the type and number of the transaction, the quantity in units (`Unit qty`), the reason, the resulting `Balance` and the user.

<div class="imagetitle" style="margin-bottom: 40px;">Ledger, showing stock movements of this batch</div>

![Stock line ledger](images/stock_ledger.png)

### VVM status tab

When viewing a stock line for a vaccine item you will see, in addition to the tabs listed above, a tab labelled `VVM status`. Here you can view the list of VVM status entries for this stock line.

![VVM History tab](images/vvm_history_tab.png)

To update the VVM status of this stock click on the `New status entry` button. A `New VVM status` window opens, which allows you to choose the status level and optionally enter a comment.

![VVM History tab](images/vvm_history_add_status.png)

<div class="tip">VVM statuses are configured on the mSupply central server. Refer to the <a href="https://docs.msupply.org.nz/cold_chain_equipment:configure#set_up_vaccine_vial_monitor_vvm_statuses">documentation</a> for how to do this.</div>

## Repacking stock

The repack feature gives us the ability to break down stock into smaller pack sizes, consolidate it into larger pack sizes or move part or all of a stock line to a new location.

In the top right corner of the stock line detail page, click the `Repack` button.

![Stock repack button](images/stock_repack.png)

A `Repack details` window opens. To begin with, the stock line won't have any repacks showing, so you'll see a window like this:

![Repack window with no repacks](images/repack-no-repacks.png)

Click the `New` button to start a repack:

![Repack entry form](images/repack-enter.png)

From here, you can enter the `Number of packs to repack`, up to a maximum of the current number of packs in stock (shown next to `Packs available`).

You can then enter a `New pack size`, and optionally, choose a `New location` for the new stock. The `New number of packs` is calculated automatically.
Click `Save` to save the changes. Clicking `Export/Print` will allow you to print details of this repack action.

The repacks made from this stock item are shown in a list:

![Repack list](images/repack-list.png)

Clicking on one of the lines will show details of the repack, including the original pack size and location next to the new ones, and allow printing of it with `Export/Print`:

![View an existing repack](images/repack-view.png)

Click the `Cancel` button at any time to close the repack modal.

## Adjusting stock level

<div class="note">
Typically, inventory adjustments would be done via a Stocktake. Adjusting a singular stock line should only happen on one-off occasions, such as reducing the stock level if some vials are broken.
</div>

The `Adjust` feature gives us the ability to increase or decrease the stock level of a single batch, without needing to go through the full stocktake process.

In the top right corner of the stock line detail page, click the `Adjust` button.

![Stock adjust button](images/stock_adjust.png)

A `Stock adjustment` window will open. Under `Adjust packs`, choose whether you would like to `Increase` or `Decrease` the quantity of packs, and enter by how many. The window shows the current number of packs and what it will be after the adjustment. You can also change the `Date` of the adjustment, to record one that happened earlier.

![Stock adjust form](images/stock_adjust_form.png)

If you have [inventory adjustment reasons](https://docs.msupply.org.nz/preferences:options?s[]=reasons) configured in your central server, then you are also required to select a `Reason` once you have entered the number of packs.

When you are ready to adjust the stock level, click the `OK` button. You will then see your updated pack quantity in the [Details tab](#details-tab), and can review the adjustment in the [Ledger tab](#ledger-tab).

Click the `Cancel` button at any time to close the adjust modal.

### Reason Types

There are several [reason types](https://docs.msupply.org.nz/preferences:options?s[]=reasons) configurable in mSupply. You'll have different options available depending on the type of adjustment you are making, and the type of item.

| Adjustment              | Item                   | Facility Type       | Reason types                              |
| :---------------------- | :--------------------- | :------------------ | :---------------------------------------- |
| **Inventory addition**  | Vaccine or non-vaccine | Store or Dispensary | Positive Inventory Adjustment             |
| **Inventory reduction** | Non-vaccine            | Store or Dispensary | Negative Inventory adjustment             |
|                         | Vaccine                | Store               | Closed Vial Wastage                       |
|                         |                        | Dispensary          | Closed Vial Wastage and Open Vial Wastage |
