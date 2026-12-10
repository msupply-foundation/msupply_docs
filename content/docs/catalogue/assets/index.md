+++
title = "Assets"
description = "Viewing assets."
date = 2022-03-19T18:20:00+00:00
updated = 2026-12-08T00:00:00+00:00
draft = false
weight = 52
sort_by = "weight"
template = "docs/page.html"

[extra]
lead = "Managing your catalogue of asset items"
toc = true
top = false
+++

Assets in Open mSupply is a digital register to manage the creation and maintenance of assets.

The asset catalogue provides a list of base asset items, and is pre-populated from the [WHO PQS Catalogue](https://apps.who.int/immunization_standards/vaccine_quality/pqs_catalogue/) (sections E003 & E004). You can then create an asset based on the items in this catalogue using the [Equipment](/docs/coldchain/equipment/) section. Doing so will give you base information, such as the manufacturer & model of an asset without having to enter that manually.
From the **Assets** menu, you can view all of the items in the asset catalogue.

### Viewing Asset List

In the navigation panel, tap on `Catalogue` > `Assets` to show the asset list

![Assets nav](images-en/assets.png)

Here you can see all the items in the asset catalogue.

The asset list is divided into 7 columns:

| Column            | Description                                                                                               |
| :---------------- | :-------------------------------------------------------------------------------------------------------- |
| **Sub catalogue** | The catalogue this asset belongs to                                                                       |
| **Code**          | The code of the catalogue item which this asset belongs to                                                |
| **Type**          | The type of asset                                                                                         |
| **Manufacturer**  | The manufacturer of your asset                                                                            |
| **Model**         | The model number of the asset                                                                             |
| **Class**         | The class of the asset. ie: `Cold chain equipment`                                                        |
| **Category**      | The subcategory of the asset e.g. section E003 in the PQS catalogue which is `Refrigerators and freezers` |

![Assets page](images-en/assets_page.png)

The list can display a fixed number of assets per page. The total number of assets is shown as `N rows` at the top right of the list.

If you have more assets than the current limit, you can navigate to the other pages by tapping on the page number or using the right or left arrows (bottom right corner). The page numbers only appear when there is more than one page.

![Page](../../images/list_pagenumbers.png)

You can also select a different number of rows to show per page from the table settings (the gear icon at the top right of the list).

![Rows per page](../../images/rows-per-page-select.png)

#### Filter Assets

To add a filter, click `Add filter` and choose Category, Type, Code, Manufacturer, Model or Sub catalogue. Multiple filters can be combined.

![Asset filter](images-en/assets_filter.png)

### Importing And Exporting

Importing and deleting of asset catalogue items can only be done on the [Open mSupply Central Server](/docs/getting-started/central-server).

#### Import

Assets can be imported from a comma-separated-file (csv) file using the `Import` button.

![Import assets](images-en/assets_import.png)

This will open an import window. Its footer has `Cancel`, `Export` and `Import` buttons.

![Import assets modal](images-en/assets_import_modal.png)

An example template (in csv format) is available for download here:

![Download template](images-en/asset_import_template.png)

Data will need to be converted into the format of the csv template provided in order for Open mSupply to be able to process and upload this data.

A csv file can be uploaded once it has been created in the example format.

#### Export

A list of assets can be exported as a csv file using the `Export CSV` button.

![Assets nav](images-en/asset_export_button.png)

#### Delete

On the Open mSupply Central Server, there is the option to select and delete asset catalogue items. When you select asset rows, a footer shows the number selected, a `Delete` button and `Clear selection`:

![Assets delete](images-en/delete-assets.png)

### Managing status log reasons

<div class="note">Status log reasons are managed from the <a href="/docs/getting-started/central-server">Open mSupply central server</a>.</div>

When users add a new status log against a particular asset, more detail can be provided with a reason associated with the new status. For example, an asset which has been labelled `Not Functioning` could be assigned a reason of `power supply broken`. These reasons are customisable, and associated with a particular status.

Reasons can be managed on a new page accessible from the `Manage asset log reasons` button.

![Assets nav](images-en/manage_reasons_button.png)

#### Managing log reasons

![Log Reasons page](images-en/manage_log_reasons.png)

The page lists each reason with its status and whether comments are required. On this page you can:

- Create new log reasons through the `Create log reason` button
  ![New reason button](images-en/reasons_create_button.png)

This opens a window where you enter the **Reason**, choose the **Status** it applies to (`Functioning` by default) and tick **Comments required** if users must add a comment when they use the reason. Click `Save` to create it.
![New reason modal](images-en/reasons_create_modal.png)

- Select reasons to delete them. When you select a reason, a footer shows the number selected, a `Delete` button and `Clear selection`
  ![Delete reason button](images-en/delete-asset-log-reasons.png)

- Filter existing reasons by status: click `Add filter` > `Status` and choose a status
  ![Filter reasons](images-en/reasons_filter.png)
