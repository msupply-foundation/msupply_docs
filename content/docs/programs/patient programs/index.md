+++
title = "Patient Programs"
description = "Introduction to Patient Programs"
date = 2023-01-27
updated = 2023-01-27
draft = false
weight = 60
sort_by = "weight"
template = "docs/page.html"

[extra]
lead = "View and Manage Patient Programs"
toc = true
top = false
+++

You can manage Patients by programs in Open mSupply. This involves some special settings. Please see [Patients](/docs/dispensary/patients) for more information on how to view and create patients.

To use Patient Programs, ensure that your store is set to `Dispensary` mode (see the [virtual stores](https://docs.msupply.org.nz/other_stuff:virtual_stores#store_type) documentation for how to do this).

You will also need to enable the store preference for `Open mSupply: Uses program module`.
This preference is compatible with Open mSupply `v1.2.0+` and mSupply `v7-07-00-beta9+`.

![Store preference](images/program_pref.png)

You will also need to enable the user permissions shown below on the central server:

<div class="note">This is an example of the permissions required for a user to view and manage program specific features. The permissions required may vary depending on your configurations.</div>

![User permissions](images/program_user_permissions.png)

<div class="note">The Patient Programs module is highly customisable and may look different depending on your configurations. Please contact your administrator for customisations.</div>

### Patients List

When the patient programs module is enabled, the patient list has a `Program enrolments` column, showing the programs that each patient is enrolled in.

![Program Enrolments](images/patient_enrolment_column.png)

#### Viewing a Patient

The patient detail page has these tabs:

1. **Details**: This tab contains the patient details.

The patient details can look different from the standard patient detail page. This view is highly customisable and can be tailored to specific needs. Please contact your administrator if you would like to customise this view. Click `Save` at the bottom of the page to save your changes, or `Close` to return to the patient list.

![Patient detail](images/patient_detail_view.png)

The `Log` tab shows a history of changes made to the patient record. Each row shows the `Date`, `Time`, `User` and `Event`, and the `Details` column shows the old and new values of a changed field.

![Patient History](images/patient_history.png)

2. **Programs**: This tab contains the programs that the patient is enrolled in.

Clicking on a program opens the patient's program enrolment in a window. See [Program Enrolment](/docs/programs/patient-programs/#program) for more information.

This program tab will display 5 columns:

| Column                   | Description                                                          |
| :----------------------- | :------------------------------------------------------------------- |
| **Program**              | The name of the program                                              |
| **Enrolment patient ID** | The patient's program ID                                             |
| **Additional info**      | Displays program specific information. E.g. _LTFU_ lost to follow up |
| **Program status**       | The status of the program                                            |
| **Enrolment date**       | The date the patient was enrolled in the program                     |

![Programs](images/patient_program_tab.png)

3. **Encounters**: This tab contains the encounters that the patient has had.

Clicking on an encounter will take you to the encounter details. See [Encounter](/docs/programs/patient-programs/#encounter) for more information.

This encounters tab will display 5 columns:

| Column              | Description                                                                                                                                       |
| :------------------ | :------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Type**            | The encounter type                                                                                                                                |
| **Program**         | The program the encounter is associated with                                                                                                      |
| **Date**            | The date and time of the encounter appointment                                                                                                    |
| **Status**          | The status of the encounter (see [Encounter](#encounter))                                                                                         |
| **Additional info** | Displays additional information about the encounter. E.g. _Encounter Scheduled_ means that the appointment for this encounter has been scheduled. |

![Encounters](images/patient_encounter_tab.png)

4. **Contact Tracing**: This tab contains the contact tracing information for the patient.

<div class="note">Contact tracing is not yet available in the new Open mSupply web interface, so this tab isn't shown there. See <a href="#contact-tracing">Contact tracing</a> below.</div>

Clicking on a contact will take you to the contact details. See [Contact Tracing](/docs/programs/patient-programs/#contact-tracing) for more information.

This contact tracing tab will display 7 columns:

| Column           | Description                                             |
| :--------------- | :------------------------------------------------------ |
| **Program**      | The name of the program this contact is associated with |
| **Date Created** | The date the contact was created                        |
| **First name**   | First name of the contact                               |
| **Last name**    | Last name of the contact                                |
| **Gender**       | Gender of the contact                                   |
| **Relationship** | The relationship of the contact to the patient          |
| **Age**          | The age of the contact                                  |

![Contact Tracing](images/patient_contact_tracing_tab.png)

5. **Vaccinations**: This tab contains the list of immunisation programs that the patient is enrolled in.

Clicking on an immunisation program will take you to the patient's Vaccination card for that program. See [Vaccination Cards](/docs/programs/patient-programs/#vaccination-cards) for more information.

This Vaccinations tab will display 4 columns:

| Column                   | Description                                      |
| :----------------------- | :----------------------------------------------- |
| **Program**              | The name of the program                          |
| **Enrolment patient ID** | The patient's program ID                         |
| **Program status**       | The status of the program                        |
| **Enrolment date**       | The date the patient was enrolled in the program |

![Vaccinations Tab](images/patient_vaccinations_tab.png)

The patient detail page also has a `Custom fields` tab, the `Log` tab described above and, when insurance providers are set up, an `Insurance` tab. See [Patients](/docs/dispensary/patients) for more information.

### Program

Patients can be enrolled in a program that is relevant to their health condition. A patient can be enrolled in multiple programs.

#### Enrolling a Patient in a Program

To enrol a patient in a program, click the `New program` button in the top right corner of the screen. If the button shows a different action, click the down arrow next to it and select `New program`. The button's main action follows the tab you are on: for example, it is `New encounter` on the `Encounters` tab.

![Add Program](images/add_program_button.png)

An `Enrol in a program` window opens. Select the program you want to enrol the patient in, then click `Enrol`. Programs that the patient is already enrolled in are greyed out and marked `Enrolled`. If you open the window from the `Vaccinations` tab, only immunisation programs are listed.

![Add Program](images/select_program_enrolment.png)

Another window then opens, titled with the program, for you to enter program specific information. Click `Save` to enrol the patient, or `Cancel` to close the window without enrolling them.

<div class="imagetitle">
In this example, we are enrolling the patient in the HIV Care program. The fields depend on the program's enrolment form.
</div>

![Program Enrolment](images/hiv_enrolment_form.png)

### Encounter

An Encounter is a recorded visit of the patient and their treatment under a specific program.

#### Viewing the Encounter List

Go to `Dispensary` > `Encounters` to view the list of encounters.

![Encounter Navigation](images/dispensary_gotoencounters.png)

The list of encounters is divided into 6 columns:

| Column              | Description                                                                                                                                       |
| :------------------ | :------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Type**            | The encounter type                                                                                                                                |
| **Program**         | The program the encounter is associated with                                                                                                      |
| **Date**            | The date and time of the encounter appointment                                                                                                    |
| **Patient**         | The patient the encounter is associated with                                                                                                      |
| **Status**          | The status of the encounter                                                                                                                       |
| **Additional info** | Displays additional information about the encounter. E.g. _Encounter Scheduled_ means that the appointment for this encounter has been scheduled. |

Click `Add filter` to filter the list by the patient's `Last name`, `Program`, `Start date` or `Status`. Clicking on an encounter will take you to the encounter details.

![Encounter List](images/encounter_list.png)

#### Add an Encounter

To add an encounter for the patient, click the `New encounter` button on the top right corner of the screen. If the button shows a different action, click the down arrow next to it and select `New encounter`. `New encounter` is only available once the patient is enrolled in a program.

![Add Encounter](images/add_encounter_button.png)

A `New encounter` window will open for you to select the `Encounter` (this selection will vary depending on what programs the patient is enrolled in), the `Visit date`, the `Clinician` and add `Notes` for this encounter. The visit date defaults to now. Click `Create` to create the encounter.

<div class="imagetitle">In the below example, we are creating an HIV Visit encounter</div>

![Add Encounter](images/add_encounter.png)

If the visit date is now or in the past, you will be redirected to the encounter page. If the visit is later, the encounter is scheduled and you stay on the `Encounters` tab of the patient detail view, where the new encounter is listed.

Every encounter document will look differently, however there are some common features:

- The top of every encounter will contain common encounter details: the `Patient`, the `Program`, the `Visit date` and the `Clinician`. You can change the visit date and the clinician here. The `Medical file` button opens the patient's enrolment in the encounter's program.

The status of the encounter is shown at the end of the page title. Click the status to change it. An encounter can have three statuses:

- **Scheduled**: The encounter has been scheduled but not yet completed. A scheduled encounter whose day has passed shows as **Missed**.
- **Visited**: The encounter has been completed.
- **Cancelled**: The encounter has been cancelled.

![Encounter](images/encounter_header.png)

- The side panel (opened by clicking `More` on the top right corner) contains additional information: the `Additional info` section shows who entered the encounter (`Entered by`) and when (`Entered on`), and the `Previous encounters` section lists the patient's earlier encounters of this type with their status. To delete the encounter, click `Delete` in the `Actions` section at the bottom of the panel.

![Encounter](images/encounter_side_panel.png)

- The footer at the bottom of the page has the save buttons. For a scheduled or missed encounter, click `Save as visited` to save the encounter and mark it as visited. A `Schedule the next visit` window then opens, prefilled with the same encounter type and a suggested date: click `Book` to create the next encounter, or `Not now` to skip. Once you have changed something, a `Save draft` button also appears, which saves the encounter without changing its status. For a visited or cancelled encounter, click `Save`. Click `Close` to leave the encounter.

<div class="imagetitle">In this example, we are viewing an HIV Visit encounter</div>

![Encounter](images/encounter_detail_view.png)

<div class="note">
  Immunisation program encounters also show the patient's Vaccination card for that program, below the encounter form. See <a href='#vaccination-encounters'>Vaccination Encounters</a> for more information.
</div>

### Contact tracing

<div class="note">
  Contact tracing is not yet available in the new Open mSupply web interface: there is no <code>Contact tracing</code> tab, <code>Add contact</code> option or contact screen. In the meantime, you can use contact tracing in the old interface, by clicking <code>Use old interface</code> on the login page. The steps and screenshots in this section show the old interface.
</div>

Contact tracing is the process of identifying people who might have been exposed to a disease through the patient. The contact can then be contacted, registered and enrolled into a matching program if needed.

#### Add a Contact

To add a contact for a patient, click the `Add Contact` button on the top right corner of the screen. Click on the down arrow next to the button and select `Add Contact` if the button does not say `Add Contact`.

![Add Contact](images/add_contact_button.png)

A window will open, inviting you to select the type of contact you want to add. Currently, only HIV Partner Testing is available. Click Ok to proceed.

![Add Contact](images/contact_tracing_modal.png)

#### Edit a Contact

From here you can edit the various sections related to a contact.

![Edit Contact](images/contact_trace.png)

#### Linking a Contact to a Patient

Once a contact has been added to mSupply, they can then be linked to patient who came into contact with them. Do this by clicking the `Link to Patient` button on the top right of the screen.

![Link to Patient](images/link_to_patient_button.png)

This will open a search window where you can search for the patient you want by their first name, last name or patient ID. Once you have found the patient, click on the patient to link them to the contact.

![Link to Patient](images/link_to_patient.png)

If the patient is already linked to the contact, but you want to change the patient because you linked the wrong patient, click the `Unlink Patient` button on the top right of the screen.

![Unlink Patient](images/unlink_patient.png)

### Vaccination Cards

If the patient is enrolled in an immunisation program, you can view their progress through the program by viewing their Vaccination card.

From the `Vaccinations` tab in the patient detail view, select the immunisation program you want to view the Vaccination card for.

![Vaccinations Tab](images/patient_vaccinations_tab.png)

You will be redirected to the patient's Vaccination card for that program. The top of the card shows the patient's `Age`, their `Date of birth` and the number of `Doses given` (for example, _2 of 6_). If any doses are overdue, or can be given today, a notice says how many.

![Vaccination Card](images/vax_card_view.png)

The Vaccination card includes the following columns:

| Column               | Description                                                                                                                 |
| :------------------- | :-------------------------------------------------------------------------------------------------------------------------- |
| **Age**              | The minimum age the patient should be to receive the dose, in weeks or months, or the dose's own age label if it has one    |
| **Dose**             | The name of the dose                                                                                                        |
| **Status**           | The vaccination status (see below)                                                                                          |
| **Suggested date**   | The earliest recommended date to give the dose (based on the patient's age, and the minimum interval since their last dose) |
| **Date given**       | The date of the recorded vaccination                                                                                        |
| **Batch**            | The batch of the vaccine item given to the patient                                                                          |
| **Facility**         | The facility where the vaccination was administered                                                                         |
| **Reason not given** | The reason the vaccination was not given, for a dose recorded as `Not given`                                                |

**Vaccination statuses:**

- **Given**: The patient has received the vaccination
- **Not given**: The patient has not received the vaccination (e.g. refused, no stock available)
- **Due**: The patient is eligible for this dose. If an earlier dose of the course has to be recorded first, the status also shows `After` followed by that dose, for example _After DPT 2_
- **Overdue**: The patient is older than the recommended maximum age for this dose. The status also shows `Past its age window`, and the dose can still be given as a catch-up

A dose that isn't due yet shows `Not yet due` (if the patient's date of birth is recorded).

The Vaccination card in the patient view is read-only: its rows don't open. To view the details of a specific vaccination, open an encounter for the immunisation program and click that dose's row in the card there (see [Vaccination Encounters](#vaccination-encounters)). This will open a new window containing all the vaccination information.

![](images/vaccination_edit.png)

Note that only the most recently recorded dose of a vaccine course can be changed. An earlier recorded dose, like the one above, opens read-only, with only a `Cancel` button. See [Editing Vaccination Records](#editing-vaccination-records) for more information.

#### Vaccination Encounters

Immunisation program encounters show the same Vaccination card as in the patient view above, below the encounter form. However, new doses can also be administered from the card within the encounter.

![Vaccination Card - Encounter](images/encounter_vax_card.png)

#### Adding Vaccination Records

<div class='warning'>
  Patient vaccination records from other facilities may be out of date. Ensure that you have synced recently, and always confirm against the patient's physical vaccination card first. If in doubt, we recommend phoning the other facility to validate given doses.
</div>

To add a new vaccination record, click the row in the encounter's Vaccination card that corresponds to the dose you want to administer. A dose can be opened if it is the first dose of its vaccine course, or if the previous dose in that course has been recorded (as `Given` or `Not given`). Rows for later doses can't be opened.

If the vaccine course allows doses to be skipped, you can also open a later dose. In that case, `Vaccine not given` isn't offered, and when you choose `Vaccine given`, a warning tells you that the earlier doses will be marked as `Not given`.

Clicking the dose row will open a new window where you can enter the details of the vaccination. The window's title shows the vaccine course and the dose (for example, _DPT_ and _DPT 3_), and the line below it shows when the dose is due. For a new dose, the window also reminds you that vaccination records from other stores may not be up to date.

![Vaccination Modal](images/encounter_new_vaccination.png)

Let's step through each section.

- `Vaccine given`/`Vaccine not given`: based on whether you select `Vaccine given` or `Vaccine not given`, more fields will appear.

- `Date`: defaults to today's date, but can be changed to add historic vaccination records as needed. A dose cannot be recorded in the future.

- `Facility`: will be pre-populated with the logged in facility. This can be changed if the vaccination was administered at a different facility. To enter a facility that isn't listed, select `Other` and type the facility's name in the `Enter facility name` field.

![Vaccination Modal - other facility](images/vaccination_other_facility.png)

- `Clinician`: only available if clinicians are configured for your store - will be pre-populated with the clinician for the encounter, if selected. Can be changed if the vaccination was administered by a different clinician. This field is not available for vaccinations recorded at another facility.

- `Vaccine item` and batch: If you select `Vaccine given`, you will be able to select the `Vaccine item` and the batch of the vaccine administered. If the vaccine course has only one item, it is pre-populated. The batches of the item are listed with their `Batch`, `Expiry date` and the number of `Doses` available: click a batch to select it. A batch is only pre-selected when it is the only batch in stock.

![Vaccination - given batch select](images/vaccination_given_batch_select.png)

Note that if you selected another facility, you will not receive the option to select a batch. A stock transaction will not be recorded.

![Vaccination - given other facility](images/vaccination_given_other_facility.png)
If you selected a `Date` in the past, a switch will appear to `Record stock transaction for past vaccination`.

![Vaccination Modal - given historic](images/past_vaccination_switch.png)

The switch is on by default. Leave it on if you want to record a stock transaction for this vaccination (see more below), and select the batch from the list below the item. Switch it off if you don't want to record a stock transaction: the batch list is then hidden.

![Vaccination Modal - given historic with transaction](images/past_vaccination_switch_on.png)

- `Reason`: If you instead select `Vaccine not given`, you will be able to select a reason why the vaccine was not given (`Refused`, `Out of stock` or `No reason`).

![Vaccination Modal - not given reason](images/vaccination_not_given_reason.png)

- `Comment`: an optional comment field is also available for any observations or notes about the vaccination.

When you are happy with your changes, you can click the `Record dose` button to save the vaccination record. If you want to discard your changes, click the `Cancel` button. Before saving, you may be asked to confirm, for example if the date is before the dose's suggested date, or if no batch is selected (in which case no stock transaction is created).

![Vaccination Modal - save](images/save_vaccination.png)

If a vaccine item and batch were selected, the system will automatically create and finalise a [Prescription](/docs/dispensary/dispensing). Prescriptions are created for each vaccination record to track stock usage.

Note that the prescription will always be created for today's date, regardless of the date you selected for the vaccination.

You can view the created prescription by clicking on the dose row again in the encounter's Vaccination card. If a prescription was created, you will see a `View dispensing record` link in the info box at the top of the window.

![Vaccination Modal - view prescription](images/vaccination_view_prescription.png)

#### Editing Vaccination Records

Vaccination records should be entered at the time of vaccination, so there shouldn't be a need to edit them. However, you may need to edit a vaccination if:

- You need to correct a mistake
- A vaccination was originally recorded as `Not given` (e.g. out of stock) but is now being `given`

You can do so by clicking on the row in the encounter's Vaccination card that corresponds to the dose you want to edit, to open the edit window. Only the most recently recorded dose of a vaccine course can be edited: earlier recorded doses open read-only.

![Vaccination Modal - edit](images/edit_vaccination.png)

All fields are editable. The `Save` button appears once you have changed something. Some things to note:

- Changing the date will not change the prescription date
- If you change from `Given` to `Not given`, and a Prescription was previously created from the vaccination, a `Revert existing stock transaction` switch appears. It is off by default.
  - If you switch it on, a [Customer Return](/docs/distribution/customer-returns) will be created for the vaccine item that was previously administered (note that the prescription will continue to exist - finalised prescriptions cannot be deleted)

![Vaccination Modal - revert transaction](images/vaccination_revert_transaction.png)

- If you change the batch, and a Prescription was previously created from the vaccination, an `Update stock transactions` switch appears. It is off by default. If you switch it on:
  - A [Customer Return](/docs/distribution/customer-returns) will be created for the vaccine item that was previously administered
  - A [Prescription](/docs/dispensary/dispensing) will be created for the new vaccine item/batch
  - Note that the previous prescription will continue to exist - finalised prescriptions cannot be deleted

![Vaccination Modal - update transaction](images/vaccination_update_transactions.png)

Note that vaccinations that are marked as `Given` at another store won't be editable to you, except for the `Comment` field. The `Save` button appears once you change the comment, and there is no `View dispensing record` link:

![Vaccination - given other sync facility](images/vaccination_given_other_sync_facility.png)
