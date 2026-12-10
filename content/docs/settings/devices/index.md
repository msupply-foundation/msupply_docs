+++
title = "Devices"
description = "Configure devices attached to the system"
date = 2022-05-17
updated = 2026-12-08
draft = false
weight = 2
sort_by = "weight"
template = "docs/page.html"

[extra]
toc = true
top = false
+++

The devices settings section allows you to configure devices that you may have connected to the Open mSupply system.

## Viewing the device settings

To view the device settings, go to `Settings` in the lower section of the navigation panel:

![Admin: nav](../images/admin_nav.png)

You will see the list of settings sections:

![Admin: collapsed](images/admin_collapsed.png)

Click on the `Devices` section to begin. Any signed-in user can open this section: you don't need the `Access server administration` permission.

## Label Printing

<div class="note">Label printing support is very limited at this time! Label printers are used only for printing QR codes to identify cold chain equipment and <a href="/docs/dispensary/dispensing/#printing-labels">basic prescription labels</a>.</div>

The label printing functionality is in an experimental state currently. There is limited support for label printers using the ZPL printer language.

![Label Printing](images/devices_label_printing.png)

#### Printing via Network

<div class="note">Printing via network requires either that your Open mSupply instance is running in <strong>server mode</strong> or that the network printer, the Open mSupply server and client are all on a local network.</div>

Enter the IP address and other details of the printer. Click `Save` to save the details. Once saved, you can click the `Test` button to attempt to connect to the printer and fetch its configuration.

<div class="note">The label width and height values are not currently used - you can ignore those fields for now.</div>

#### Printing via USB

To print via USB, install Zebra Browser Print. Visit [Zebra's Browser Print page](https://www.zebra.com/us/en/support-downloads/software/printer-software/browser-print.html) and download the version for your operating system (Windows or Mac). USB printing is not supported on Android.

Once installed, visit [Zebra's documentation page](https://www.zebra.com/us/en/support-downloads/software/printer-software/browser-print.html) and follow the set up guide.

Return to the settings page and turn on the `Print via USB (ignores network settings)` switch to enable USB printing.

<div class="note">When enabled, USB printing will be used instead of network printing.</div>

## Barcode Scanners

This section allows you to configure a barcode scanner for use with Open mSupply.

![Barcode scanner](images/devices_scanner_not_connected.png)

Each way of reading a barcode has its own row, with a chip showing its state (`Off`, `Not connected`, `Available` or `In use`) and its controls beside it:

- `Manual input`: lets you type barcodes, for testing without a scanner
- `Built-in scanner`: the scanner built into some Android devices
- `USB scanner`: a scanner plugged in by USB and set to HID mode. This is the recommended option
- `Keyboard scanner`: works with any scanner that types like a keyboard. Turn the switch on only if you have one
- `Camera`: scans one barcode at a time with the device's camera, on Android devices

If you are using the Android application you are able to scan barcodes using the device's camera and you don't need to pair a scanner here.

We support USB scanners in HID mode and keyboard-mode scanners. The preference is HID mode, which we have found to be more reliable. The Zebra DS-22 is the recommended model.

#### Pairing a USB scanner

A USB scanner shows `Not connected` until the system has been told which device it is, even if it is plugged in. Here's how this is done:

- In a web browser, click `Pair a scanner` on the `USB scanner` row and choose your scanner from the list the browser shows. If the row says `This browser cannot reach USB devices`, use a browser that supports USB devices (for example Chrome or Edge) or the Open mSupply desktop app
- In the Open mSupply desktop app, click `Pair by scanning` and scan the pairing barcode shown on screen with your scanner (this may take a few attempts!). If the scanner cannot read it, click `Choose from list` and select your scanner instead

Once paired, the `USB scanner` row shows the name of your scanner. Use `Forget` to unpair it.

Click `Test scanner` to open a page where you can scan a barcode and check that it is read correctly.

You are now able to use the barcode scanner!
