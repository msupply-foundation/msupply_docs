+++
title = "External Inbound Shipments"
description = "Receiving stock from external suppliers via Purchase Orders."
date = 2026-04-10
updated = 2026-04-10
draft = false
weight = 44
sort_by = "weight"
template = "docs/page.html"

[extra]
toc = true
top = false
+++

External Inbound Shipments are used to receive stock from external suppliers. Typically these will be based on a [Purchase Order](/docs/replenishment/purchase-orders/), however you can create a manual _Inbound Shipment_ requesting stock from an external supplier in the same way that you would when requesting from an internal supplier. For details of external inbound shipments which are not linked to a purchase order, see the <a href="/docs/replenishment/inbound-shipments">Inbound shipments</a> page.

When an External Inbound Shipment is linked to a Purchase Order it provides additional features for tracking deliveries, managing foreign currencies, and optionally authorising individual lines before receiving goods.

## Viewing External Inbound Shipments

External Inbound Shipments appear alongside regular Inbound Shipments in the Inbound Shipment list.

### Identifying External Inbound Shipments

In the _Inbound Shipment_ list, you can distinguish _External Inbound Shipments_ from other types by the icon shown next to the supplier name:

- A **truck icon** indicates an External Inbound Shipment (from a Purchase Order or external supplier)
- A **home icon** indicates an internal shipment (from another store in your mSupply system)

## Creating a new External Inbound Shipment

To create an External Inbound Shipment, you need an existing Purchase Order in `Sent` status.

1. Go to `Replenishment` > `Inbound Shipment`
2. Click the dropdown arrow next to the `New shipment` button
3. Select `New external shipment`

![New External Shipment button](images/eis_new_external_button.png)

### Select a Purchase Order

A `Link a sent purchase order` window will appear showing all Purchase Orders with a `Sent` status. You can narrow the list with the `Supplier`, `PO number` and `Sent date` filters. The list displays:

| Column        | Description                                                         |
| :------------ | :------------------------------------------------------------------ |
| **Supplier**  | Name of the supplier                                                |
| **PO number** | Purchase Order number                                               |
| **Sent**      | Date the Purchase Order was sent                                    |
| **Reference** | Your reference for the Purchase Order                               |
| Comment icon  | Shown if the Purchase Order has a comment; hover over it to read it |

Click a Purchase Order in the list to select it. You then have two options:

- **Add with all lines from PO**: Creates the External Inbound Shipment and automatically populates it with all lines from the Purchase Order. This is the recommended option in most cases.
- **Link without lines**: Creates an empty External Inbound Shipment linked to the Purchase Order. You can then add lines manually.

The shipment's supplier is taken from the Purchase Order.

Once created, the shipment will open in the detail view with the supplier name shown in the top left corner and a status of `New`.

<div class="note">
You need the <code>Add/edit goods received</code> permission to create External Inbound Shipments.
</div>

## External Inbound Shipment Detail View

The detail view for an External Inbound Shipment has three additional tabs compared to a manual Inbound Shipment (`Financial`, `Costs` and `Delivery status`). The tabs are:

- **Details**: The main shipment line view
- **Financial**: Line-by-line pricing information
- **Costs**: Exchange rate, charges and cost totals
- **Delivery status**: Delivery tracking against the Purchase Order
- **Service charges**: Other charges on the shipment, such as freight (also on manual Inbound Shipments)
- **Documents**: Upload and manage related documents
- **Custom fields**: Any custom fields set up for shipments
- **Log**: View the history of changes

### Details Tab

The Details tab shows the shipment lines. A **PO line number** column shows which Purchase Order line each shipment line corresponds to.

The columns shown include:

| Column                 | Description                                             |
| :--------------------- | :------------------------------------------------------ |
| **Code**               | Item code                                               |
| **Name**               | Item name                                               |
| **PO line number**     | The line number from the linked Purchase Order          |
| **Batch**              | Batch number                                            |
| **Expiry**             | Expiry date of the batch                                |
| **Location**           | Storage location                                        |
| **Unit**               | Unit of measure                                         |
| **Received pack size** | Number of units per pack                                |
| **Packs received**     | Number of packs received                                |
| **Packs shipped**      | Number of packs sent by the supplier                    |
| **Difference**         | Difference between packs shipped and packs received     |
| **Auth status**        | Line authorisation status (if authorisation is enabled) |
| **Total**              | Total units received                                    |

Other columns, such as VVM status, doses, donor and manufacturer, appear depending on your store preferences.

<div class="tip">
You can show or hide columns using the column options at the top right of the table.
</div>

### Financial Tab

The Financial tab provides a detailed view of pricing for each line on the shipment. This tab is only available for External Inbound Shipments.

Rows are sorted by PO line number. The column headings show the currency in brackets, for example `PO price per pack (AUD)`. The columns include:

| Column                       | Description                                                             |
| :--------------------------- | :---------------------------------------------------------------------- |
| **Name**                     | Name of the item                                                        |
| **PO line number**           | Purchase Order line number                                              |
| **Packs received**           | Number of packs                                                         |
| **Received pack size**       | Units per pack                                                          |
| **Unit**                     | Unit of measure                                                         |
| **PO price before discount** | Price per pack on the Purchase Order, before any discount (PO currency) |
| **Discount**                 | Discount percentage on the Purchase Order line                          |
| **PO price per pack**        | Price per pack after the discount (PO currency)                         |
| **Pack cost price**          | Cost price in local currency (shown if the PO is in a foreign currency) |
| **Pack sell price**          | Sell price per pack in local currency                                   |
| **Line total (PO currency)** | Total value for the line (shown if the PO is in a foreign currency)     |
| **Line total (local)**       | Total value for the line in local currency                              |

The line total columns show a total for the shipment at the bottom.

### Costs Tab

The Costs tab allows you to manage the exchange rate and additional charges for the shipment.

| Field                              | Description                                                                                              |
| :--------------------------------- | :------------------------------------------------------------------------------------------------------- |
| **PO currency**                    | The currency of the linked Purchase Order (read-only)                                                    |
| **Currency rate**                  | The number of local currency units per one PO currency unit. For example, a rate of 1.6 means 1 USD = 1.6 NZD |
| **Charges in PO currency (A)**     | Additional charges (e.g. freight) in the Purchase Order currency                                         |
| **Charges (A) converted to local** | Charges (A) in your local currency (read-only)                                                           |
| **Charges (B) in local currency**  | Additional charges in your local currency                                                                |

The `Totals` section shows the total value of the goods in the PO currency and in local currency, the total charges (A+B) and the `Cost adjustment` percentage applied across lines.

<div class="note">
The currency rate can only be edited if the PO currency differs from your home currency (otherwise it is 1), and only while the shipment is <code>New</code>, <code>Delivered</code> or <code>Received</code>. Changes are saved when you leave the field.
</div>

A service charge carried over from the Purchase Order, such as freight, keeps the order's amount in the PO currency. When you change the currency rate, its local amount becomes the order's amount at the new rate, replacing any amount you edited on the shipment. Changing only the charges keeps an edited amount. If you change the shipment to another currency, the service charge keeps its local amount.

### Delivery status Tab

The Delivery status tab provides an overview of how much of each item on the Purchase Order has been delivered, both by this shipment and any previous deliveries. This helps you track outstanding quantities.

All quantities are in units.

| Column                  | Description                                  |
| :---------------------- | :------------------------------------------- |
| **Code**                | Item code                                    |
| **Name**                | Name of the item                             |
| **Previous Deliveries** | Quantity delivered in previous shipments     |
| **This Delivery**       | Quantity on this shipment                    |
| **In Transit**          | Quantity currently in transit                |
| **Remaining**           | Quantity still to be delivered               |
| **PO Quantity**         | Total quantity ordered on the Purchase Order |

<div class="tip">
The values shown in the Delivery status tab change based on the shipment status. For example, once the shipment is marked as Delivered, the quantities move from "In Transit" to "This Delivery".
</div>

