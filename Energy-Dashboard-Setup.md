# ⚡ Energy Dashboard Configuration

To get your HYXI data into the Home Assistant Energy Dashboard, follow these steps.

> **Entity IDs below are examples.** This integration generates entity IDs from your device's name, so yours will be `sensor.<your_device_name>_...` rather than a fixed ID — see [[Available Sensors]] for how that works. Look for the sensor by its **friendly name** in the dashboard's picker; it does the matching for you.

### 1. Solar Production
In the Energy Dashboard, under **Solar Production**, add your inverter's:
* **Sensor:** *Total Energy Yield*
* **Why:** A "Total Increasing" sensor tracking lifetime production, so HA can calculate daily/hourly statistics from it.

### 2. Battery System
In the **Battery System** section, configure both directions using your inverter's:

* **Energy going into the battery:** *Total Battery Charge*
* **Energy coming out of the battery:** *Total Battery Discharge*

### 3. Grid Consumption (Optional)
If your HYXI system reports grid import/export (via a smart meter or a hybrid inverter that measures it directly), use:
* **Grid Consumption:** *Total Grid Import Energy*
* **Return to Grid:** *Total Grid Export Energy*

### 🔍 Troubleshooting
* **Sensor not appearing?** It can take a little while for newly created sensors to show up in the Energy Dashboard's picker after install/update — reload the integration and check again if it doesn't show immediately.
* **Values look off?** The integration includes glitch filtering for impossible energy spikes/dips from cloud reporting delays; if a total-increasing sensor briefly resets or dips, that's expected on the raw feed and should be smoothed by the filtering, not compensated for manually.
