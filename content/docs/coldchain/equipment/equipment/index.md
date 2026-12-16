+++
title = "Equipment"
description = "Management of cold chain equipment"
date = 2023-11-08T15:20:00+00:00
updated = 2026-12-08
draft = false
weight = 10
sort_by = "weight"
template = "docs/page.html"

[extra]
toc = true
top = false
+++

The cold chain equipment inventory module (CCEI) is a digital registry and inventory for the management of cold chain assets such as fridges, freezers and remote temperature monitoring devices. It allows health departments to track their cold chain assets including their location and functional status.

There are three main ways for users to interact with asset management in Open mSupply

- For managers:
  - Log on to the Open mSupply central server for an overview of assets in all facilities, to add and edit assets
  - Use the mSupply Dashboard to view customised data about assets
- For users at a facility
  - Log on to Open mSupply in their facility to update asset status (and occasionally add an asset, but usually this will be done by central managers)

From `Cold chain` > `Equipment`, all assets available in the current store can be viewed.

<!--
TODO: Add link to central server docs when they are created
-->

On the Open mSupply central server, cold chain assets from **all** stores are visible from `Manage` > `Equipment`, which adds a `Store` column and filter. `Cold chain` > `Equipment` always shows the current store only.

![goto equipment](images/equipment.png)

Here you can see all cold chain equipment available in your store.

The equipment list is divided into 11 columns:

| Column                | Description                                                                                                       |
| :-------------------- | :---------------------------------------------------------------------------------------------------------------- |
| **Asset number**      | The asset number                                                                                                  |
| **Category**          | The category of asset, for example `Refrigerators and freezers`                                                   |
| **Type**              | The type of asset                                                                                                 |
| **Manufacturer**      | The manufacturer of your asset                                                                                    |
| **Model**             | The model number of the asset                                                                                     |
| **Functional status** | The functional status of the asset, for example `Functioning`                                                     |
| **Serial number**     | The serial number of the asset                                                                                    |
| **Non-catalogue**     | Designates if the asset was not created from a catalogue item (see [Catalogue > Assets](/docs/catalogue/assets/)) |
| **Installation date** | The date the asset was installed                                                                                  |
| **Replacement due**   | The date the asset is due for replacement                                                                         |
| **Notes**             | Notes entered about the asset                                                                                     |

![Equipment nav](images/equipment_list.png)

#### Paginate Equipment

The list can display a fixed number of assets per page. The total number of assets is shown as `N rows` at the top right of the list.

If you have more assets than the current limit, you can navigate to the other pages by tapping on the page number or using the right or left arrows at the bottom of the page.

You can also select a different number of rows to show per page from the table settings (the gear icon).

#### Filter Equipment

The `Functional status`, `Category`, `Asset number` and `Serial number` filters are shown by default. More filters (`Type`, `Non-catalogue`, `Installation date`, `Replacement due` and `Notes`) can be added with the `Add filter` button. Multiple filters can be combined, and `Clear all` removes them.

![Equipment filters](images/equipment_filter.png)

#### Delete Equipment

Select assets with the checkboxes, then click `Delete` in the footer. You will be asked to confirm. `Clear selection` deselects all assets.

![Delete coldchain equipment](images/delete-coldchain-equipment.png)

### Importing And Exporting

#### Import

Cold chain assets can be imported from a comma-separated-value (csv) file using the `Import` button

![Equipment page showing Import button highlighted](images/equipment_import_button.png)

This will open an import window. Click on `Download a template` to download a csv
template which can be used to import assets.

![Import cold chain equipment dialog showing file upload area with Download a template link](images/equipment_import_modal.png)

Assets are automatically assigned to the logged in store.

This differs when importing assets on the Open mSupply Central Server - an additional field of `Store` will be required to assign assets to their respective stores.

Information will need to be entered in the format provided by the csv template in order for Open mSupply to be able to process and upload this data.

