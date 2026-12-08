+++
title = "Synchronisation"
description = "Configure the server sync settings"
date = 2022-05-17
updated = 2026-12-08
draft = false
weight = 6
sort_by = "weight"
template = "docs/page.html"

[extra]
lead = "Synchronisation is the term we use to denote the process of transferring data between your server and the central server. This page covers viewing and managing the settings, viewing the current status and how to manually initiate synchronisation."
toc = true
top = false
+++

## Viewing the synchronisation settings

To view the synchronisation settings, go to `Settings` in the lower section of the navigation panel:

![admin: nav](../images/admin_nav.png)

You will see the synchronisation section below the display settings, click on this to view the options.

<div class="note">You will require the <code>Access server administration</code> permission, as noted in the <a href="../permissions/">Permissions</a> page</div>

![admin: page](images/administration.png)

## Updating settings

Be very careful updating these settings! They control how the server connects to the central server and do not usually need to be changed. If you make any changes without consulting the administrator of the central server, it is very likely that you will break the sync connection.

The connection settings are `Central server URL`, `Site name`, `Site password` and `Interval (seconds)`, which is how often sync runs. The `Site password` field is always blank when you open the section, so you will need to enter it again whenever you save. Click `Save` to save your changes: the server checks that it can connect to the central server with the new details before saving them.

Click `Show advanced options` to see the `Sync batch size` setting: the number of records sent in each sync request. Leave it empty to use the server default. Lower values can help on low-bandwidth connections.

## Pausing sync

Turn on the `Pause sync` switch to stop sync from running, both on its schedule and when started manually. The switch takes effect straight away, without clicking `Save`. While sync is paused, the sync status in the footer shows `Sync paused`. Turn the switch off again to resume sync.

On the Open mSupply Central Server there are three more switches:

- `Maintenance mode`: pauses this server's sync, the sync API and the processors together, and signs out everyone who is not a server administrator. It is used to integrate a large sync from the legacy mSupply central server. It cannot be turned off while records are still waiting to be integrated
- `Pause sync API`: refuses sync from remote sites while the central server is under maintenance. Remote sites show that central server sync is paused and resume by themselves once this is switched off
- `Pause processors`: stops transfers and other background processing on this server. Work that arrives while paused is picked up when processors are resumed

Hover over the information icon next to each switch for more detail.
