+++
title = "Requisitions"
description = "Managing your customers orders."
date = 2022-03-19T18:20:00+00:00
updated = 2026-12-08T00:00:00+00:00
draft = false
weight = 22
sort_by = "weight"
template = "docs/page.html"

[extra]
lead = "Managing your customers' orders"
toc = true
top = false
+++

When a customer orders stock from you, they create an **Internal Order** in their store. This will appear as a **Requisition** in your store.

## Viewing Customers' Requisitions

To know if you have received requisitions from your customers, go to `Distribution` > `Requisitions`

![Requisition nav](images/req_gotoreq2.png)

You should see a list of all requisitions sent by your customers.

From this screen you can:

- View a list of Requisitions
- Export Requisitions to a `.csv` file

![Requisition list](images/req_list.png)

### Requisition list

The list of Requisitions is divided into these columns:

| Column        | Description                                                  |
| :------------ | :----------------------------------------------------------- |
| **Name**      | Name of the Customer                                         |
| **Status**    | Current Status of the requisition                            |
| **#**         | Reference Number of the requisition                          |
| **Created**   | Creation Date of the requisition                             |
| **Shipments** | Number of shipments created from the requisition             |
| **Comment**   | A comment icon, if the requisition has a comment             |

The total number of requisitions is shown as `N rows` at the top right of the list.

<div class="note">If you have program requisitions enabled, you may have additional columns in this table, including Program, Order Type and Period. Emergency orders are indicated with an emergency icon in the Order Type column, making it easy to identify and prioritise urgent requests from your customers.</div>

### Filter Requisitions

You can filter the list of requisitions by name, status, requisition number or whether shipments have been created. This can be useful if you're looking for one particular requisition!

![Requisition filter](images/req_filter.png)

Click `Add filter` and choose the desired filter(s) from the list:

- **Name**: Start typing in the field to filter by customer name
- **Requisition number**: Enter a requisition number to find an exact match
- **Status**: Select one or more statuses
- **Shipment created**: Choose `Yes` to only show requisitions where shipments have been created, or `No` for those without
- **Created**: Choose a date range

To remove all the filters, click `Clear all`.

All the requisitions which match the filters will appear in the list.

### Exporting Requisitions

The list of Requisitions can be exported to a comma separated file (csv). Simply click the `Export CSV` button (on the right, at the top of the page)

![Export CSV button, with its arrow for exporting to Excel](images/export.png)

and the file will be downloaded. The arrow beside the button lets you export to Excel instead. The export function will download all
Requisitions, not just the current page.

### Delete a Requisition

You can delete a requisition from the Requisition list.

1. Select the requisition that you want to delete by checking the box on the
   left end of the list. You can select more than one requisition to be deleted.
   You can even select them all by using the master checkbox in the header.
2. A footer will display at the bottom of the screen when a requisition is selected. It shows the number of requisitions selected, a `Delete` button and `Clear selection`. Click `Delete`.
3. A confirmation window will appear, asking you to confirm the number of
   requisitions to be deleted.
4. Click `OK` to delete the selected requisitions.

<div class="note">
You cannot delete requisitions that have been created from an Internal Order, or have had a shipment created from them.
</div>

![Delete Requesition Actions Footer](images/delete_response_requisition.png)

### Viewing a Requisition

To view the detail of a particular requisition, simply click on it in the list view.
You will then see the detail view of the requisition:

![Requisition Detail](images/requisition-detail.png)

<div class="tip">
When a customer submits an emergency order, it will automatically appear in your Requisitions list flagged as an emergency. You can filter the list by order type to prioritise these urgent requests. Emergency orders typically contain a small number of critical items that need to be fulfilled promptly. See <a href="/docs/programs/requisitions/">Program Requisitions</a> for more details.
</div>

#### Enter a Customer Reference

The customer reference is automatically generated when the customer creates an
Internal Order, but you can also enter a customer reference manually.

#### View or Edit the Requisition Information Panel

The information panel, titled `Details`, allows you to see or edit information about the
Requisition. Open it with the `More` button at the top of the page. It is divided into three sections:

- Additional Info
- Related documents
- Actions

