+++
title = "Open mSupply Mobile App"
description = "Open mSupply Introduction."
date = 2023-02-24T18:20:00+00:00
updated = 2023-02-24T18:20:00+00:00
draft = false
weight = 40
sort_by = "weight"
template = "docs/page.html"

[extra]
lead = "Getting started with the mobile application."
toc = true
+++

## Getting started

The mobile app runs the same Open mSupply web client that you use on the desktop and in a web browser, so most screens look the same on a tablet as they do on a computer.

When you first start the mobile app, you'll be greeted with a welcome screen which asks `How will this device be used?`:

- **Run the server on this device:** The app will run a full version of the Open mSupply server locally. You can configure this server to sync with a central server
- **Connect to a server on the network:** The mobile app connects to a server on your local network

![Mobile welcome screen](images/mobile_welcome.png)

Simply click the button of the option you prefer. The app remembers your choice, so you will only be asked once. Don't worry though! this can be changed later: click `Change server` on the login screen to return to the welcome screen, then click `Change how this device is used`.

You can also choose the language for the app using the language selector below the buttons.

## Client mode

After selecting `Connect to a server on the network`, the app searches your local network and lists the servers it finds under `Available servers`. A server running on your own device is marked `This machine`, with a 🏠 icon.

If no server can be found, you'll see the message `We are having a problem finding an Open mSupply server`. Check that the server is running and on the same network, then click `Search again`. You can also click the refresh icon next to `Available servers` to search again at any time.

If you know the address of the server, you can enter it in the `Server URL` field and click `Connect` instead.

![Mobile server selection](images/mobile_server_selection.png)

Click on the server to select it. Once you have connected to a server, the app reconnects to it automatically the next time it starts, as long as that server is available.
If you wish to change server later, you can do this from the login screen. When using the mobile app, the login screen has a `Change server` link below the `Log in` button, as shown. Clicking it will take you back to the server selection screen.

![Mobile login](images/mobile_login.png)

## Server mode

In server mode, you will configure the server to run on the mobile device, and synchronise with a central server. The initialisation screen is the same as for the desktop and web versions, with the addition of a `Change server` link below the `Initialise` button. On Android, there is also a `Save log` link, so you can save the server log for support before initialisation has finished:

![Mobile initialisation](images/mobile_initialisation.png)

See step 6 in the [initialisation procedure](/docs/introduction/introduction/#procedure) for details about which values to enter here.

## Viewing logs

You can view the server log in `Settings`, in the `Support` section. This section is only shown to users with the `Access server administration` [permission](/docs/settings/permissions/). It also has a `Download database` button, which downloads a copy of the server's database for support:

![Mobile settings](images/mobile_settings.png)

Click on the `View` button next to `Server log` to open a window which displays the server log. If there is more than one log file, choose the file you want to view from the `Server log` drop down. If a log file is too large to show in full, only its most recent entries are shown:

![Mobile log viewer](images/mobile_view_log.png)

From here you can save the log as a text file to your device: simply click `Save` and choose a location to save the file. To copy the log, so you can paste it into a message to support, click `Copy to clipboard`. Click `OK` to close the window.
