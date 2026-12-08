+++
title = "Stores"
description = "Manage all stores"
date = 2022-05-17T16:20:00+00:00
updated = 2026-12-08T00:00:00+00:00
draft = false
weight = 1
sort_by = "weight"
template = "docs/page.html"

[extra]
toc = true
top = false
+++

The Stores list is available only on the [Open mSupply Central Server](/docs/getting-started/central-server). This is where you can view all stores, and manage their properties.

## Viewing Stores

Choose `Manage` > `Stores` in the navigation panel.

You will be presented with a list of stores in your system.

![store list](images/facilities.png)

The list of Stores is divided into 5 columns:

| Column       | Description                      |
| :----------- | :------------------------------- |
| **Code**     | The code for the store           |
| **Name**     | Store name                       |
| **Supplier** | Whether this store is a supplier |
| **Customer** | Whether this store is a customer |
| **Donor**    | Whether this store is a donor    |

1. The number of stores in the list is shown at the top right of the list (for example `11 rows`).
2. If you have more stores than fit on one page, a pager appears at the bottom of the list. Navigate to the other pages by clicking on the page number or using the right or left arrows.
3. You can select a different number of rows to show per page using `Rows per page` in the table settings menu (the cog icon at the top right of the list).

### Searching stores

You can filter the list of stores by name or by code. This can be useful if you're looking for one particular store!

In the `Code or name` filter at the top left of the list, type some (or all) of a store name or store code. The list will now contain all matching stores:

![Stores filter](images/facilities_filter.png)

## Store Preferences

Store preferences allow the configuration of Open mSupply for a specific store. A short description of each preference is given below, with further detail in their related areas of the documentation.

To configure preferences for a store, select that store from the list. The store editor will open: click the `Preferences` tab.

![Store preferences](images/store_preferences.png)

You can type in the box at the top of the tab to filter the list of preferences. Toggle the preferences on or off as required. Some preferences are in collapsible groups (`Procurement` and `Dispensing`) below the other preferences: click a group to open it.

When you are finished, click `Save` to save your changes, or `Cancel` to close the window without saving.

### Available Preferences