##### Additional Info

In the **Additional Info** section you can:

- See who entered the Requisition (`Entered by`)
- See when the Requisition was created
- View and edit the Requisition colour. To edit the colour, tap on the coloured
  circle and select a colour from the pop-up
- Write or edit a comment

##### Related Documents

In the **Related Documents** section you can see other related transactions for
the Requisition.

If you have created shipments for the Requisition, they will appear in this section
as `Shipment #` and the shipment number, with a link to view the shipment.

##### Actions

**Copy to clipboard**: You can tap on the `Copy to Clipboard` button to copy
the Requisition details to the clipboard.

#### Requisition Detail

![Requisition Detail](images/requisition-detail.png)

| Column        | Description                                                                                                                                                                     |
| :------------ | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Code**      | Code of the item                                                                                                                                                                |
| **Name**      | Name of the item                                                                                                                                                                |
| **Unit**      | The unit of measure for the item                                                                                                                                                |
| **Our stock on hand**  | How much stock is available in this store                                                                                                                              |
| **Their avail. stock** | How much stock is available in the customer's store                                                                                                                    |
| **Requested**          | The quantity requested by customer. If it is above the suggested quantity, the cell says so                                                                            |
| **Suggested**          | The quantity suggested from the customer's stock and consumption                                                                                                       |
| **Units to supply**    | The quantity that will be supplied by this store (quantity can differ from what is being requested)                                                                    |
| **Issued**    | The quantity that has already been issued in `Outbound Shipments`                                                                                                               |
| **Remaining** | The quantity remaining to be supplied to the customer. The calculation is 'Supply - Issued'. This quantity will be re-calculated after an `Outbound Shipment` has been created. |

Depending on the item, the table can also show `Doses per unit` and `Activity` columns. The lines can be searched with the `Code or name` filter above the table.

The tabs at the top of the page are `Details`, `Documents` and `Log`.

#### Supply Requested

To quickly fulfil all quantities requested by the customer, simply click the `Supply requested` button at the top of the page. This will automatically match the supply quantity to the requested quantity for each item.

![Supply Requested button](images/requisition_supply_requested_button.png)

Click the button and you are asked
for confirmation before the adjustment happens:

![Supply Requested Prompt](images/requisition-supply-to-requested.png)

#### Adding items

To add additional items to the requisition that the customer did not request, you may press the `Add item` button to search for and add an item. Its arrow also offers `Add from master list`. Items can't be added to a requisition that was sent from a customer's store.

#### Editing items

Clicking on an item row in the table will open the line details where you will see information about
the item such as your stock on hand, and the requested quantity.

![Requisition line detail](images/requisition-line-edit.png)

Here, you can set how much you wish to supply the customer. The dropdown next to the supply quantity allows you to choose whether you want the display the amounts in units (e.g. "Tablets" in this case) or in packs, based on the item's default pack size.

- Customer AMC/AMD: The "Average Monthly Consumption" of the customer, also known as "Average Monthly Distribution".
- Customer MOS: The "Months of Stock" the customer has. This is "Their avail. stock" divided by "Customer AMC/AMD".
- Customer target stock: the stock the customer is aiming to hold.
- Comment: you may leave a comment on the line, perhaps explaining decisions on why to supply more or less than what the customer requested.

Customer AMC/AMD, Customer MOS and Customer target stock are shown for requisitions sent from a customer's store.

Click `Save` to save the line, or `Save & next` to save it and move to the next line.

##### My store tab

This displays information about your store's stock levels and outstanding orders, alongside your customers' requested quantities.

![Requisition Store Stats](images/response_store_stats.png)

_The first bar:_

- Stock on hand: your stock on hand for this item
- Stock arriving: any incoming stock for this item that has been `Shipped`, but not yet `Delivered`
- Stock on order: the quantity being requested for this item in any `Internal Orders`

_The second bar:_

- Requested: The quantity being requested for this item in this Requisition
- Other requested: The quantity being requested in other pending Requisitions from all customers to your store.

<div class="note">
This message will be displayed if your store currently doesn't have any stock available.
<br>
<br>

![No Available Stock](images/req-no-available-stock-message.png)

