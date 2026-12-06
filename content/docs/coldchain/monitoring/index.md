+++
title = "Monitoring"
description = "Temperature monitoring and reporting features"
date = 2023-11-08T15:20:00+00:00
updated = 2023-11-08T15:20:00+00:00
draft = false
weight = 1
sort_by = "weight"
template = "docs/page.html"

[extra]
toc = true
top = false
+++

The Monitoring section displays cold chain temperature monitoring data in three different ways:

1. A chart view which visually displays temperature data from all sensors
2. A list view of all recorded breaches
3. A list view of all temperature logs

<div class="note">
Temperature data may be imported into Open mSupply via Bluetooth (e.g. <a href="https://msupply.foundation/open-msupply/cold-chain/#mSupplySensor" target="_blank">mSupply temperature sensors</a>) or via USB (e.g. <a href="https://msupply.foundation/open-msupply/cold-chain/#BerlingerSensor" target="_blank">Berlinger Fridge-tags / Q-tags)</a> - see <a href="https://docs.msupply.foundation/docs/coldchain/sensors/#connecting-sensors">Connecting Sensors</a> for more info.
</div>

### Viewing Monitoring data

Choose `Cold chain` > `Monitoring` in the navigation panel.

![goto monitoring](images/goto_monitoring.png)

This page contains three tabs, shown in the page header, displaying different views of temperature monitoring data. The tab which will be displayed by default is the `Chart` tab.

### Chart

![Chart view](images/chart_view.png)

The chart tab, `Temperature by sensor`, displays a chart plot for all configured sensors. You can filter the data displayed by:

- Sensor name
- Location
- Date/time range
- Breach type
- Unacknowledged

The `Date/time range` and `Unacknowledged` filters are shown by default. To add another filter, click `Add filter` and choose it from the list. To remove all filters, click `Clear all`.

<div class="note">By default, data from the last 24 hours is shown. Use the <code>Date/time range</code> filter to look at a longer period of time.
</br></br>
The filters also retain their values when you switch between the tabs.
</br></br>
The date time filter will apply to all of the tabs in the monitoring section.
</div>

![Filter](images/chart_filter.png)

If the sensor has recorded a breach - an icon will be shown on the chart. Clicking on the icon displays information about the breach, with a button which takes you to the list of all breaches:

![Chart Breach](images/chart_breach.png)

To close the popup, click the x in the top right corner.

Also shown on the chart are orange (top) and blue (bottom) shaded areas. These show the standard temperature breach threshold values of 8°C and 2°C.

<div class="note">If you have used different threshold values in your configuration, you may see breaches outside of the standard range.</div>

If you select a long time period, you may see a warning message like this:
![Cold chain graph with too much data warning](images/chart_view_too_much_data.png)
To avoid this, you may need to select a shorter time period or filter the data to show only the sensors you are interested in.
Only the first 8640 data points are shown on the chart.

### Breaches

The `Breaches` tab displays a list of all recorded breaches.

![Breaches](images/breaches_list.png)

The list of breaches is divided into 9 columns:

| Column           | Description                                                                                                                    |
| :--------------- | :----------------------------------------------------------------------------------------------------------------------------- |
|                  | A warning icon if this breach is unacknowledged, or a speech bubble with the comment once it has been acknowledged             |
| **Status**       | The breach status can be `Acknowledged` or `Unacknowledged`                                                                    |
| **Sensor name**  | Name of the Sensor                                                                                                             |
| **Location**     | Current location linked to the sensor                                                                                          |
| **Breach start** | Date and time at which the breach started                                                                                      |
| **Breach end**   | Date and time at which the breach ended, if applicable                                                                         |
| **Duration**     | The duration of the breach, if it has ended. If the breach has not ended then `Ongoing` is shown                               |
| **Type**         | The type of the breach: this is a combination of Hot or Cold (shown by the icon and text colour) and Consecutive or Cumulative |
| **Max / Min**    | The temperature recorded when the breach was updated, which is the start or end of the breach (if the breach has ended)        |

You can filter the data displayed by:

- Sensor name
- Location
- Date/time range
- Breach type
- Unacknowledged

To add a filter to the page, click `Add filter` and choose it from the list. To remove any applied filters, click `Clear all`.

<div class="note">By default, the `Date/time range` and `Unacknowledged` filters are shown on the breach list view page.
</div>

![Filter](images/breach_filter.png)

**Berlinger Fridge-tags and breach events**