| Column                  | Description                                                                                | Example                    | Mandatory                      |
| :---------------------- | :----------------------------------------------------------------------------------------- | :------------------------- | :----------------------------- |
| **Store**               | The code of the Store to which the asset is to be assigned                                 | CMS                        | \* (Open mSupply Central only) |
| **Asset Number**        | The asset number assigned by the user's organisation                                       | 1                          | \*                             |
| **Catalogue item code** | The [Asset Catalogue code](/docs/catalogue/assets) - i.e. the kind of asset to be imported | E003/002                   | \*                             |
| **Installation date**   | The date that the asset was installed at the Store                                         | 14/01/2024                 |                                |
| **Replacement due**     | The date that the asset is due for replacement                                             | 14/01/2026                 |                                |
| **Warranty start**      | The start date of the asset's warranty                                                     | 14/01/2024                 |                                |
| **Warranty end**        | The end date of the asset's warranty                                                       | 14/01/2025                 |                                |
| **Serial Number**       | The serial number of that particular asset                                                 | 123456789ABC               |                                |
| **Status**              | The asset's [functional status](#status-history). A row with the status `Not Functioning` is not imported: see [Import Errors](#import-errors) | Functional                 |                                |
| **Needs replacement**   | Whether the asset needs replacing                                                          | TRUE                       |                                |
| **Notes**               | General notes about the asset                                                              | Kept in EPI office         |                                |
| **Asset properties**    | Many columns may be also be available here for configured asset properties                 | energy_source: Electricity |                                |

When you are ready, drag and drop the csv file into the window or click on the `Browse files` button to select the file from your computer. Once a file is chosen, the window moves on to the `Review` step, and `Import` creates the assets.

![Import cold chain equipment dialog showing file upload with Browse files button highlighted](images/equipment_import_upload.png)

#### If things go wrong

Sometimes errors occur when importing CCE assets. Here are some common errors you might encounter:

##### Upload Errors

After uploading your CSV file, your data will be validated and displayed to you to review. At this step, if the data in your uploaded file is not valid, you will see the message `Import error on upload. Please fix errors and re-upload` and won't be able to continue to the import step.

![Import cold chain equipment dialog showing import errors with error messages](images/cce_import_error.png)

Common mistakes here are uploading a file type other than CSV, or if you included some duplicate asset numbers in your file. You'll see these errors in the `Error message` column.

You can use the `Export` button at the bottom of the upload window to download a CSV file which includes the error messages, to investigate what went wrong.

Once you have corrected the errors, click `Cancel` and open the import window again to upload the corrected file.

##### Upload Warnings

If certain data is missing or incorrect (such as the installation date and other date columns) you'll see a warning message rather than an error. This is because the asset can still be created without these date fields, but it's recommended to include them.

![Import cold chain equipment dialog showing warnings for assets with installation date issues](images/cce_import_warning.png)

There will be a `Warning` column, which will alert you to which fields are missing or incorrect. You can still proceed with the import with this missing data if you wish.

<div class="note">Sometimes spreadsheet software can reformat dates, into a format we can't process. If your dates are missing on import, check your CSV file and ensure the dates are in DD/MM/YYYY format!</div>

##### Import Errors

The import step is where the new cold chain assets are actually created in the system. If there are any errors at this step, you'll see the message `Some or all assets failed to import`. Rows without errors will still have been imported:

![Import cold chain equipment dialog showing failed import with error messages](images/cce_failed_to_import.png)

This usually happens when you have an asset in your import file which has the same asset number as an existing asset. You'll see the error message in the `Error message` column. Again, you can export a CSV file with the error messages to investigate what went wrong.

A row with the status `Not Functioning` is also not imported at this step. A `Not Functioning` status always needs a reason, and the import file has no column for one. The other rows in the file are still imported.

To add that asset, import it with another status, such as `Functioning`. Then open the asset, click `Update status`, and change the status to `Not Functioning` with a reason.

#### Export

A list of existing assets can be exported as a csv using the `Export CSV` button. The arrow beside the button lets you export to Excel instead.

![Export CSV button, with its arrow for exporting to Excel](images/export.png)

### QR code scanning

A barcode scanner connected to Open mSupply is always listening while the equipment list is open. The scanner status is shown in the toolbar: `Scanner ready`, or `Scanner not connected` if there is no scanner set up.

![Scanner status](images/equipment_scan.png)

