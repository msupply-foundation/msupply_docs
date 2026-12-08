+++
title = "Dispensing"
description = "Dispensing stock to patients."
date = 2022-03-19
updated = 2026-12-08T00:00:00+00:00
draft = false
weight = 3
sort_by = "weight"
template = "docs/page.html"

[extra]
toc = true
top = false
+++

Dispensing records are used to issue medicine to patients. A dispensing record takes stock out of your store and records which patient received it, the clinician, the directions and any payment.

<div class="note">
<b>Naming.</b> Before Open mSupply v3.2 this screen was called <code>Prescriptions</code>, and dispensing records are still referred to as <i>prescriptions</i> throughout this page and in some messages in the app. From v3.2 the <code>Prescriptions</code> entry in the <code>Dispensary</code> menu is a separate screen where prescribers record what a patient should receive <i>before</i> it is dispensed - see <a href="/docs/dispensary/prescriptions/">Prescriptions</a>.
</div>

## Viewing Dispensing Records

To use dispensing, ensure that your store is set to `Dispensary` mode (see the [virtual stores](https://docs.msupply.org.nz/other_stuff:virtual_stores#store_type) documentation for how to do this).

### Open the Dispensing Menu

Choose `Dispensary` > `Dispensing` in the navigation panel.

![Dispensary navigation menu showing the Dispensing option](images/goto_prescriptions.png)

You will be presented with a list of dispensing records (if you don't see any, you are probably just starting!).

From this screen you can:

- View a list of dispensing records
- Create a new dispensing record
- Export the list to a `.csv` file

### Dispensing Record List

1. The list of dispensing records is divided into 6 columns:

| Column             | Description                                                        |
| :----------------- | :----------------------------------------------------------------- |
| **Name**           | Name of the Patient                                                |
| **Status**         | Current Status of the prescription                                 |
| **Number**         | Number of the prescription                                         |
| **Dispensed date** | Date of the prescription (the backdated date if one has been set) |
| **Reference**      | Reference of the prescription                                      |
| **Comment**        | A comment icon, if the prescription has a comment                  |

2. The list can display a fixed number of prescriptions per page. The total number of prescriptions is shown as `N rows` at the top right of the list.

![Row count showing the total number of prescriptions in the list](images/os_list_showing.png)

3. If you have more prescriptions than the current limit, you can navigate to the other pages by tapping on the page number or using the right or left arrows (bottom right corner). The page numbers only appear when there is more than one page.

![Page navigation controls with page numbers and arrows for the prescriptions list](images/os_list_pagenumbers.png)

4. You can also select a different number of rows to show per page from the table settings (the gear icon at the top right of the list).

![Table settings open from the gear icon, showing the rows per page selector](images/rows-per-page-select.png)

### Searching for a prescription

Prescriptions can be filtered by Status, Reference, Invoice Number, Dispensing Date, and Patient Name. The patient name and dispensing date filters are always shown above the list; the others are added with the `Add filter` button.

![Prescription filter panel with options to filter by Status, Reference, Invoice Number, Dispensing Date, and Patient Name](images/prescription_filters.png)

<div class="note">
The invoice number filter requires an exact match so searching for "1" will not return invoices 10, 11, 12 etc.
</div>

### Exporting Prescriptions

The list of Prescriptions can be exported to a comma separated file (csv). Simply click the `Export CSV` button (on the right, at the top of the page) and the file will be downloaded. The arrow beside the button lets you export to Excel instead.

![Export CSV button, with its arrow for exporting to Excel](images/export.png)

The export function will download all Prescriptions, not just the current page. Prescriptions are exported newest first, whatever the sort order in the table, though of course you could easily sort the list in Excel or whatever you open the .csv file with.

### Delete a Prescription

You can delete a prescription from the Prescription list.

1. Select the prescription that you want to delete by checking the box on the left end of the list. You can select more than one prescription to be deleted. You can even select them all using the master checkbox in the list headers.
2. The `Actions` footer will display at the bottom of the screen when a prescription is selected. It will display the number of prescriptions selected and the actions which can be taken. Click `Delete`.
3. Accept the confirmation. The deleted records disappear from the list.

<div class="note">
You can only delete Prescriptions with a status <code>NEW</code> or <code>PICKED</code>. Verified prescriptions can be cancelled, but not deleted. Prescriptions which were generated from a <a href="/docs/dispensary/prescriptions/">prescription</a> cannot be deleted at all - see <a href="#dispensing-a-prescription-request">Dispensing a Prescription Request</a>.
</div>

![Step 1: Selecting a prescription in the list by checking its checkbox](images/prescription_delete_step_1.png)
![Step 2: Actions footer appearing at the bottom with the Delete option highlighted](images/prescription_delete_step_2.png)

## Creating a Dispensing Record

1. Go to `Dispensary` > `Dispensing`

2. Press the `New dispensing record` button, in the top right corner

![New dispensing record button in the top right corner of the dispensing list](images/click_new_prescription.png)

3. The `Create dispensing record` window opens, in which you search for the patient

![Create dispensing record window with patient search field and optional prescription details](images/prescription_new_prescription_name.png)

#### Select a Patient

In the `Create dispensing record` window, search for the patient using any of the `First name`, `Last name`, `Date of birth` or `Patient ID` fields. Matching patients are listed as you type - you do not need to enter the full name or code. Click on the patient to choose them: the dispensing record is created straight away.

To look for patients who were created at another store, click `Search other stores`.

If no match is found, click `Create a new one` (or the `New patient` button at the top of the window) to enter the patient's details.  
![Create a new one link and New patient button appearing when no matching patient is found in the search](images/prescription_new_prescription_no_match.png)

The new patient form is filled in with the names you searched for, and checks whether a patient with that name already exists. Enter the remaining details, then click `Save & dispense` to add the patient and create the dispensing record.

![New patient form prefilled from the search, with a duplicate check and a Save & dispense button](images/prescription_new_prescription_create_patient.png)

<div class="tip">
If you have found a matching patient, but it's not the correct one, click the <b>New patient</b> button at the top of the window
</div>

### Patient

If you’ve selected the wrong patient, click in the `Patient` field. The patient search window opens, showing which patient you are changing from: search for the correct patient and click on them. If no match is found, you can also create a new patient from here.

![Step 1: Typing in the Patient field to search for a different patient](images/prescription_change_patient_step_1.png)
![Step 2: Dropdown list of matching patients to select from](images/prescription_change_patient_step_2.png)
![Step 3: Prescription updated with the newly selected patient name](images/prescription_change_patient_step_3.png)

### Edit the Patient Details

To edit the details of the selected patient, click the pencil icon next to the patient’s name. After making changes, click Save to update the information, or select `View Patient` to open the patient’s file.

![Step 1: Pencil icon next to the patient name for editing patient details](images/prescription_edit_patient_step_1.png)
![Step 2: Patient details edit form with Save and View Patient options](images/prescription_edit_patient_step_2.png)

Insurance details can be viewed in the Insurance tab if you have setup [Insurance Providers](/docs/dispensary/patients/#insurance) in mSupply</a>

#### Clinician

This is an optional field, in the header of the dispensing record, for the clinician who prescribed the medicine. You can search for an existing clinician by code or name. If no match is found, click `Create clinician` to add a new one.

![Clinician search field showing results and a Create clinician option when no match is found](images/clinicians_search_new_prescription.png)

Enter the clinician's details, then click `Save` to save the clinician and add them to the prescription.

![New clinician creation form with fields for clinician details and a Create button](images/clinicians_create_from_new_prescription.png)

### Changing the Clinician

If you’ve selected the wrong clinician, you can change the clinician by typing in the `Clinician` field to search and select the correct one from the dropdown list. If no match is found, you can also create a new clinician from here.

![Step 1: Typing in the Clinician field to search for a different clinician](images/prescription_change_clinician_step_1.png)
![Step 2: Dropdown list of matching clinicians to select from](images/prescription_change_clinician_step_2.png)
![Step 3: Prescription updated with the newly selected clinician](images/prescription_change_clinician_step_3.png)

<div class="note">
Support for Editing clinicians will be available in future versions of Open mSupply
</div>

#### Set other Prescription Fields

Choosing a patient creates the dispensing record straight away. The following fields are optional; they are in the header of the dispensing record, and you can fill them in afterwards:

- **Date**: The dispensing date. This defaults to the current date, but can be changed to a past date if you're entering a backdated prescription.
- **Reference**: This is a free text field that can be used to store a reference number or other information about the prescription.
- **Clinician**: The clinician who prescribed the medicine.
- **Program**: The program that this prescription is associated with. If selected, only items from this program will be available to add to the prescription.

<div class="imagetitle">
If everything went well, you should see the name of your patient in the top left corner and the status should be <code>NEW</code> 
</div>

![Newly created prescription showing patient name in the top left and status set to NEW](images/prescription_created.png)

### View or edit the Prescription Information Panel

The Information Panel allows you to see or edit information about the Prescription. It is divided into the following sections:

- Prescription Details
- Additional Info
- Pricing
- Patient Details
- Actions

More sections will be added as Open mSupply grows.

#### How to open and close the Information Panel?

If you are using a large screen, the information panel will be automatically opened for you. However, on an average sized screen, the information panel will be closed by default.

To open the Information Panel, you can tap on the `More` button, located in the top right corner of the Prescription view.

![More button in the top right corner used to open the prescription Information Panel](images/prescription_infopanel_more.png)

You can close by tapping on the `X Close` button, on the top right corner of the information panel.

![Prescription Information Panel open showing Prescription Details, Additional Info, Pricing, Patient Details, and Actions sections](images/prescription_infopanel_open.png)

#### Information Panel

In the **Additional Info** section, you can:

- See who created the Prescription (name of the user)
- View and edit the Prescription color. To edit the color, tap on the coloured circle and select a color from the pop-up
- Write or edit a comment

In the **Pricing** section, you can:

- See the total selling price of the items listed in the Prescription.
- Any insurance information related to this prescription.

In the **Patient Details** section, you can:

- See the patient's name, code, gender, and Date of Birth
- Select a Diagnosis related to the prescription

In the **Actions** section, you can:

- Delete or Cancel the Prescription
- Copy the Prescription

### Prescription Status Tracking

The status tracking is located at the bottom left corner of the Prescription screen.

The current status is highlighted in orange, passed statuses appear in black and next statuses in grey.

![Prescription status bar showing New and Picked statuses highlighted in blue as passed](images/prescription_statussequence1.png)

![Prescription status bar showing Verified as the next status highlighted in grey](images/prescription_statussequence2.png)

There are 3 status for a Prescription:

| Status       | Description                                                                                                                                  |
| :----------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| **New**      | This is the first status when you create a prescription.                                                                                     |
| **Picked**   | Prescription is picked and is now ready to give to the patient. Goods are still part of your inventory and prescription can still be edited. |
| **Verified** | The patient has received their medicine.                                                                                                     |

If you hover over the status tracking, a `Status history` window appears. You can see the date when a prescription was updated from one status to another.

<div class="imagetitle">
This prescription has been created, picked and verified on 18/08/2023
</div>

![Prescription history popup showing dates when status changed from New to Picked to Verified](images/prescription_statussequence_hover.png)

### Returning to the list and the Confirm button

#### Returning to the list

There is no `Close` button. To return to the Dispensing list, tap on `Dispensing` in the breadcrumb at the top left of the screen, or in the navigation menu.

#### Confirm Button

The `Confirm` button updates the status of the prescription. The status which you can confirm depends on the current status of the prescription and follows the order shown below.

When managing a Prescription, you can only confirm the Picked and Verified statuses. Once you have added an item to a prescription, the status will change to `Picked` automatically.

| Confirm...           | Current Status | Next Status |
| :------------------- | :------------- | :---------- |
| **Confirm Picked**   | New            | Picked      |
| **Confirm Verified** | Picked         | Verified    |

## Adding lines to a Prescription

Tap on the `Add Item` button (top right corner) of the prescription window or press `Alt`+`N` on the keyboard to begin adding items to the prescription.

![Add Item button in the top right corner of the prescription view](images/prescription_add_item_button.png)

The `Add Item` window adds one item at a time. To add another item, tap on `Add Item` again once you have saved the first one.

### Select an Item

In the `Add Item` window, you can look up an item by:

- Reading through the list of available items
- or by typing some or all of the item name
- or by typing some or all of an item code

Once your item is highlighted, tap on the name or press `Enter`.

![Step 1: Add Item window with a search field for looking up items by name or code](images/prescription_additem_step_1.png)
![Step 2: Item list filtered by search term showing matching results](images/prescription_additem_step_2.png)
![Step 3: Item selected and highlighted in the Add Item window ready to confirm](images/prescription_additem_step_3.png)

Once the item is selected, you can see information about the item broken down into different sections

#### Item Section

This shows the item name and code.

![Item section showing the selected item name and code](images/prescription_item_section.png)

#### Quantity Section

This section shows the following:

- the available batches for this item
- the item's unit (eg. _Tablets_)

![Quantity section showing available batches and the item unit type](images/prescription_qty_section.png)

### Issuing stock

In the `Issue` field, you can enter the quantity that you want to issue to your patient.
If you're recording [prescribed quantities](https://docs.msupply.org.nz/other_stuff:virtual_stores#preferences_tab), you can enter the prescribed quantity first, which will automatically populate the `Issue` field for you.
![Prescribed quantity field that auto-populates the Issue field when a quantity is entered](images/prescriptions_prescribed_qty.png)

The system will then automatically allocate the stock for the prescription, with the stock expiring first being preferred.

<div class="note">There is a special case when issuing a vaccine item and the <a href="/docs/manage/facilities/#store-preferences">Sort available batches by VVM status then expiry</a> preference is enabled.<br/><br/>

In this case the stock lines are allocated in numerical order of the VVM status 'Level' property (this is separate to the VVM stage, see the <a href="https://docs.msupply.org.nz/cold_chain_equipment:configure?s[]=vvm&s[]=status#priority_of_vvm_status">documentation</a> for details). If there is more than one line with the same VVM status level, then of those lines the first line to expiry is selected (normal FEFO rules).</div>

#### List of available batches:

This is a list of batch numbers that you have in store for this item:

| Column                | Description                                                                             |
| :-------------------- | :-------------------------------------------------------------------------------------- |
| **Expiry**            | Expiry date of the batch (format: MM/YYYY)                                              |
| **Batch**             | Batch number. It is a designation given to products made in the same manufacturing run. |
| **Pack Size**         | Quantity of units per pack                                                              |
| **In Stock (units)**  | Total number of units in your store                                                     |
| **Available (units)** | Number of units available (not already allocated to other invoices)                     |
| **Units Issued**      | Total quantity of units to be issued                                                    |

![List of available batch numbers showing Expiry, Batch, Pack Size, In Stock, Available, and Units Issued columns](images/prescription_additem_listofbatches.png)

#### Issue a quantity

<div class="imagetitle">
In the below example, we are issuing 1000 units of the item. All 1000 units will be taken from the same batch (first row). The other two batches was not selected because they are expired or on hold.
</div>

![1000 units auto-allocated from a single batch with the first row selected and other batches excluded as expired or on hold](images/prescription_additem_1.png)
![Collapsed view of 1000 units auto-allocated from a single batch](images/prescription_additem_1_collapsed.png)

<div class="imagetitle">
In this other example, we are issuing 11 units. The system selects two batches with different pack sizes. 
</div>

![11 units allocated across two batches with different pack sizes](images/prescription_additem_issueunitstwobatches.png)
![Collapsed view of 11 units allocated across two batches with different pack sizes](images/prescription_additem_issueunitstwobatches_collapsed.png)

#### Warnings

You may see one or more warning messages on this screen:

![Warning message indicating the requested quantity exceeds available stock](images/prescription_warning_cant_allocate_more_than_we_have.png)
This warning tells you that you are trying to issue more units than you have in stock. You will need to reduce the quantity you are trying to issue, or add more stock to the system.

![Warning message indicating the quantity would result in a partial pack being issued](images/prescription_warning_non-whole-packs.png)

This warning tells you that because of the available pack sizes, the quantity you are trying to issue would result in an a partial pack being issued. If do not want to split a pack, you'll need to enter a quantity that is a multiple of the pack size(s) available.

![Warning message indicating some stock is on hold or expired and cannot be auto-allocated](images/prescription_warning_on-hold.png)

This warning tells you that some of your stock is expired and has not been auto allocated. Stock that is on hold is not shown at all when dispensing.

#### Issuing in doses

Vaccine items can be dispensed in doses rather than units, if the [Manage vaccines in doses](/docs/manage/facilities/#store-preferences) store preference is enabled.

The following quantity columns will be displayed instead when issuing a vaccine item:

| Column               | Description                                                                                                                                                                  |
| :------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **VVM Status**       | If the [Manage VVM status for stock](/docs/manage/facilities/#store-preferences) store preference is enabled, a column displaying the VVM status of this stock line is shown |
| **Doses per [unit]** | The number of doses per unit (the label shown for unit will vary, as this comes from the item. An example is `Vial`)                                                         |
| **[Unit]s in stock** | Total number of units (e.g. `Vials`) which are in stock at your store                                                                                                        |
| **Doses Available**  | Total number of doses available in your store                                                                                                                                |
| **Doses Issued**     | Total number of doses to be issued                                                                                                                                           |

![Batch list for a vaccine item showing VVM Status, Doses per unit, Units in stock, Doses Available, and Doses Issued columns](images/prescription_additem_listofbatches_with_doses.png)

### Manual Allocation

Regardless if how the system automatically allocates stock, you can always manually change the quantity at the batch number level directly.
This method also allows you to select expired batches. Batches that are on hold are not listed.

To select or adjust the selected batches, enter or edit the quantity in the `Units Issued` column.

<figure>
<img src="images/prescription_additem_manual_step_1.png">
<img src="images/prescription_additem_manual_step_2.png">
<figcaption align="center"><i>Manual allocation at the batch number level.</i></figcaption>
</figure>

### Directions

This section allows you to enter or select directions for patient use of the current item. These directions will be printed on labels if label printing is in use.
There are 3 ways to enter directions

1. You can select default item directions from the dropdown list [(See mSupply Docs for item directions configuration)](https://docs.msupply.org.nz/items:item_basics:tab_dispensing?#default_directions)

![Dropdown list of default item directions available for selection](images/prescriptions_default_item_directions.png)

2. You can enter a set or abbreviated directions in the text box which will be expanded to the full directions field
   [(See mSupply Docs for abbreviation configuration)](https://docs.msupply.org.nz/dispensing:abbreviations)

When the abbreviation is expanded, the abbreviation box is cleared and the full text is shown in the directions box. Click outside the box (or press `Tab`) to expand it: pressing `Enter` saves the line.

![Abbreviated directions typed in the text box being automatically expanded to full direction text](images/prescriptions_abbr_expansion.png)

3. You can enter or modify the directions in the text box

![Directions text box with manually entered patient use instructions](images/prescription_manual_directions.png)

### Confirm Item, Quantity and other details

When you are happy with the quantity, you can either press on:

- the `Save` button (or press `Alt`+`S` on the keyboard)

- the `Cancel` button (or `Esc` key) if you do not want to add the item to the Prescription any more

## Editing a Prescription Line

To edit a prescription line, tap on it. You will be presented with the `Edit Item` window, which is identical to the `Add Item` window, except that the item is already chosen.

### Edit a Prescription Line

<div class="note">
 <b></b> You can edit a prescription line if the prescription has a status lower than <code>Verified</code>. 
</div>

1. Open the Prescription you want to edit.
2. Tap on the line you want to edit.

<div class="note">
 <b></b> When editing a prescription line, you cannot change the item. You would need to delete the prescription line and create a new one. 
</div>

### Delete a Prescription line

1. Open the Prescription you want to edit
2. Select the line(s) you want to delete by checking the box(es) on the left hand side of the list
3. The `Actions` footer will display at the bottom of the screen when a prescription line is selected. It will display the number of prescription lines selected and the actions which can be taken.
4. Click `Delete`
5. Accept the confirmation. The deleted lines disappear from the list.

<div class="imagetitle">
In the below example, we are deleting <i>item 088882 - Ibuprofen 200mg tablets</i>
</div>

![Step 1: Selecting a prescription line by checking its checkbox to mark it for deletion](images/prescription_delete_lines_step_1.png)
![Step 2: Actions footer appearing at the bottom with the number of lines selected and Delete option](images/prescription_delete_lines_step_2.png)

<div class="tip">
You can delete multiple lines at once. Be sure to review what is selected before performing the Delete action. 
</div>

## Backdating A Prescription

A prescription can be backdated by changing the Date field in the header. This must be done before adding items to the prescription.

![Date field in the prescription header highlighted for editing to backdate the prescription](images/prescription_backdate_highlight.png)

#### Stock Levels

When adding items to a backdated prescription, the available stock will be adjusted to what was available at that date (and hasn't been used since).
The other fields still show the current state of the system.

![Batch list showing stock levels adjusted to what was available on the backdated prescription date](images/prescription_backdate_stock_levels.png)

<div class="tip">
If some stock you are expecting to see doesn't show as available, use the <a href="/docs/inventory/stock-view/#ledger-tab">Ledger</a> in Inventory -> Stock to see when that stock was received.
</div>

#### Changing the date after adding items

If you have already assigned stock to a prescription, and then you change the date of the prescription, you will see this warning:

![Warning shown when changing the prescription date after stock has already been assigned, indicating existing lines will be removed](images/prescription_backdate_delete_lines.png)

The system needs to recalculate the available stock levels based on the new date, so existing lines will be removed and you'll need to add them again. Therefore, it is recommended to set the date before adding items to the prescription!

## Processing a Prescription

### Confirming Prescription picking

Picking refers to the process where individual items are picked from pharmacy.

Once an item has been added to your prescription, the status will automatically change to picked:

- Prescription status is now `PICKED`
- You are now invited to confirm the prescription via the `Confirm Verified` button

At this stage, you are still able to edit invoice lines, to add items or to delete existing lines.

### Verify the Prescription

The last step to prescribe medicine is to verify the prescription.

To verify a prescription, tap on the `Confirm Verified` button.

Once the prescription has been confirmed:

- Prescription status is now `VERIFIED`
- Goods are no longer part of your inventory
- You can no longer edit prescription lines
- You can no longer delete the prescription

## Dispensing a Prescription Request

When a prescriber marks a [prescription](/docs/dispensary/prescriptions/) as `Ready to dispense`, Open mSupply creates a dispensing record for it automatically. It appears in the `Dispensing` list with a status of `NEW`, and is processed in the same way as any other record on this page, with the following differences:

- The **Patient**, **Clinician** and **Diagnosis** are read-only. They were set by the prescriber.
- Each line is already present, with the **Prescribed quantity** and **Directions** filled in but no stock allocated. The prescribed quantity is read-only and is used as the target when you open the line and stock is automatically allocated. You can still adjust which batches are used and the quantity issued.
- The side panel has a `Prescription` link in the `Related documents` section which opens the original prescription (visible only to users who have the Prescription request query permission).
- The record cannot be deleted, even while `NEW`. If it should not be dispensed, verify it and then [cancel](#cancelling-a-prescription) it.

When you confirm the record as `Verified`, the original prescription request is automatically updated to `Dispensed`.

## Printing Labels

Open mSupply has basic label printing that will be improved with more flexibility in the future.

![Example prescription label showing patient name, item, quantity, and directions printed by the label printer](images/prescription_label.jpg)
![Prescription label with abbreviated directions expanded to full text for printing](images/prescription_abbreviation.png)

### Getting started

To begin printing labels, first ensure that you have configured a printer in [Settings](/docs/settings/devices/).

<div class="note">A technical note: at the moment we use the ZPL printing language under the hood, which covers about half the label printer hardware on the market. You'll need to tweak the printer configuration (directly on the device) to get it just right for our label printing. The support for more printers and label formats is coming in future releases of Open mSupply.</div>

### Directions

For each item in the prescription you'll need to define item directions to be printed on the labels. These can be entered manually, with abbreviations or default item directions.

See the [Directions](#directions) section for more information.

### Printing All

When viewing the overall prescription, you'll see that lines that have directions will have a comment bubble icon. Once all the directions are entered on all the lines, this is a good time to print all your labels! Press the `Print all labels` button at the top of the page, or use the keyboard shortcut `Alt` + `L`.

![Prescription detail view showing Print Labels button and comment bubble icons on lines that have directions](images/prescription_page.png)

Note: If you have multiple batches of the same item, only 1 label will be printed with the total number of units across the batches noted in the top line of the label.

### Printing Selected Rows

You can select individual rows in the prescription to print labels for by ticking the column on the left, then pressing `Print selected labels` in the action bar at the bottom of the screen.

![Action bar at the bottom of the prescription showing Print Labels button after selecting individual rows](images/prescription_print_label_row.png)

### Troubleshooting

If something isn't working correctly, [support@msupply.foundation](mailto:support@msupply.foundation) will be happy to help figure out your printer setup.

Here are some common problems that you may be having:

#### My labels are badly cut off on the top/bottom/left/right

This is likely due to incompatible configuration of the label printer. The easiest solution is to use mSupply to print a label with a _good_ configuration as it has some magic that reconfigures the printer based on the printing settings that we don't quite do in Open mSupply!

#### The Clinician details are missing

This is likely due to not having set the Clinician for the prescription.

#### Not all my directions are showing

Unfortunately at this time we only support up to 5 lines of directions per prescription. In the future we'll seek to have some size adjustment to allow more as well as multiple labels printed if there is too much text.

#### The item name has printed over itself

The item names in the system are too long for this label format! Please contact [support@msupply.foundation](mailto:support@msupply.foundation).

## Viewing a Prescription

The prescription detail view shows each item in the prescription, along with the quantity issued and lots of other useful information.

If you do not have enough room on your screen, or simply aren't interested in some of the columns shown, you have the option of hiding which columns are shown in this view.

Click on the columns button which is above the table, on the right. This gives a list of the columns available - click the eye icon next to a column to show or hide it. You can also move and pin columns from this list. The options chosen are stored for the current browser, so next time you view a Prescription, you will see the selected columns only. If you have hidden some columns, the button is highlighted to remind you that there are more columns available.

![Step 1: Show/hide columns button at the top right of the prescription detail table](images/prescription_columns_step_1.png)
![Step 2: Column visibility checklist showing which columns can be shown or hidden](images/prescription_columns_step_2.png)
![Step 3: Prescription table updated to show only the selected columns with the button highlighted blue](images/prescription_columns_step_3.png)

If some columns are hidden, you can click `Show all` to show all of the columns again.

## Cancelling a Prescription

If a prescription has already been verified it can't be deleted, but it can be cancelled.

This is done with the `Cancel dispensing record` button in the side panel.
![Cancel button in the side panel Actions section for cancelling a verified prescription](images/prescriptions_cancel_button.png)

Once a prescription is cancelled, it will still show in the list of prescriptions, but with a status of `Cancelled`, and the row is greyed out.

![Prescription in the list showing a Cancelled status](images/prescription_cancelled.png)

## Payment

1. Once you're finished entering the items for the Prescription, click the `Confirm Verified` button.

   ![Confirm Verified button used to verify a prescription and trigger the payment modal](images/prescription_confirm_verified.png)

2. If [insurance providers](/docs/dispensary/patients/#insurance) are set up and there is a non-zero sell price for the items in the prescription, a new window will appear for you to enter the payment details for the patient's prescription.

   ![Payment modal showing fields for entering payment method and amount for a prescription](images/prescription_payment_modal.png)

3. Click the `OK` button once everything is done.

4. Clicking the `Cancel` button will stop the saving process.

### Insurance

If there are available insurances policies for your patients, you can indicate that the payment was partially covered by insurance.

1. Once you're finished entering the items for the Prescription, click the `Confirm Verified` button.

   ![Confirm Verified button used to trigger the insurance payment flow](images/prescription_confirm_verified.png)

2. Click the dropdown for the Insurance Policy and select the insurance to be used.

   ![Insurance policy dropdown in the payment modal for selecting the patient's insurance scheme](images/insurance_select_provider_modal.png)

3. The discount amount and amount paid by the insurance will automatically display after selecting an insurance.

   ![Payment modal showing the discount amount and insurance-covered amount populated after selecting an insurance policy](images/insurance_covered.png)

4. Click the `OK` button once everything is done.

## Shortcuts

There are some useful keyboard shortcuts to speed up your prescription workflow. You can find all available shortcuts in the app at any time, by pressing `Control (Ctrl)`+`K` (or `Command (⌘)`+`K` on Mac).

From the Prescription detail page:

| Action                                                                                     | Shortcut    |
| :----------------------------------------------------------------------------------------- | :---------- |
| Add item                                                                                   | `Alt` + `N` |
| Print labels                                                                               | `Alt` + `S` |
| Update Status (e.g. Confirm Verified - based on selected status next status in the footer) | `Alt` + `V` |

From the Prescription line edit page:

| Action                 | Shortcut    |
| :--------------------- | :---------- |
| Add item               | `Alt` + `N` |
| Save Prescription Line | `Alt` + `S` |
| Close Window           | `Esc`       |