<div class="note"> Berlinger Fridge-tags record a separate breach event for each 24 hour period. If a breach event lasts longer than 24 hours these are reflected accordingly in Open mSupply as multiple, separate 24 hour breach events rather than one long breach event.  </div>

#### Acknowledging breaches

From this list, you can choose to acknowledge a breach which then will stop the breach showing as a notification at the top of the page.
If a breach has been unacknowledged you will see a warning icon on the left of the row. Hovering over it shows the hint `Press to acknowledge this breach`:

![Breach acknowledge button](images/breach_acknowledge_button.png)

Clicking the icon will show the `Acknowledge breach` window, in which you can enter a comment to acknowledge the breach:

![Breach acknowledge dialog](images/breach_acknowledge.png)

If a breach is ongoing, i.e. it has not ended yet, then you are unable to acknowledge it yet, and the window is disabled:

![Breach acknowledge ongoing](images/breach_acknowledge_ongoing.png)

Once a breach is acknowledged, the warning icon is no longer shown for that breach row. Instead, a speech bubble icon is shown. Hovering over this (on the desktop / web version) or pressing it for a second (on tablets) will show the comment:

![Breach comment](images/breach_comment.png)

### Log

The `Log` tab shows a list of all temperature logs.

![Logs](images/log_list.png)

The list of temperature logs is divided into 5 columns:

| Column          | Description                                                                                                                                                                            |
| :-------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Date time**   | Date and time of the most recent activity for this sensor                                                                                                                              |
| **Sensor name** | Name of the Sensor                                                                                                                                                                     |
| **Location**    | Current location linked to the sensor                                                                                                                                                  |
| **Temperature** | The most recent temperature reported by the sensor                                                                                                                                     |
| **Breach type** | If the sensor has had a breach, this shows the type of the most recent breach. This is a combination of Hot or Cold (shown by the icon and text colour) and Consecutive or Cumulative. |

You can filter the data displayed by:

- Sensor name
- Location
- Date/time range
- Breach type
- Unacknowledged

To add a filter to the page, click `Add filter` and choose it from the list.

![Filter](images/log_filter.png)

1. The list can display a fixed number of logs per page. The total number of logs is shown as `N rows` at the top right of the list.

2. If you have more logs than the current limit, you can navigate to the other pages by tapping on the page number or using the right or left arrows at the bottom of the page.

3. You can also select a different number of rows to show per page from the table settings (the gear icon).

### Importing Fridge-tags

If you are using Berlinger Fridge-tags, you can import the data directly into Open mSupply. To do this, insert the USB of the Fridge-tag into your computer.
Then click the `Import fridge sensor` button:

![Import fridge tag button](images/import_fridge_tag_button.png)

This will open a file browsing window, allowing you to select the `.txt` or `.csv` file of the Fridge-tag data. Simply click on the file and wait for the import to complete.

<div class="note">Currently supported devices are Fridge-tags and Q-Tags from Berlinger.</div>

If the process was successful you will see a message below the filters, for example `Success! 120 logs and 2 breaches imported.` If the import fails, the message gives the reason:

![Import fridge tag success](images/import_fridge_tag_success.png)

and if there was a new sensor added, the `New sensor added` window asks whether you would like to assign a location to it now. Click `OK` to open the sensor's details on the `Sensors` page:

![Import fridge tag new sensor](images/import_fridge_tag_sensor_added.png)

<div class="note">You may need to wait for the text file to be generated after connecting the Fridge-tag to your computer.</div>

The following Berlinger devices are compatible with Open mSupply:

| Device                  | Breach data displayed | Temperature graph plotted |
| :---------------------- | :-------------------- | :------------------------ |
| **Q-tag CLm doc**       | Yes                   | Yes                       |
| **Q-tag CLm doc D**     | Yes                   | Yes                       |
| **Q-tag CLm doc Ice**   | Yes                   | Yes                       |
| **Q-tag CLm doc Ice R** | Yes                   | Yes                       |
| **Q-tag CLm doc L**     | Yes                   | Yes                       |
| **Q-tag CLm doc LR**    | Yes                   | Yes                       |
| **Fridge-tag 2**        | Yes                   | No\*                      |
| **Fridge-tag 2E**       | Yes                   | No\*                      |
| **Fridge-tag 2L**       | Yes                   | Yes                       |
| **Fridge-tag UL**       | Yes                   | Yes                       |

\*Logger device does not capture individual temperature logs