<table class="docs">
    <thead>
        <tr>
            <th>Preference Name</th>
            <th>Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Show indicative price on internal orders and requisitions</td>
            <td>When this preference is enabled, an Indicative Price column is displayed on internal orders (in the requesting store) and on the corresponding requisitions (in the supplying store).</td>
        </tr>
        <tr>
            <td>Enable blind stock take</td>
            <td>Hides the display of the snapshot quantity in stocktakes if enabled</td>
        </tr>
        <tr>
            <td>Order in packs</td>
            <td>Defaults the Internal Order/Requisition representation to packs instead of units</td>
        </tr>
        <tr>
            <td>Sort available batches by VVM status then expiry</td>
            <td>Auto-allocation in Outbound Shipments and Prescriptions uses VVM status first, then FEFO</td>
        </tr>
        <tr>
            <td>Use simplified mobile UI</td>
            <td>Reduces number of fields and elements for tablets - see the <a
                    href="/docs/settings/simplified-ui">simplified tablet UI</a> page for details. Requires legacy store
                preference.</td>
        </tr>
        <tr>
            <td>Disable manual returns</td>
            <td>When this preference is enabled, the option to create supplier or customer returns manually is removed. Returns can only be created from an existing shipment.</td>
        </tr>
        <tr>
            <td>Auto finalise fulfilled requisitions</td>
            <td>Turn this on to have customer requisitions close automatically when all requested quantities have been
                shipped on outbound shipments.</td>
        </tr>
        <tr>
            <td>Automatically verify inbound shipments</td>
            <td>When enabled and a supplier sends an outbound shipment to the store, the automatically created inbound
                shipment will be in the <code>Verified</code> status and stock will be available.</td>
        </tr>
        <tr>
            <td>Manage VVM status for stock</td>
            <td>Enables a <code>VVM status</code> field on stock</td>
        </tr>
        <tr>
            <td>Manage vaccines in doses</td>
            <td>View stock levels and transactions for vaccine items in doses, rather than units or packs</td>
        </tr>
        <tr>
            <td>Can create internal order from a requisition</td>
            <td>Allows users to create an Internal Order from a Requisition</td>
        </tr>
        <tr>
            <td>Select destination store for an internal order</td>
            <td>Allows users to select the destination store when creating an Internal Order from a Requisition to
                change the destination of the supplier's Outbound Shipment</td>
        </tr>
        <tr>
            <td>Allow changing target months of stock on internal orders</td>
            <td>On unless turned off. When it is off for a store that has a <code>Supply interval</code> store property,
                the <code>Target MOS</code> on general internal orders is fixed to the store's supply interval plus
                stock safety buffer and cannot be changed on the order. See <a
                    href="/docs/replenishment/internal-orders/#defining-target-mos-maximum-mos">Internal Orders</a>.</td>
        </tr>
        <tr>
            <td>Inbound shipment (external) lines must be authorised</td>
            <td>In the <code>Procurement</code> group. When this preference is enabled, lines on inbound shipments from external suppliers (i.e. suppliers who are not also Open mSupply stores) cannot be confirmed and added to your stock until they have been authorised by a user with the appropriate permission.</td>
        </tr>
        <tr>
            <td>Number of months to check for consumption when calculating out of stock products</td>
            <td>Sets how many past months are checked for item usage. If an item was used but is now out of stock, it
                will be flagged as out of stock on the homepage.</td>
        </tr>
        <tr>
            <td>Number of months threshold to show low stock alerts for products</td>
            <td>Flags products as low stock if their months of stock are below the set threshold.</td>
        </tr>
        <tr>
            <td>Number of months threshold to show overstock alerts for products</td>
            <td>Flags products as overstock if their months of stock are above the set threshold.</td>
        </tr>
        <tr>
            <td colspan="2" class="parent">Batches expiring in between days</td>
        </tr>
        <tr>
            <td class="child">First threshold for expiring items (days)</td>
            <td>Days before expiry to start flagging as "expiring soon." Used in the <code>Expiring Stock</code> widget.
                Note that the widget isn't displayed if both of these threshold settings are unconfigured.</td>
        </tr>
        <tr>
            <td class="child">Second threshold for expiring items (days)</td>
            <td>Days before expiry to stop flagging as "expiring soon." Used in Expiring Stock widget.</td>
        </tr>
        <tr>
            <td>Custom colour of page footer</td>
            <td>The colour of the page footer can be changed to a store-specific value</td>
        </tr>
        <tr>
            <td colspan="2" class="parent">Warn users when creating internal order if there is no recent stocktake</td>
        </tr>
        <tr>
            <td class="child">Enable</td>
            <td>Enable this feature</td>
        </tr>
        <tr>
            <td class="child">Max age</td>
            <td>Days since the last stocktake with the required minimum items has been taken</td>
        </tr>
        <tr>
            <td class="child">Min items</td>
            <td>A minimum number of items that the stocktake must contain to be considered - you may wish to ignore
                stocktakes which only have one or two items in them, for example. </td>
            </tr,>
        <tr>
            <td>Invoice status options</td>
            <td>Configure which invoice statuses are available for Outbound shipments / supplier returns, and inbound
                shipments / customer return.</td>
        </tr>
    </tbody>
</table>
When selecting a store custom colour, you can enter a HEX colour value directly or use the colour picker:

![Colour picker](images/store_colour_picker.png)

<div class='note'>
Most store preferences are still managed through the Legacy mSupply central server (see the <a href="/docs/settings/configuration/#store-preferences">list of preferences</a>). Only new store preferences for Open mSupply are configured on Open mSupply central server for now. All store preferences will be migrated to Open mSupply in a future version.
</div>

## Store Properties

To edit the properties of a store in the list, click on it. This will open the store editor on its `Properties` tab. If no store properties have been set up for your installation, the tab shows `No properties defined`.

![Facility Properties tab showing no properties defined](images/facilities-no-properties-defined.png)

From this window, you can edit the store properties. The store's GPS location is shown at the top right: click `Update live location` to record the current location of your device.

![Edit facility](images/edit_properties.png)

- Click `Save` to save your changes and close the window
- Click `Save & next` to save your changes and start editing the next store in the list
- Click `Cancel` at any time to revert your changes and close the window

### Editing your store properties

Any store can view and edit their own properties. Click your store name in the app footer to open the `Select a store` window, then click `Edit this store` at the top of the window:

![Footer: store edit](images/footer_store_edit.png)

This opens the store editor for your store, where you can edit its properties.

<div class='note'>
Some properties can be disabled here. This means they are only editable on the Open mSupply Central Server.
</div>

![Edit own store](images/edit_remote_store.png)

Once you are happy with your changes, click `Save` to save and close the window.

Click `Cancel` at any time to revert your changes and close the window.

## Permissions & Restrictions

Stores are only visible on the [Open mSupply Central Server](/docs/getting-started/central-server).

To Edit stores centrally you need the `Can modify central data` permission, enabled in the [omSupply Permissions Tab](https://docs.msupply.org.nz/admin:managing_users?s[]=permission#open_msupply_permissions_tab) on your Central Store.

![Can Modify Central Data Permission](images/can_modify_central.png)