</div>

##### Customer tab

![Requisition Customer Stats](images/customer_store_stats.png)

- The customer's _Target quantity_ for this item, in the item's unit. This is calculated as: Target MOS x AMC
- The customer's stock on hand for this item

If the customer's AMC or stock on hand is missing, the target quantity can't be calculated and a message says which value is missing.

For requisitions sent from a customer's store, a `Forecast` section also shows the forecast method, monthly demand and target stock.
- The customer's available storage volume and location type information. If the supply quantity would exceed the customer's available storage capacity, a warning will be displayed to help prevent over-supply.

If you have the global preference [`Display population based forecasting`](/docs/manage/global-preferences/)
enabled, and the customer used the population method for the line, the population based forecasting calculation is shown in the `Forecast` section.

![Population based forecasting](images/population_based_forecasting_display.png)

#### Creating an Outbound Shipment from a Requisition

Once you are happy with the supply quantities, you can create an `Outbound
Shipment` which will supply the items requested by going back to the Requisition
Detail page.

Click on the `Create shipment` button at the bottom right of the page. This will create a shipment, add all of the items which are not fully supplied, and then open that shipment. Before doing so, you are prompted to confirm:

![Create Shipment Prompt](images/requisition-create-shipment.png)

If either the supply quantity has been changed in the requisition or the outbound shipments quantities are changed, there might be some quantities remaining to be supplied. Any new shipments created using the `Create shipment` button will automatically include these remaining quantities (calculated as the supply quantity minus the quantity already included in any linked outbound shipments).

![Remaining Quantity](images/remaining.png)

After creating the shipment, you will see the shipment number, along with a link to view it, in the `Related documents` section of the `Details` panel on the right of the screen.

![Related Documents](images/related-documents.png)

### Manual Requisition

Usually, Requisitions will be sent to you by your Customers. However, if they aren't using mSupply, you can create a Requisition manually.

#### Creating a Manual Requisition

1. Go to `Distribution` > `Requisitions`
2. Press the `New requisition` button at the top right of the page

![New Requisition](images/click_new_requisition.png)

3. The `New requisition` window will appear. On the `General` tab, select the customer for whom you want
   to create the requisition in the `Customer name` field: start typing their
   name to search for them. (If your customers have programs, the window opens on the `Program` tab.)

![Select Customer](images/requisition_customer_modal.png)

4. Once you have selected the customer, you will be taken to the requisition
   detail page where you can add items to the requisition.

<div class="note">
You cannot change the customer name after the requisition has been created. If you have made a mistake in selecting the customer, you will need to delete the requisition and create a new one.
</div>

#### Adding items

Similar to normal requisitions from customers, you can add items to the requisition and then edit them:

![alt text](images/manual-requisition-line-edit.png)

The key difference when entering a manual requisition on behalf of a customer is that you must enter the "Requested" and "Their avail. stock" fields for them. Typically, users of this feature have received a paper requisition form from the customer, which includes this information, either based on the customer’s own stock records or a quick stock take they performed to provide an accurate SOH value.

### Creating an Internal Order from a Requisition

1. If your store has the [Can create Internal Order from a
   Requisition](/docs/manage/facilities/#available-preferences) preference enabled,
   you can create an Internal Order directly from a Requisition by clicking on the
   `Create order` button at the top right of the Requisition list view

![alt text](images/create_order_button.png)

2. The `Suppliers` window opens: choose the supplier to send the Internal Order to in the `Supplier name` field
3. Once selected, the `Create order` window lists the unfulfilled requisitions (i.e. where supply does not
   equal to requested) for you to choose from

![Select requisition to create from](images/select-requisition-for-internal-order-gen.png)

4. Once you click a requisition, the Internal Order is created and you will be taken to the Internal
   Order page. The lines in the order will be pre-filled with the items from the
   requisition, with the quantities set to the `requested - supply` amount.
5. Here you can select the destination store for the Internal Order if your store has the
   [Select destination store for an Internal Order](/docs/manage/facilities/#available-preferences)
   preference enabled. This will default the customer of the supplier's Outbound Shipment to the selected destination store.
