+++
title = "Global Preferences"
description = "Global Preferences Configuration"
date =  2025-05-21
updated = 2026-12-08
draft = false
weight = 3
sort_by = "weight"
template = "docs/page.html"

[extra]
toc = true
top = false
+++

The Global preferences list is available only on the [Open mSupply Central Server](/docs/getting-started/central-server). They are preferences which apply to all Open mSupply sites.

<div class="note">
To edit Global Preferences, including custom translations, your user needs the <b>Can modify central data</b> permission (see <a href="/docs/settings/permissions/">Permissions</a>) and must be logged in to the central server. Without that permission you can view the preferences but not change them.
</div>

## Viewing Global Preferences

To configure Global Preferences, go to the `Global preferences` page under the `Manage` menu:
![goto: global preferences](images/goto_global_preferences.png)

You will be presented with the set of currently available Global Preferences:

![facility list](images/edit_global_preferences.png)

Each change is saved as soon as you make it: there is no `Save` button on this page. The exceptions are `Custom translations` and `Global logo`, which open their own editor with its own `Save` button when you click `Edit`.

Some preferences are in collapsible groups below the other preferences: `Procurement`, `Average monthly consumption`, `Expired stock`, `Backdating` and `Dispensing`. Click a group to open it. You can also type in the `Filter preferences` box at the top of the page to find a preference by name.

## Available Preferences

