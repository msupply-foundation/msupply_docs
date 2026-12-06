+++
title = "Devices"
description = "Configure devices attached to the system"
date = 2022-05-17
updated = 2022-05-17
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

To view the display settings, go to `Settings` in the lower section of the navigation panel:

![Admin: nav](../images/admin_nav.png)

You will see the list of settings sections:

![Admin: collapsed](images/admin_collapsed.png)

Click on the `Devices` section to begin.

<div class="note">You will require the <code>Access server administration</code> permission, as noted in the <a href="../permissions/">Permissions</a> page</div>

## Label Printing

<div class="note">Label printing support is very limited at this time! Label printers are used only for printing QR codes to identify cold chain equipment and <a href="/docs/dispensary/dispensing/#printing-labels">basic prescription labels</a>.</div>

The label printing functionality is in an experimental state currently. There is limited support for label printers using the ZPL printer language.

![Label Printing](images/devices_label_printing.png)

<div class="note">Each time the label printer settings are saved, the change is recorded in the activity log, with the user who saved them and the settings before and after. Only users with the <code>Access server administration</code> permission can see these entries.</div>

#### Printing via Network

<div class="note">Printing via network requires either that your Open mSupply instance is running in <strong>server mode</strong> or that the network printer, the Open mSupply server and client are all on a local network.</div>

Enter the IP address and other details of the printer. Click `Save` to save the details. Once saved, you can click the `Test` button to attempt to connect to the printer and fetch its configuration.

<div class="note">The label width and height values are not currently used - you can ignore those fields for now.</div>

#### Printing via USB

To print via USB, install Zebra Browser Print. Visit [Zebra's Browser Print page](https://www.zebra.com/us/en/support-downloads/software/printer-software/browser-print.html) and download the version for your operating system (Windows or Mac). USB printing is not supported on Android.

Once installed, visit [Zebra's documentation page](https://www.zebra.com/us/en/support-downloads/software/printer-software/browser-print.html) and follow the set up guide.

Return to the settings page and turn on the Print via USB switch to enable USB printing.

<div class="note">When enabled, USB printing will be used instead of network printing.</div>

## Barcode Scanners

This section allows you to configure a USB barcode scanner for use with Open mSupply desktop.

If you are using the android application you are able to scan barcodes using the device's camera and this configuration section is not relevant.

We support serial-mode and keyboard-mode scanners. The preference is serial scanners which we have found to be more reliable. The Zebra DS-22 is the recommended model.

On opening the barcode scanners section you may see the message `Not connected`:

![Barcode scanner](images/devices_scanner_not_connected.png)

even though you have a scanner plugged in. The system needs to be instructed that a scanner is available - here's how this is done:

Click the `Detect` button. A barcode will be shown:

![Barcode scanner](images/devices_scanner_barcode.png)

Scan the barcode with your barcode scanner (this may take a few attempts!). You will see the following notification when successful:

![Barcode scanner](images/devices_scanner_found.png)

and then the message is changed to the following:

![Barcode scanner](images/devices_scanner_connected.png)

You are now able to use the barcode scanner!
