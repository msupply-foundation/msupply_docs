+++
title = "Reports"
description = "Open mSupply Reports."
date = 2022-03-19T18:20:00+00:00
updated = 2022-03-19T18:20:00+00:00
draft = false
weight = 50
sort_by = "weight"
template = "docs/page.html"

[extra]
toc = true
+++

The reports page gives you an overview of the reports available in Open mSupply.
You can access the reports page by clicking on the `Reports` menu item.
![goto_report](images/goto_report.png)

You will be presented with the reports that you can generate, grouped by area: `Stock & Items`, `Distribution` and `Replenishment`. If your store uses the program module, a `Programs` group with the program reports is also shown. Each report is shown as a card: click a card to open that report. The reports
listed are the standard reports and will already be set up for you. If
you need a custom report, please contact mSupply support at [support@msupply.foundation](mailto:support@msupply.foundation).

![report list](images/report_list_view.png)

If some reports are not shown to your store, the group has a `Show N more` button (for example `Show 2 more`) at the bottom. Click it to see the other reports in that group, and click `Show fewer` to hide them again.

The reports are generated based on preferences which are set up in the mSupply
central server. See [report
preferences](https://docs.msupply.org.nz/other_stuff:virtual_stores?s[]=threshold&s[]=overstock#notification_preferences)
for more information about what these preferences are and how to set them up.

You can view these preferences by clicking on the `More` button. This opens the `Preferences` panel, which shows the `Notification preferences` (the thresholds for overstock and understock, and the expiring item period) and the `Custom` preferences (the stocktake frequency, the monthly consumption look back period and the months lead time). The values are shown for reference only: you can't change them here.

![report preferences](images/report_preferences.png)

<div class="tip">
Some reports display the store logo in their header. See the <a href="https://docs.msupply.org.nz/other_stuff:virtual_stores#logo_tab">mSupply documentation</a> for how to add or update a store logo.
</div>

## Enabling and disabling reports

Administrators can control which reports are available to users by turning them on or off from `Manage` > `Reports` on the Open mSupply central server.

Click a report in the list to open the `Edit report` window. Turn the `Enabled` switch off to disable the report, or on to enable it, then click `Save`. When a report is disabled it no longer appears in the reports list and cannot be generated; enable it again at any time to make it available. This lets you tailor the list to the reports your stores actually use, without permanently removing any report.

In the same window, you can use `Show for store tags` to choose which stores see the report first. With no tags, every store sees the report. Otherwise only stores with one of the tags see it, and other stores find it under the `Show N more` button on the reports page.

<div class="note">
Enabling and disabling reports is an administrator task. Which users can manage reports is controlled by their <a href="/docs/settings/permissions/">permissions</a>.
</div>

## Generating reports

Click on the report you want to generate. For this example, we will generate the
`Stock Status` report.

Click on the `Stock Status` report.
![stock status](images/goto_stock_status.png)

A `Report filters` window opens, where you can edit the filter criteria used by the report. Leave unchanged to display all items for the report.

For the `Stock Status` report, you can filter the report based on the following criteria:

- `Item code`
- `Item name`

If you enter values for both the code and name, the items shown would have to match **both** criteria i.e. entering a code of `01` and a name of `am` would only show items with a code that contains `01` and a name that contains `am`.

You can also choose how the report is sorted, using `Sort by` and `Sort direction` (`Ascending` or `Descending`).

The window also displays which preferences the report is based on (for the `Stock Status` report, the `AMC lookback period`, `Target MOS` and `Reorder threshold MOS`). These are greyed out because you can't change them here.

![](images/report_filter.png)

Click `OK` to generate the report. If you click `Cancel` instead, you return to the reports page. If you find that you would like to narrow
down the report while viewing it, you can click on the `Filters` button (the sliders icon) in the top right corner of the report, which will open up the `Report filters` window again.

![report detail](images/report_detail.png)

Some reports have a `How to read this report?` link above the report. Click it to show an explanation of the report, and click it again to hide it.

### Printing a report

To print a report, click on the `Print` button (the printer icon) in the top right corner of the
report.

![print button](images/print_button.png)

A print window will open showing you what will be printed and allowing
you to select the printer. This can then be printed using your browser by clicking print or
using `control`+`P` (if using windows) or `cmd`+`P` keys on your keyboard (if
using a mac).

### Exporting a report

To export a report to excel, click on the `Export` button (the download icon) in the top right corner of the report.

![export button](images/export_button.png)

The report will be downloaded as an excel file.

### Standard report translations

Standard reports will be translated to the user's language if available when generating the report.

English will be used by default in places where translations in the user's language is unavailable.

## Standard Reports

There are some standard reports included by default in all instances of Open mSupply, with more reports added regularly.

| Area          | Report             | Version | Details                                                                                |
| ------------- | ------------------ | ------: | -------------------------------------------------------------------------------------- |
| Distribution  | Outbound shipments | 2.10.1+ | Filterable by date and customer, this report lists all lines on outbound shipments     |
| Programs      | Pending Encounters |  2.6.0+ | Report on pending encounters by program                                                |
| Replenishment | Inbound shipments  | 2.17.0+ | Filterable by date and supplier, this report lists all lines on inbound shipments      |
| Stock & Items | Expiring Items     |  2.6.0+ | Many filter options for this one, the report lists stock which are expiring            |
| Stock & Items | Item list          | 2.17.1+ | Filter by item code/name, master list, VEN category, out-of-stock, and inactive        |
| Stock & Items | Item usage         |  2.6.3+ | Filter by item and report on detailed usage statistics                                 |
| Stock & Items | Stock detail       |  2.6.3+ | Filter by item and view details of current stock                                       |
| Stock & Items | Stock status       |  2.6.3+ | Filter by item and report on the status of current stock, similar to the detail report |

### Notes

Some specific comments about the above reports:

- **Item list** There's an `inactive` filter option when running this report. This relates to items which have been deleted in mSupply - when items are editable in Open mSupply central server, there'll be an option to specify if an item is active or not.

## Print templates

In addition to reports, there are print templates provided for many items. These, like reports, can be customised for clients who have specific layout or data requirements in their printed pages.

| Area              | Version | Details                    |
| ----------------- | ------: | -------------------------- |
| Inbound shipment  |    2.5+ |                            |
| Internal order    |  2.6.3+ |                            |
| Outbound shipment |    2.5+ | Landscape                  |
| Outbound shipment |    2.5+ | Portrait                   |
| Prescription      |  2.6.0+ | Prescription receipt       |
| Repack            |  2.5.1+ |                            |
| Requisition       |  2.5.1+ |                            |
| Stocktake         |  2.6.3+ | Detail view                |
| Stocktake         |  2.5.1+ | Stocktake variance         |
| Stocktake         |  2.5.1+ | Stocktake with quantity    |
| Stocktake         |  2.5.0+ | Stocktake without quantity |