| Preference Name                                                   | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| :---------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Allow tracking of stock by donor**                              | Adds a donor column to stock management screens. This allows you to track which donor a stock item is from.                                                                                                                                                                                                                                                                                                                                                                           |
| **Gender options**                                                | The gender options available for clinicians and patients. This defines the options shown in gender filters and which can be assigned to clinicians and patients.                                                                                                                                                                                                                                                                                                                      |
| **Show contact tracing**                                          | Enables the [Contact Tracing](/docs/programs/patient-programs/#contact-tracing) feature for Patients                                                                                                                                                                                                                                                                                                                                                                                    |
| **Custom translations**                                           | Configure overrides for terms used throughout the application.                                                                                                                                                                                                                                                                                                                                                                                                                        |
| **Sync records display threshold**                                | The number of sync records that will need to be pending before their count is shown in the sync status in the app footer                                                                                                                                                                                                                                                                                                                                                                           |
| **Authorise purchase orders**                                     | In the `Procurement` group. Whether the purchase order process includes an authorisation step                                                                                                                                                                                                                                                                                                                                                                                         |
| **Prevent transfers from this many months before initialisation** | When migrating older mSupply Desktop & mobile sites to Open mSupply this preference can prevent the generation of hundreds of locked inbound shipments. Open mSupply will not create `Picked` status inbound shipments corresponding to outbound shipments from supplier's stores that were picked this many months before the date the site was initialised. Similarly, it will not make customer requisitions for internal orders finalised this many months before initialisation. |
| **Item margin overrides supplier margin**                         | Give priority to the item margin on the receiving store over the supplier's margin if both are configured when receiving an inbound shipment.                                                                                                                                                                                                                                                                                                                                         |
| **Display population based forecasting**                          | Whether to show the population based forecasting calculation instead of the standard AMC calculation in internal orders and requisitions. This will also show the target stock (population) field in internal orders and requisitions.                                                                                                                                                                                                                                                |
| **Warn when requested quantity exceeds suggested quantity in requisitions** | Marks requisition and internal order lines where the requested quantity is more than the suggested quantity.                                                                                                                                                                                                                                                                                                                                                                  |
| **Transfer stock to internal customers at cost price**            | Outbound shipments to internal customers (other stores on this system) are priced at the supplying store's cost price instead of its sell price.                                                                                                                                                                                                                                                                                                                                      |
| **Enable GAPS**                                                   | Turns on the [GAPS](/docs/coldchain/gaps/) features.                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| **Global logo**                                                   | The logo printed on reports for any store that has no logo of its own. Click `Edit` to upload, replace or remove it.                                                                                                                                                                                                                                                                                                                                                                  |
| **Decimal places to show for numbers**                            | How many decimal places numbers are shown with, from 0 to 10. The default is 2.                                                                                                                                                                                                                                                                                                                                                                                                       |

### Average Monthly Consumption (AMC)

The preferences in the `Average monthly consumption` group allow you to customise the item consumption calculation for your stores.

![amc preferences](images/amc_preferences.png)

The base calculation is: **(Consumption / Lookback months) \* Lookback days / (Lookback days - Days out of stock)**

You can adjust how the calculation works using the following preferences:

| Preference Name                             | Description                                                                                                                                                                                                                                                                                                                                                                     |
| :------------------------------------------ | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Adjust for number of days out of stock:** | Exclude days within the lookback period where the item was out of stock for the full day. The lookback days is adjusted to exclude the number days out for stock if this preference is on. Note: days are counted as out of stock where the item has been in stock before (ie not a new item), and had a balance of zero at the end of the day and the end of the previous day. |
| **Days in a month:**                        | The number of days per month used in the AMC calculation. If no value is provided, the default is used (average days per month = 30.4375).                                                                                                                                                                                                                                      |

[Lookback months](https://docs.msupply.org.nz/other_stuff:virtual_stores#preferences_tab) are configurable per store in mSupply with the `Monthly consumption look back period` preference. The default setting is 3 months.

Lookback days are calculated as `Days in a month * Lookback months`.

<div class="note">
 If you are using any plugins that exclude transfers from the AMC calculation, then your calculation will be (consumption - transfers).
</div>

### Backdating

The `Backdating` group is where to enable and configure the backdating of shipments (inbound and outbound) and inventory adjustments.

![amc preferences](images/backdating_preference.png)

Shipments can be enabled separately to inventory adjustments. You can also define the maximum number of days in the past which can be selected.

### Custom translations

The `Custom translations` preference allows you to override specific terms used in the application. Click `Edit` next to it to open the `Edit custom translations` editor. This is useful for localisation (or even localization!) or to adapt terminology to your specific context.

<div class="note">
Use this feature carefully. It can lead to confusion if terms do not match our documentation, or if they are not consistent across the application.
</div>

#### Translations are per-language

From v2.20, custom translations are stored **separately for each language**. Overriding a term in one language (for example English) no longer affects the same term in any other language (such as French or Spanish), so you can tailor terminology language by language.

The custom translations editor always edits **the language that is currently active in the app**. When you open the editor, a banner shows which language you are editing, for example: _"Editing custom translations for: English. Switch language to edit another language."_

To edit a different language's translations:

1. Close the custom translations editor.
2. Change the app language in `Settings` > `Display settings` (see [Display settings](/docs/settings/display/)).
3. Reopen the editor. It will now edit the newly selected language.

<div class="warning">If you change the app language while the editor is still open, a warning appears and saving is disabled, so that you cannot accidentally overwrite the wrong language's translations. Close and reopen the editor to continue editing the new language.</div>

#### Finding a translation

Most terms are in the `common` namespace, which is selected when the editor opens. Use the `Namespace` selector to edit the terms of another namespace, such as `desktop` or a plugin.

The editor has two search boxes:

- **Add translation** finds a term you have not overridden yet. Type any text you see within the application (the **default** text), or the translation key if you know it.
- **Filter translations** narrows the list of overrides you have already added. It matches the translation key, the **default** text or the **custom** text you have entered, which makes it much easier to find and maintain the overrides you have already set up.

Both searches are case-insensitive and match any part of the text.

![custom translations search](images/custom_translation_search.png)

Select the translation you want to change from the `Add translation` list. It is added to the list of overrides: enter the new text in its `Custom` field:

![custom translations edit](images/custom_translation_edit.png)

Some translations include variables, which will be replaced with the appropriate values when they are used. You can move these variables around within the text, but ensure you keep them intact, so the messages continue to make sense. Variables are enclosed in double curly braces, like this: `{{variable_name}}`.

![custom translations variable](images/custom_translation_variable.png)

For translations that include number-based variables, we also support pluralisation. If you select one of these translations, you will see both `_one` and `_other` translations are added. Make sure you provide the correct text for both cases:

![custom translations pluralisation](images/custom_translation_count.png)

To remove an override, click the delete icon in its `Delete` column. `Delete all` removes every custom translation.

Click `Save` to save your changes and keep the editor open, or `Save and close` to save and close it. `Cancel` closes the editor without saving.

#### Export

You've made a lot of great changes to custom translations and you'd like to share them with someone? Or simply back them up?

No problem - click the `Export` button to save all the custom translations in a JSON file format.

#### Import

If you have exported some translations and now wish to apply them to your server, simply click the `Import` button. You'll be shown a new window where you can choose the `Import mode` and select a JSON formatted file to upload. The file can hold translations for several languages and namespaces; a flat file of keys and values is imported into the language and namespace currently selected in the editor.

The mode options are:

- **Add new translations only** (default) - any translations in the import file which already exist as custom translations on your server will not be imported
- **Add new and overwrite existing** - new translations are added and any existing custom translations will be updated to the translation in your import file
- **Delete existing and replace all** - a clean slate! all existing custom translations are removed, and all the translations in the import file are added.

![custom translations import](images/custom_translation_import.png)

Click `OK` to load the translations into the editor, then click `Save` to apply them.

## Default settings for tables

There is a particular type of global configuration which is accessed in a special way. This is the default settings for tables.

Open mSupply tables are highly customisable. You can show or hide columns, reorder them, resize them, pin them, and change the row density. By default, these changes are saved only in your browser and apply only to you.

Administrators on the central server can go one step further: they can save their current table configuration as a global default that applies to all users across the system (for the current UI, old or new). This sets a consistent baseline so that every user sees the same table layout until they choose to personalise it.

### Who can save global defaults

To save a global default table configuration, you must meet both of the following conditions:

- You are logged in to the central server (not a remote site)
- Your account has the Edit Central Data permission

If you do not meet these conditions, you can still customise tables for yourself, but you will not see the option to save a global default.

### What gets saved

When you save a global default, the following settings are captured for that table:

| Setting           | Description                                        |
| ----------------- | -------------------------------------------------- |
| Column visibility | Which columns are shown or hidden                  |
| Column order      | The sequence in which columns appear               |
| Column sizing     | The width of each column                           |
| Column pinning    | Which columns are pinned to the left or right edge |
| Row density       | The row height – compact, comfortable, or spacious |

Each table in Open mSupply has its own independent global default. Saving a default on the _Items_ table does not affect the _Outbound shipments_ or any other table.

### How to save a global default

1. Navigate to the table you want to configure
2. Adjust the table to your preferred layout – show or hide columns, reorder them, resize them, pin columns, and set the row density
3. Click the **Settings** icon (the gear/cog) in the right hand end of the table toolbar. A dropdown menu opens
4. Near the bottom of the menu, click **Save as default for all stores**
5. `Saved` appears next to the option to confirm the configuration has been saved

![table administration menu](images/table_administration_menu.png)

The global default is now in effect for all users who have not already made their own personal customisations to that table.

<div class="note">The <b>Save as default for all stores</b> option only appears for administrators on the central server who have the Edit Central Data permission. If you do not see this option, check that you are logged in to the central server with the correct permissions.</div>

### How defaults are applied

When any user opens a table, Open mSupply determines which configuration to display using the following priority order:

1. **Personal customisation** – If the user has previously adjusted this table in their browser, those personal settings are used
2. **Global default** – If no personal customisation exists, the global default set by an administrator is used
3. **Built-in default** – If neither a personal customisation nor a global default exists, the application's built-in default is used

Personal customisations always take priority. This means that users who prefer a different layout can still adjust tables to suit their own needs without being affected by the global default.

### New user interface

The new user interface (UI) which was introduced in v3.1.0, and the previous version, each keep their own table defaults and personal customisations. Saving a default or customising a table in one UI doesn't change the other.

When a server is upgraded to version 3.4.1, the defaults saved in the old UI are copied to the new UI format at the time of upgrading. The first time each user signs in to the new UI in a browser, the customisations they made in the old UI in that browser are copied to the new version. After that, changes made in one UI don't appear in the other.

### Resetting a table

The settings menu provides several ways to reset a table back to its defaults.

#### Reset the entire table

Click the **Settings** icon and then click **Reset table to defaults** (shown in red at the bottom of the menu). A confirmation message appears:

`The column order, size, pinning & visibility will all be reset to their default settings for this table`

What happens when you confirm depends on your role:

- **Regular users** – The table resets to the global default (if one has been set by an administrator). If no global default exists, it resets to the built-in default.
- **Administrators on the central server** – The table resets to the application's built-in default, bypassing any global default. This allows administrators to start fresh before saving a new global default.

#### Reset individual settings

The settings menu also includes options to reset specific aspects of the table independently:

- **Reset column order** – restores the default column sequence
- **Show all columns** – makes all available columns visible
- **Reset column sizes** – restores the default column widths
- **Reset pinned columns** – unpins all columns

Each of these individual resets follows the same priority: it restores the global default if one exists, otherwise the built-in default.

### Things to keep in mind

- **Global defaults are per table**. You need to configure and save each table separately.
- **Users are not forced into your layout**. Any user can still personalise their own tables. The global default only affects users who have not made personal changes.
- **Saving an unchanged table clears the global default**. If you save a table configuration that matches the built-in default (or is empty), the global default for that table is removed rather than stored.