### Information Panel

Like manual Inbound Shipments, you can open the Information Panel by clicking the `More` button in the top right corner. See [the Information Panel](/docs/replenishment/inbound-shipments/inbound-shipments/#view-or-edit-the-inbound-shipment-information-panel) on the Inbound Shipments page. The `Related documents` section links to the associated Purchase Order.

## External Inbound Shipment Status Sequence

The status sequence for External Inbound Shipments is:

| Status        | Description                                                           | Editable |
| :------------ | :-------------------------------------------------------------------- | :------: |
| **New**       | Initial status when the shipment is created                           |   Yes    |
| **Shipped**   | Goods have been shipped and are in transit                            |   Yes    |
| **Delivered** | You have confirmed that the goods have arrived at your facility       |   Yes    |
| **Received**  | Goods have been inspected and accepted into your inventory            |   Yes    |
| **Verified**  | Final verification is complete. The shipment can no longer be edited. |    No    |

<div class="note">
You can skip statuses if needed. For example, you can go directly from <code>New</code> to <code>Delivered</code> if the goods arrive before you have a chance to record the shipment as shipped.
</div>

### Status Transitions

The `Confirm` split button at the bottom right of the screen allows you to advance the shipment to the next status. Use the dropdown arrow to skip to a later status.

| Confirm...            | Current Status | Next Status |
| :-------------------- | :------------- | :---------- |
| **Confirm Shipped**   | New            | Shipped     |
| **Confirm Delivered** | Shipped        | Delivered   |
| **Confirm Received**  | Delivered      | Received    |
| **Confirm Verified**  | Received       | Verified    |

<div class="note">
Confirming <b>Verified</b> requires the <code>Finalise goods received</code> permission.
</div>

### Hold Checkbox

Located at the bottom left corner of the screen, the `Hold` checkbox prevents the shipment from being updated to the next status while checked.

## Adding Lines to an External Inbound Shipment

### Auto-populated Lines from a Purchase Order

If you selected **Add with all lines** when creating the shipment, lines will be automatically populated from the Purchase Order. These lines include the item, quantity, and pricing information from the PO.

### Adding Lines Manually

You can also add lines manually by clicking the `Add item` button. The process is the same as for a regular [Inbound Shipment](/docs/replenishment/inbound-shipments/inbound-shipments/#adding-lines-to-an-inbound-shipment), except that instead of searching for an item you choose a line from the `Purchase order` dropdown, which lists only the lines on the linked Purchase Order.

<div class="note">
<code>Add from master list</code> is not available on an External Inbound Shipment linked to a Purchase Order: its lines come from the order.
</div>

### Editing a Line

To edit a line, click on it to open the edit window. You can adjust:

- **Batch** and **Expiry**
- **Pack size** and **Packs received**
- **Pricing** (cost price and sell price per pack) and **Location**, in the `Pricing & additional info` section
- **Auth status** (if line authorisation is enabled, see below)

### Deleting Lines

1. Select lines by checking the box on the left of the list
2. Click `Delete` in the footer bar

<div class="note">
Lines can only be deleted if the shipment status is below <code>Verified</code>.
</div>

### Other Line Actions

When one or more lines are selected, the following actions are available in the footer bar:

| Action                      | Description                                                              |
| :-------------------------- | :----------------------------------------------------------------------- |
| **Delete**                  | Delete the selected lines                                                |
| **Change location**         | Move the selected lines to a storage location                            |
| **Change Campaign/Program** | Associate selected lines with a campaign or program                      |
| **Set quantities to 0**     | Set pack quantities to zero for selected lines                           |
| **Return selected lines**   | Create a supplier return for the selected lines                          |
| **Approve**                 | Set line authorisation status to Passed (if authorisation enabled)       |
| **Reject**                  | Set line authorisation status to Rejected (if authorisation enabled)     |
| **Pending**                 | Set line authorisation status back to Pending (if authorisation enabled) |

## Line Authorisation

External Inbound Shipments support an optional line-level authorisation workflow. When enabled, individual lines must be approved or rejected before the shipment can be received.

### Enabling Line Authorisation

Line authorisation is controlled by the store preference **External inbound shipment lines must be authorised**. This can be enabled in [Manage > Stores](/docs/manage/facilities/#store-preferences).

When this preference is enabled:

- Lines added from a Purchase Order will start with a `Pending` authorisation status
- An **Auth Status** column appears in the line list
- The authorisation status is also editable in the line edit window

### Authorisation Statuses

| Status       | Description                                |
| :----------- | :----------------------------------------- |
| **Pending**  | The line is awaiting review                |
| **Passed**   | The line has been approved and can proceed |
| **Rejected** | The line has been rejected                 |

### Authorising Lines

To change the authorisation status of a line, you can either:

1. **Select lines** in the list and use the **Approve**, **Reject**, or **Pending** buttons in the footer bar
2. **Edit a line** and change the Auth Status dropdown in the line edit window

On a shipment linked to a Purchase Order, the footer buttons are no longer available once the shipment is <code>Received</code> or <code>Verified</code>.

<div class="note">
Changing a line's status to <code>Passed</code> or <code>Rejected</code> requires the <code>Authorise goods received</code> permission. Users without this permission can only see the current status.
</div>

### Impact on Status Transitions

When line authorisation is enabled, the shipment **cannot be confirmed as Received or Verified** while any lines are still in `Pending` status. All lines must be either Passed or Rejected before the shipment can progress.

## Receiving Stock with an External Inbound Shipment

The process for receiving stock follows the same general steps as for a regular Inbound Shipment:

### 1. Confirm Shipped (optional)

If you know the goods have been dispatched, you can confirm the shipment as `Shipped`. This is optional - you can skip directly to Delivered.

### 2. Confirm Delivered

Confirm that the goods have physically arrived at your facility by clicking `Confirm Delivered`.

<div class="note">
Any unallocated lines with a 0 number of packs will automatically be removed when you confirm delivery.
</div>

### 3. Confirm Received

After inspecting the goods, confirm the shipment as `Received`. At this point:

- Items on the shipment are added to your stock on hand
- Items become available for distribution

<div class="note">
If line authorisation is enabled, all lines must be in <code>Passed</code> or <code>Rejected</code> status before you can confirm the shipment as Received.
</div>

### 4. Confirm Verified

Verification is the final step. Check that all information is correct:

- Batch numbers and expiry dates
- Quantities and pack sizes
- Pricing information
- Storage locations

Once verified:

- The shipment status is set to `Verified`
- Shipment lines can no longer be edited
- The shipment cannot be deleted

## Permissions

External Inbound Shipments use a separate set of permissions from regular Inbound Shipments:

| Permission                   | Description                                             |
| :--------------------------- | :------------------------------------------------------ |
| **View goods received**      | View External Inbound Shipments                         |
| **Add/edit goods received**  | Create, edit, and delete External Inbound Shipments     |
| **Authorise goods received** | Approve or reject lines (when authorisation is enabled) |
| **Finalise goods received**  | Confirm the shipment as Verified                        |

These permissions can be configured for each user in the mSupply central server.

## Returning Stock from an External Inbound Shipment

You can return stock received via an External Inbound Shipment by creating a [Supplier Return](/docs/replenishment/supplier-returns/). The process is the same as returning stock from a regular Inbound Shipment:

1. Open the External Inbound Shipment
2. Ensure the status is at least `Delivered`
3. Select the line(s) you want to return
4. Click `Return selected lines` in the footer bar
5. Follow the prompts to specify quantities and reasons

## Upload Documents

The External Inbound Shipment includes a `Documents` tab where you can upload and manage related documents such as delivery notes, transport documents, or temperature records. It works in the same way as for a regular Inbound Shipment: see [Upload Documents](/docs/replenishment/inbound-shipments/inbound-shipments/#upload-documents).
