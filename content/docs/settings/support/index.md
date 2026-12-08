+++
title = "Support"
description = "Is something wrong? Here are some tools to help."
date = 2022-05-17
updated = 2026-12-08
draft = false
weight = 5
sort_by = "weight"
template = "docs/page.html"

[extra]
toc = true
top = false
+++

The support section provides some tools for troubleshooting and supporting an Open mSupply installation.

## Viewing the server log

To view the server log, go to `Settings` in the lower section of the navigation panel:

![Admin: nav](../images/admin_nav.png)

You will see the `Support` section below the Synchronisation settings, click on this to view the options.

<div class="note">You will require the <code>Access server administration</code> permission, as noted in the <a href="../permissions/">Permissions</a> page</div>

![Support: server log](images/support_server_log.png)

The Support section allows you to view the server log files and download your database for support purposes. It also lists the plugins installed for this app under `Installed plugins`.

Pressing the `View` button will open a new window which allows you to select the log file to view. The logs shown in the `Server log` drop down are all of the logs currently available on the server, including older, compressed (`.gz`) log files.

![Support: select log](images/support_select_log.png)

<div class="note">Note that you will need to have logging enabled in order to view logs!</div>

To enable logging, the `logging` section is required in the `local.yaml` configuration file on the server. An example is shown below:

```
logging:
#   one of: All | Console | File
  mode: Console
#   one of:  Error | Warn | Info (default) | Debug | Trace
  level: Info
  directory: log
  filename: remote_server.log
  max_file_count: 10
  max_file_size: 1
```

After selecting a log file to view, the contents of the log is loaded. This make take a little time if the log is a large one!

![Support: select log](images/support_log_loading.png)

When loaded, you'll see the text contents of the log:

![Support: select log](images/support_log_contents.png)

If the log is too large to show in full, only its most recent entries are shown, with a notice above the text. Click `Save` to save the whole log file, or `Copy to clipboard` to copy the text that is shown. Click `OK` to close the window.

To download the database, press the `Download` button. You can find this download in your download folder.

![Support: download database](images/download_database.png)
