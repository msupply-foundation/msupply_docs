+++
title = "Configuration"
description = "Configure properties within the system"
date = 2022-05-17
updated = 2026-12-08
draft = false
weight = 1
sort_by = "weight"
template = "docs/page.html"

[extra]
toc = true
top = false
+++

The configuration settings section allows you to configure custom data for the system. It is only available on the [Open mSupply Central Server](/docs/getting-started/central-server).

## Viewing the configuration settings

To view the configuration settings, go to `Settings` in the lower section of the navigation panel:

![Settings: nav](../images/admin_nav.png)

If you are on the Open mSupply Central Server and have the `Access server administration` permission, you will see this list of settings sections, including `Configuration` and `Health Supply Hub`:

![Settings: collapsed](images/settings_collapsed_central.png)

Click on the `Configuration` section to begin.

## Store Configuration

#### Initialise Gaps Module

To operate fully, the [GAPS module](/docs/coldchain/gaps) requires a number of configuration changes and data records to be added to the system. In order to make this process easier, all of the required general configuration steps have been automated for you.

In order to add the GAPS configuration changes, simply click the `Initialise` button next to `Initialise store properties for GAPS`, shown below. The `Initialise store properties for population based forecasting` row works in the same way for the forecasting properties:

![GAPS: uninitialised](images/gaps_unconfigured.png)

Once configured, the button reads `Re-initialise`. It stays enabled, so you can run it again at any time:

![GAPS: initialised](images/gaps_configured.png)

To edit the store properties for the store you are currently logged into, click your store name in the app footer to open the store picker, then click `Edit this store`:

![Store properties edit](/docs/manage/facilities/images/footer_store_edit.png)

This opens a new window, where you can [view and edit your store properties](/docs/manage/facilities/#editing-your-store-properties).

You will see a number of property inputs in this window. If you don't, there may be something wrong with the configuration - please contact support to investigate.

<div class='tip'>
To use the French translations for the GAPS properties, change the site language to French before initialising. You can also re-initialise which allows you to change the language if these properties are already configured.
</div>

<div class='note'>
GAPS configuration is a one way process that cannot be undone! Please be sure you wish to use the GAPS module before initialising.
</div>

#### Supply Level Property

The supply level property can be assigned to a store to identify that store's position within the supply chain hierarchy (e.g. central, regional, facility, etc...).
On this page you are able to define the number and name of the levels which are available.

To configure supply levels, click the edit button:

![Supply Level: Edit button](images/supply_level.png)

This opens a window where you can manage supply levels. Type a name in the box at the bottom and click the add (+) button to add a level. If a supply level is already assigned to a store, it is marked `(in use)` and its delete button is disabled. Click `Save` to save your changes, or `Cancel` to discard them.

![Supply Level: Modal](images/supply_level_configuration.png)

To assign a supply level to a store either:

- Navigate to <a href="/docs/manage/facilities/">Manage > Stores</a> and edit a store
- Click your store name in the app footer and then `Edit this store`, to edit the store you are logged into

Then, select the appropriate supply level from the dropdown:

![Supply Level: Store Properties](images/supply_level_store_properties.png)

Click the `Save` button to save your changes.
If you do not have the Supply level property available, editing the properties (step 1 above) will create the required property. Remember to sync your remote site after editing!

<div class="tip">If you are using the Congo plugin then the selected supply level will be synchronised with the store's category 5 property</div>

## Store preferences

Open mSupply is using some of the mSupply central server [store preferences](https://docs.msupply.org.nz/other_stuff:virtual_stores#preferences_tab).

Here's the list of preferences which are currently in use:

| Preference                                                                      | Used by                                                                                                  |
| ------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| Can manually link requisition to supplier invoice                               | [Inbound shipments](/docs/replenishment/inbound-shipments/)                                              |
| Edit prescribed quantity on prescription                                        | [Dispensing](/docs/dispensary/dispensing/)                                                         |
| Expiring items period                                                           | Used for some [Reports](/docs/getting-started/reports/)                                                  |
| Include requisitions from this store in suppliers' remote authorisation process | Used in [Internal Orders](/docs/replenishment/internal-orders/) if using the remote authorisation module |
| Keep requisition lines with zero requested quantity on finalise                 | [Requisitions](/docs/distribution/requisitions/)                                                         |
| Monthly consumption look back period                                            | Used for some [Reports](/docs/getting-started/reports/)                                                  |
| Months lead time                                                                | Used for some [Reports](/docs/getting-started/reports/)                                                  |
| Open mSupply: Uses program module                                               | If using [Patient Programs](/docs/programs/patient-programs/)                                              |
| Set pack to one for all visible items in this store                             | Will enable the 'pack to one' feature when receiving stock                                               |
| Show extra fields in requisition                                                | Displays additional fields for internal orders and requisitions                                          |
| Stocktake frequency                                                             | Used for some [Reports](/docs/getting-started/reports/)                                                  |
| Store: Able to issue in foreign currency                                        | If using multiple currencies, this setting is used in multiple places                                    |
| Threshold for overstock                                                         | Used for some [Reports](/docs/getting-started/reports/)                                                  |
| Threshold for understock                                                        | Used for some [Reports](/docs/getting-started/reports/)                                                  |
| Use consumption & stock from customers for internal orders                      | [Internal Orders](/docs/replenishment/internal-orders/)                                                  |
| Use remote authorisation for response requisitions                              | If using authorisation for [Requisitions](/docs/distribution/requisitions/)                              |
| mobile: Uses Vaccine Module                                                     | [Cold chain](/docs/coldchain/introduction/#getting-started)                                              |
