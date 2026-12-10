+++
title = "Suppliers"
description = "Manage your suppliers"
date = 2022-03-19
updated = 2022-03-19
draft = false
weight = 60
sort_by = "weight"
template = "docs/page.html"

[extra]
lead = "View and manage your suppliers"
toc = true
top = false
+++

In mSupply, a supplier is an entity that is sending stock to your store.

<div class="omsupdate">
At the moment, you are only able to view your supplier and their details. In the future, you will be able to create and edit your suppliers (provided you have the authorisation to do so!). 
</div>

## Viewing Suppliers

To view the suppliers of your store, go to `Replenishment` > `Suppliers` in the navigation panel:

![Suppliers Nav](images/sup_gotosup.png)

A list of your store's suppliers appears, showing the `Code` and `Name` of each supplier. Type in the `Search` filter to find a supplier by code or name. The number of suppliers is shown at the top right of the list.

![Suppliers List](images/sup_suplist.png)

## Viewing Suppliers Details

To see the details of one supplier, simply tap on its name. The supplier's page opens, with these tabs: `Details`, `Custom fields`, `Purchase orders`, `Quotes` and `Contacts`. The `Purchase orders` and `Quotes` tabs aren't shown for suppliers that are other stores. The `Quotes` tab is only shown on the central server, to users with permission to view tenders and quotes.

The `Details` tab shows the following information. A dash (–) shows for a field that has no value.

![Supplier Details](images/sup_supdetails.png)

- **Code**: This is the code assigned to this supplier in mSupply
- **Charge code**: Generally the same value as code, however it may be useful when working with your accounting system to have a different code for this supplier
- **Comment**: Comment about this supplier
- **Phone**: Phone number of the supplier
- **HSH code** and **HSH name**: The supplier's HSH code and name, if set
- **Email**: Email address of the supplier
- **Date created**: Date when supplier was created in mSupply
- **Manufacturer**: `Yes` if the supplier is also a manufacturer
- **Donor**: `Yes` if the supplier is also a donor
- **On hold**: If this is `Yes`, you won't be able to create new transactions for this supplier
- **Currency**: The currency the supplier uses
- **Margin** and **Freight factor**: The supplier's trading terms, as set in mSupply
- **Address line 1** and **Address line 2**: Address of the supplier
- **Country**: country of the supplier
- **Website**: Web site of the supplier
