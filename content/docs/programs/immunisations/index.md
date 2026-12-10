+++
title = "Immunizations"
description = "Immunization Programs"
date = 2022-05-17T16:20:00+00:00
updated = 2022-05-17T16:20:00+00:00
draft = false
weight = 61
sort_by = "weight"
template = "docs/page.html"

[extra]
toc = true
top = false
+++

## Setup

Base Immunization Programs are configured in the mSupply central server.

For GAPS functionality, you will only need to configure a new Master List, and mark it as an Immunization Program.

On a [standalone Open mSupply Central Server](/docs/getting-started/central-server/), with no legacy mSupply central server, import the master list instead, with `is_program` and `is_immunisation` set to `TRUE`. See [Import and export](/docs/manage/central-data/#programs).

![OG immunisation program](images/og_immunisation_program.png)

For Immunization [Patient Programs](/docs/programs/patient-programs/), contact your administrator to get set up.

Once the base Immunization Program is created, it can be further configured in the [Open mSupply Central Server](/docs/getting-started/central-server). See the <a href="#permissions-restrictions">Permissions & Restrictions</a> section for more details.

## Viewing Immunization Programs

Choose `Programs` > `Immunizations` in the navigation panel.

![goto: immunizations](images/goto_immunizations.png)

You will be presented with a list of Immunization Programs:

![immunizations list](images/immunizations.png)

The list of Immunization Programs is divided into 2 columns:

| Column              | Description                                                      |
| :------------------ | :--------------------------------------------------------------- |
| **Program name**    | The name of the Immunization Program                             |
| **Vaccine courses** | The Vaccine Courses that are a part of that Immunization Program |

To find a program by name, click `Add filter` and choose `Program name`.

## Viewing Immunization Program Details

To view an Immunization Program in more detail, click on it. This will take you to the detail page for that program.

![immunizations: detail](images/immunizations_detail.png)

To go back to the list of Immunization Programs, click `Immunizations` in the breadcrumb at the top of the page.

### Vaccine Courses

The Immunization Program detail view presents you with a list of Vaccine Courses that are a part of the program.

The list of Vaccine Courses is divided into 3 columns:

| Column                 | Description                                           |
| :--------------------- | :---------------------------------------------------- |
| **Name**               | The name of the Vaccine Course                        |
| **Target demographic** | The demographic to receive the Vaccine Course         |
| **Doses**              | The number of doses included in the course            |

### Adding a new Vaccine Course

To add a new Vaccine Course, click the `New vaccine course` button in the top right.

![vaccine course: add button](images/vaccine_course_add_button.png)

This will open the `Create vaccine course` window, where you can enter the details of the new Vaccine Course. The window has two tabs: `Course details` and `Rates per store`.

![vaccine course: create modal](images/vaccine_course_add.png)

On the `Course details` tab, the fields are grouped into sections:

- **Course**: the `Vaccine course name` and the `Vaccine items`. Both are required.
- **Forecasting**: the `Target demographic`, `Coverage rate`, `Wastage rate`, `Average doses per person per year` and `Include in GAPS calculations`. The coverage and wastage rates are required.
- **Dose schedule**: the `Can skip dose` checkbox and the table of doses (see [Doses](#doses) below).

`Average doses per person per year` is the average number of doses a person in the target demographic receives in a year, used to forecast how much to order. Leave it blank to count every dose in the course each year, which suits a group that is new every year, such as births.

#### Per-store rates

By default, coverage and wastage rates apply to a vaccine course across every store that administers it. If your stores have different rates, though, you can override the defaults on a per-store basis.

To get started, click the `Rates per store` tab at the top of the vaccine course window:

![vaccine course: configure per-store button](images/vaccine_course_configure_per_store_button.png)

This shows a table where you can set a wastage and coverage rate for each store. Type in the `Filter by store name` field to find a store. Any store you leave blank will fall back to the global rate defined on the vaccine course itself.

![vaccine course: per-store rates table](images/vaccine_course_configure_per_store_table.png)

The rates are saved with the rest of the vaccine course when you click `Save`.

#### Doses

To add doses to the Vaccine Course, click the `(+) Dose` button. This will add a new row to the `Dose schedule` table, where the details of the dose can be entered, including when the dose can administered.

![vaccine course: dose edit table](images/vaccine_course_dose_edit.png)

The Dose Schedule table is divided into 7 columns:

| Column                  | Description                                                                                                              |
| :---------------------- | :----------------------------------------------------------------------------------------------------------------------- |
| **Dose #**              | The number of the dose in the schedule                                                                                   |
| **Label**               | The label of the dose, to appear in the [Vaccination Card](/docs/programs/patient-programs/#vaccination-cards)              |
| **From age**            | Minimum recommended age to receive the dose (in years and months)                                                        |
| **To age**              | Maximum recommended age to receive the dose (in years and months)                                                        |
| **Custom age label**    | Custom age label to be displayed in the Vaccination Card. If not defined, the default is the `From age` (e.g. `6 years`) |
| **Min interval (days)** | Minimum number of days before the patient should receive the next dose                                                   |
| **Delete**              | Click the trash can icon to delete this dose                                                                             |

<div class="note">
  If custom age labels are used, ensure that label is the same across all doses in the Immunization Program with the same <code>From age</code>. For example, if you want to replace "0 months" with "Birth", all doses across all Vaccine Courses with a <code>From age</code> of 0 months will need the custom age label of "Birth". This ensures correct grouping of doses in the Vaccination Card.
</div>

Once you are happy with the Vaccine Course details, click `Save` to save the new Vaccine Course.

Click `Cancel` at any time to close the window and discard your changes.

<div class="note">When adding items to the <strong>Vaccine items</strong> field - this is providing alternative items to be dispensed. It does not mean that every item selected is dispensed for a dose. e.g. if you have two different manufacturers who supply a particular vaccine - you may want to add both as vaccine items. This will not double the number of doses!</div>

### Editing a Vaccine Course

To view or edit the details of a Vaccine Course, click on the row in the list. This will open the `Edit vaccine course details` window, for you to view or change any details. The `Save` button is available once you have made a change.

![vaccine course: edit modal](images/vaccine_course_detail.png)

#### Skipping doses

For some vaccine courses, every dose matters and the order they're given in is important.

In practice, though, that isn't always possible. For example: if a patient misses their birth dose (bOPV0), they shouldn't have to catch up on it later - they can simply move on to the next dose (bOPV1) at their next visit. To allow this kind of flexibility for a vaccine course, tick the `Can skip dose` checkbox above the `Dose schedule` table.

Here's how dose skipping works:

- When you administer a dose that isn't the next one in the sequence, a warning dialog will appear to confirm your choice
- Any doses you skip over are automatically marked as **Not given**
- As usual, only the most recently recorded dose (whether **Given** or **Not given**) can be edited

### Deleting a Vaccine Course

You can delete Vaccine Course from the list.

Select the Vaccine Course that you wish to delete by checking the box at the left end of the row. You can select more than one Vaccine Course to be deleted at once. You can even select them all using the master checkbox in the table header.

![vaccine courses: select to delete](images/master-checkbox-immunisations.png)

A footer will display at the bottom of the screen when a Vaccine Course is selected. It shows the number of Vaccine Courses selected (for example `3 Selected`), a `Delete` button and a `Clear selection` button. Click `Delete`.

You will be asked to confirm that you wish to delete the selected Vaccine Courses. Press `Cancel` to prevent deleting, or `OK` to confirm.

![vaccine courses: confirm delete](images/vaccine_courses_confirm_delete.png)

The window closes and the list of Vaccine Courses refreshes. A Vaccine Course that is in use cannot be deleted: if any of the selected courses can't be deleted, a `Can't do that!` message tells you so.

## Permissions & Restrictions

Immunization Programs can only be managed on the [Open mSupply Central Server](/docs/getting-started/central-server) and requires the [`mobile: Uses vaccine module`](https://docs.msupply.org.nz/cold_chain_equipment:mobile?s[]=vaccine#enable_the_vaccine_module_for_the_mobile_store) store preference.

![mSupply Store Preference Vaccine Module](images/vaccine_module.png)

To configure Immunization Programs or Vaccine Courses, you need the `Can modify central data` permission enabled in the [Open mSupply Permissions Tab](https://docs.msupply.org.nz/admin:managing_users?s[]=permission#open_msupply_permissions_tab) on your Central Store.

![Can Modify Central Data Permission](images/can_modify_central.png)
