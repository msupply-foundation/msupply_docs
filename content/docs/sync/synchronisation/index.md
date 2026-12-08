+++
title = "About Synchronisation"
description = "Configure the server sync settings"
date = 2022-05-17
updated = 2026-12-08
draft = false
weight = 81
sort_by = "weight"
template = "docs/page.html"

[extra]
lead = "Synchronisation is the term we use to denote the process of transferring data between your server and the central server. This page covers viewing the current status and how to manually initiate synchronisation."
toc = true
top = false
+++

## Viewing the synchronisation status

For a quick indication of the synchronisation status take a look at the sync status at the right-hand end of the app footer. It describes the current state in words, for example `Synced` with how long ago the last sync finished, or the number of records waiting to be sent:

![Sync status](images/sync_badge_normal_full.png)

<div class="note">The number of records waiting is only shown if it reaches the configured threshold. See the <a href="/docs/manage/global-preferences/">global preferences</a> section for information about the `Sync records display threshold` setting.</div>

The status changes to tell you when something needs attention:

- `Syncing…`: a sync is running
- `No connection`: the last sync could not reach the central server, which usually means there is a problem with your internet connection. The status is dimmed and shows a Wi-Fi icon with a line through it
- `Sync warning`: there has been no successful sync for longer than the warning threshold. A warning triangle is shown
- `Sync error`: the last sync failed, or there has been no successful sync for longer than the error threshold. The status is shown in red, with a crossed circle
- `Sync paused`, `Maintenance mode` or `Central server sync is paused`: sync has been paused by an administrator, either on this server or on the central server. See the [Settings](/docs/settings/synchronisation/#pausing-sync) page for details

The warning, error, connection and paused states also show when the last successful sync was.

For more detail about the sync status, click the details button (the double arrow) at the right of the sync status in the footer:

![sync: footer](images/sync_nav.png)

The window shows the number of records waiting to be pushed to the central servers, and the time that the last sync happened. You can also open it by pressing CTRL+K (CMD+K if using a mac) to open the command palette and choosing `Sync details`.

![sync: status](images/sync_status.png)

As of v2.0.0, your Open mSupply server actually syncs to two central servers! The `Push V6` and `Pull V6` steps transfer data to and from the Open mSupply central server, which you can read more about [here](../../getting-started/central-server). The `Push`, `Pull central` and `Pull remote` steps are syncing with an mSupply central server, and the `Integrate` step adds the received records to your data. The Open mSupply central server itself has no `Push V6` and `Pull V6` steps, as shown above.

The `Settings` button takes you to the `Settings` page, where you can view the synchronisation settings.

To close the window you can press `Esc` on your keyboard, click `Cancel` or click the close button which is at the top right:

![sync: status](images/sync_status_close.png)

## Manual synchronisation

You are able to initiate synchronisation immediately rather than wait for the scheduled time ( remember, the sync interval is configured in the Settings > Synchronisation section, see the [Settings](/docs/settings/synchronisation/) page for details ).

The quickest way is to click the sync status text in the footer, or press ALT+SHIFT+S (OPT+SHIFT+S if using a mac) on your keyboard. The sync icon spins and the status shows `Syncing…` until the sync has finished.

You can also start sync from the sync window, by clicking the `Sync now` button. When you do, the progress is indicated with the stepper icons which change to show which step is currently active. For example, in the image below you'll see that the `Push` step is active.

![sync: manual](images/sync_in_progress.png)

You'll notice the totals below the `Push V6` and `Push` steps - this is the number of changes to be _processed_ by each step.

The records will then be pushed to _either_ the Open mSupply central server (V6) or the mSupply central server, but they need to be processed before they know where to go!

So in the above example, 4 sync records are being sent in total, not 8.

If any errors are encountered during the sync progress you will see these on this screen too.

![sync: error](images/sync_error.png)

To view additional details, click `More information`:

![sync: error detail](images/sync_error_detail.png)

## Server details

At the top right of the `Settings` page the current server URL (`Server`) is displayed, along with a QR code and the interface and server versions (`Version`). The code contains the server URL and can be used to easily configure [mSupply Cold Chain](/coldchain/introduction/) when synchronising with Open mSupply.

![sync: manual](images/settings_page.png)

If you are having trouble scanning the code, you can click (or press, if using a tablet) the code to display a larger version.

![sync: manual](images/qr_expanded.png)