If no scanner is connected, head over to the [Barcode Scanners](/docs/settings/devices/#barcode-scanners) section of the `Settings` documentation and configure one before continuing. On an Android device with a camera there is also a `Scan` button, which uses the camera for one scan per press.

Once you have a scanner connected, scan a QR code.
If a match is found when you scan, you'll be taken to the detail page for that cold chain equipment item. If not, you may be offered to create a new asset for that label.

<div class="note">You can print a QR code label for an equipment item. See the <a href="#printing-an-asset-label">Print asset label</a> section for details</div>

### Create new asset

Cold chain assets can be created manually with the `New asset` button.

![New asset button](images/create_asset_button.png)

Clicking this button will open the `New CCE` window.

With this window you can assign:

- the store for the asset (only available from `Manage` > `Equipment` on the Open mSupply central server)
- the asset category
- the asset catalogue item the asset will be based on: this will link information from the catalogue item ( such as manufacturer & model ) to this newly created asset
- the asset number
- notes about the asset

If the asset you are creating is not part of either the `WHO PQS` or `General` catalogue, you can turn off the `Use asset catalogue` switch to create an asset which is not based on a catalogue item.

![Create asset modal](images/create_asset_modal.png)

### Managing cold chain assets

Clicking on a row in the list will show the details of that asset. If your asset is under the `Refrigerators and freezers` category, then you will see extra information such as the energy source and storage volume (capacity of the fridge or freezer catagorised by the temperature of the item).

![Asset detail view](images/asset_detail_view.png)

There are 5 tabs available to manage the asset:

![Detail view tabs](images/asset_detail_view_tabs.png)

#### Summary tab

From the `Summary` tab, you can:

- edit the asset number and serial number
- assign installation, replacement and warranty dates, and mark the asset as needing replacement
- link stock storage `Locations` to the asset, under the `Cold chain` heading
- add notes and the donor, under `Additional info`

<div class="tip">Multiple stock storage Locations can be assigned to one asset</div>

You can also view the current functional status, when it was last updated and the reason.

#### Details

The `Details` tab shows the asset properties, in the `Asset properties` section.

![Equipment detail page showing asset properties including dimensions and temperature monitoring device](images/equipment_detail.png)

#### Status history

The `Status history` tab shows the history of the functional status of the asset, and any [temperature mapping](/docs/coldchain/equipment/temperature-mapping/) entries. Each entry is shown as a card with the user, reason, observations and any documents. Entries can be filtered by date and by event (`All`, `Status change` or `Temperature mapping`).

Available functional statuses are:

- Functioning
- Functioning but needs attention
- Not functioning
- Not installed
- Not in use
- Unserviceable
- Decommissioned

![Asset logs tab](images/status_logs_tab.png)

#### Documents

The `Documents` tab shows documents which have been uploaded for the asset catalogue item the asset belongs to, and the documents uploaded for this asset.

Additional documents can be uploaded for this asset with `Upload documents`. They are listed under `Uploaded documents`, with the date uploaded and size.

![Asset documents tab](images/documents_tab.png)

<!--
TODO: Add link to central server docs when they are created
-->

Documents which are uploaded here will synchronise to the central server, though not as a part of the usual sync process. Files will only be sent when there is no other information to synchronise, which means that adding documents won't cause delays in shipments or stock showing up.

#### Log

The `Log` tab shows the activity log of this asset.

This records all user actions which have been taken for this asset using the Open mSupply system.

### Toolbar

#### Update status

Clicking on the `Update status` button allows the user to submit a new `functional status report` for the CCE.

![Equipment detail page showing Update status button highlighted](images/update_status_button.png)

This will open the functional status report window.

![Update status window showing new functional status, reason and observations fields](images/status_log_modal.png)

Here you can enter:

- A new functional status
- A reason for the new functional status
- Any observations or notes

Additional documents including photos can also be uploaded for this functional status report, in the upload area at the bottom of the same window. Click `OK` to save the report.

![Update status window with the document upload area highlighted](images/status_log_document_upload.png)

These documents can be viewed in the `Status history` tab

![Status history document](images/status_log_document.png)

#### Printing an asset label

To help identify assets, you can print a QR code label for your asset. This can then be scanned (see above) to easily identify an asset in your system.

Simply click the `Print asset label` button and a QR code label will be printed, if you have a label printer configured.

To configure a label printer, refer to the [Label Printing](/docs/settings/devices/#label-printing) section of the settings pages.

The label will show the code and serial number, for example:

![Sample QR](images/sample_qr_label.jpg)
