+++
title = "Locations"
description = "Manage your storage location"
date = 2023-05-12T18:20:00+00:00
updated = 2026-12-08T18:20:00+00:00
draft = false
weight = 1
sort_by = "weight"
template = "docs/page.html"

[extra]
lead = "View and manage your storage locations"
toc = true
top = false
+++

Keeping track of where stock is in your store is an important part of good warehouse practice. You don't want to have to go hunting through your whole store for stock, wasting time and energy when mSupply can tell you exactly where it is!

Locations in mSupply are the places you store stock.

## Viewing your store's locations

To view the storage locations of your store, go to `Inventory` > `Locations` in the navigation panel:

![Location: nav](images/loc_gotoloc.png)

You will see a list of your storage locations:

![Location: list](images/loc_loclist.png)

For each location, the list shows its code, name, location type, volume, the volume used by the stock in it, and whether it is on hold. The `Export CSV` button exports the list.

## Looking for a specific location

Click `Add filter` to filter the list by location name, code or on hold status.

![Location: filter](images/location_filter.png)

## Creating a new location

To create a new location, click the `New location` button in the top right corner of the screen:

![Location: new location button](images/loc_newlocbutton.png)

A `Create location` window opens:

![Location: create location](images/loc_createloc.png)

1. **Name** (required): Enter the name of the new location
2. **Code** (required): Enter a code for the new location
3. **Location type** (optional): Select the location type. These [location types](https://docs.msupply.org.nz/items:item_locations?s[]=location&s[]=type#location_types) are configured on the mSupply Central Server.
4. **Volume** (optional): Storage volume of the location in m³. `Volume used` shows the total volume of stock currently in the location.
5. **On hold** (checkbox): If you check this box, then goods in this location cannot be selected for issue to customers. Goods can be moved in to, and out, of the location but they cannot be issued from that location.

<div class="tip">
Putting a location on hold can be useful if:
<br><br>
- The stock needs to be kept from being issued until some inspection / approval (e.g. quarantine or under bond)
<br><br>
- The stock is a bulk quantity with the same expiry date as another stock line in another location from which you want stock issued. You can use this feature to force mSupply to always suggest issuing stock of this item from the 'issue' location rather than this 'bulk' location. When you have finished issuing stock from the 'issue' location, and you want to issue the stock that is in the 'bulk' location, you will need to either take the 'bulk' location off hold, move all stock or some of it (split) from the 'bulk' location into another location.
</div>

Click `Save` to create the location, or `Save & next` to create it and start on another one.

## Editing a location

To edit a location, simply click on one in the location list. The same window opens, titled `Edit location`.

## Deleting a location

To delete a location:

1. Select location that you want to delete using the checkbox on the left hand side of the list
2. A footer will display at the bottom of the screen when a location is selected. It shows the number of locations selected, a `Delete` button and a `Clear selection` button. Click `Delete`
3. Confirm the deletion with `OK`

![Delete location](images/delete-location.png)

A location that is in use (it holds stock, or is used on a transaction) can't be deleted. If you select one, you'll see a message saying which location is in use.

## Assigning locations to stock

Stock can be assigned to a location when receiving or adjusting stock (i.e. during an Inbound Shipment, or during a Stocktake).

When doing so, you'll be able to filter the locations based on available volume, so you can easily find a location that has enough space for your stock:

![Location picker](images/location_picker.png)

Each location in the list shows how much of its volume is already used. You can filter the list of locations displayed by typing into the `Location` field; this will filter the locations by name and/or code.
The three tabs across the top of the list allow you to easily filter by volume:

| Tab         | Action                                                                                  |
| ----------- | --------------------------------------------------------------------------------------- |
| `All`       | Shows all locations                                                                     |
| `Empty`     | Will only show locations which have no stock in them                                    |
| `Available` | Shows locations which have enough capacity to store the stock line, and are not on hold |

To remove the location from the stock, click the `x` in the `Location` field.

<div class="note">The calculation of the available space requires the correct volume of the location to be specified and that all of the stock in that location has a <a href="/docs/inventory/stock-view/#volume-per-pack">volume recorded</a></div>

Also note that items can have a [restricted location type](https://docs.msupply.org.nz/items:item_basics:tab_storage?s[]=restricted&s[]=location&s[]=type#restricted_to) configured. When selecting a location for these items, only locations with the same type will be shown in the picker.
