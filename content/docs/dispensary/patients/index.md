+++
title = "Patients"
description = "Introduction to the Patients"
date = 2023-01-27T00:00:00+00:00
updated = 2026-12-08T00:00:00+00:00
draft = false
weight = 1
sort_by = "weight"
template = "docs/page.html"

[extra]
lead = "View and Manage Patients"
toc = true
top = false
+++

Patients can be added and their information edited from this page.

### Patients

To use patients, ensure that your store is set to `Dispensary` mode (see the [virtual stores](https://docs.msupply.org.nz/other_stuff:virtual_stores#store_type) documentation for how to do this).

### Open the Patient Menu

Click on `Dispensary` > `Patients` in the navigation panel.

![Dispensary navigation menu showing the Patients option](images/dispensary_menu.png)

You will be presented with a list of patients visible to your store.

### Patient List

![Patient list view showing columns for Patient ID, NUIC, Created date, First name, Last name, Gender, Date of Birth, and Deceased status](images/patient_list_view.png)

1. The list of patients is divided into 8 columns:

| Column            | Description                      |
| :---------------- | :------------------------------- |
| **Patient ID**    | The ID of the patient            |
| **NUIC**          | National unique identifier code  |
| **Created**       | The date the patient was created |
| **First name**    | First name                       |
| **Last name**     | Last name                        |
| **Gender**        | Gender                           |
| **Date of Birth** | The patient's date of birth      |
| **Deceased**      | Whether the patient is deceased  |

2. The list can display a fixed number of patients per page. The total number of patients is shown as `N rows` at the top right of the list.

![Row count showing the total number of patients in the list](images/list_showing.png)

3. If you have more patients than the current limit, you can navigate to the other pages by tapping on the page number or using the right or left arrows (bottom right corner). The page numbers only appear when there is more than one page.

![Page navigation controls with page numbers and arrows](images/list_pagenumbers.png)

4. You can also select a different number of rows to show per page from the table settings (the gear icon at the top right of the list).

![Table settings open from the gear icon, showing the rows per page selector](images/rows-per-page-select.png)

### Filter Patients

You can filter the list of patients by using the search bar at the top of the page. This can be useful if you are looking for a specific patient. By default, the search bar will contain the filters for: First name, Last name, and Patient ID.

![Patient filter search bar with fields for First name, Last name, and Patient ID](images/patient_filter.png)

For example, to filter by gender, click on the `Filters`, select `Gender`, and then select which gender you would like to filter by.

### Exporting Patients

The list of Patients can be exported to a comma separated file (csv). Simply click the `Export CSV` button (on the right, at the top of the page) and the file will be downloaded. The arrow beside the button lets you export to Excel instead. The export function will download all Patients, not just the current page.

### Creating a New Patient

Click on the `New patient` button in the top right corner.

A `New patient` window opens to search for the patient first, so that you don't create a duplicate. Enter any of `First name`, `Last name`, `Date of birth` or `Patient ID`, and the patients at your store which match are shown as you type. Clicking on a matching patient will take you to the patient's details page.

If the patient isn't at your store, click `New patient` at the top of the window, or `Create a new one` if nothing matched. The `New patient` form opens with the names you searched for already filled in, and a patient code already generated (click `Generate` for a different one). You must enter the patient's first name and last name. If you do not wish to enter the patient's real name, you can use a pseudonym.

![New patient form with Identifiers, Patient details, Contact and Status sections](images/patient_creation_detail.png)

While you fill in the form, the bottom of the window shows whether there are existing patients with the same name. If there are, click `Review` to see them: you can choose one of them instead, or click `Back to form` to carry on with the new patient.

Click the `Save` button to create the patient.

### Lookup a Patient

Sometimes the record for the patient you are searching for has already been created at another site. When nothing matches at your store, the `New patient` search window also searches the other stores and shows any matches under `At other stores`. If there are matches at your store too, click `Search other stores` to look there as well.

Click on a patient under `At other stores` to add them to your store. Open mSupply fetches the patient's details (you'll see `Getting patient…` while it does) and then opens the patient. The patient is now available for prescribing to, enrolling in a program and for creating encounters. You can update the patient details and have them synchronise back to the store which originally created the patient record.

### Edit a Patient

To edit a patient, click on the patient's name in the list of patients.

If there is more data in your Patient view, it's likely due to Patient Programs being configured. You can find out more in the [Patient Programs](/docs/programs/patient-programs/) documentation.

## Insurance

Insurance policies can be added to a patient. You can edit the insurance information and use it for payments.

<div class="tip">The Insurance tab is only available if you've setup <a href="https://docs.msupply.org.nz/dispensing:patient_insurance#insurance_providers">Insurance Providers in mSupply</a></div>

### Insurance List

Select any patient and click on the `Insurance` tab. Here you can see the list of insurance policies available to a patient.

![Insurance tab showing the list of insurance policies for a patient](images/insurance_list_view.png)

### Adding Insurance to a Patient

1. Click the `Add Insurance` button in the top right corner.

![Add Insurance button in the top right corner of the Insurance tab](images/insurance_add_button.png)

2. A new window will appear for you to enter the insurance details for a patient. Fill out all the fields in the form to enable the save button.

![Empty insurance details modal with form fields to fill in](images/insurance_empty_modal.png)

<div class="note">Policies will be considered expired from the start of the day specified in the <b>Expiry date</b> field</div>

3. If you forget to fill out a section of the form, the system will alert you and the details won't be saved.

![Error alert shown when insurance form is submitted with missing required fields](images/insurance_failed_to_save.png)

### Editing Insurance Information

1. To edit an existing insurance, ensure that you are on the insurance tab of a patient. Click on one of the available insurances.

![Clicking an insurance row in the patient insurance list to open it for editing](images/insurance_row_select.png)

2. A familiar window will appear, allowing you to edit the insurance details of a patient.

![Insurance details modal pre-filled with existing policy information](images/insurance_filled_modal.png)

3. Update the insurance information as needed.

4. Once done with the updates, click the `Save` button. When successful, a confirmation message will appear, and your changes will be reflected immediately.
