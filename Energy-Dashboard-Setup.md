# ⚡ Energy Dashboard Configuration

To get your Hyxi data into the Home Assistant Energy Dashboard, follow these steps. 

> **Prerequisite:** Ensure you are running version **v1.0.9** or higher, which adds the necessary `device_class` and `state_class` attributes to the sensors.

### 1. Solar Production
In the Energy Dashboard, under **Solar Production**, add the following sensor:
* **Sensor:** `sensor.hyxi_total_yield`
* **Why:** This is a "Total Increasing" sensor that tracks lifetime production, allowing HA to calculate daily/hourly statistics.

### 2. Battery System
In the **Battery System** section, you need to configure both directions:

* **Energy going into the battery:**
  * **Sensor:** `sensor.hyxi_total_charge`
* **Energy coming out of the battery:**
  * **Sensor:** `sensor.hyxi_total_discharge`

### 3. Grid Consumption (Optional)
If your Hyxi system has a smart meter installed, you can track grid imports/exports.
* **Grid Consumption:** Use your total grid import sensor (e.g., `sensor.hyxi_total_import`).
* **Return to Grid:** Use your total grid export sensor (e.g., `sensor.hyxi_total_export`).

### 🔍 Troubleshooting
* **Sensor not appearing?** It can take up to 2 hours for new sensors to appear in the Energy Dashboard dropdown after an update.
* **Negative Values?** If your battery discharge shows as negative, ensure your `sensor.py` logic converts it to a positive absolute value for the dashboard.
