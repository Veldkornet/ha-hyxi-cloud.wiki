# 🔌 Supported Devices

The integration dynamically adapts to your hardware based on the device types reported by the HYXi Cloud. 

Unfortunately, there is no documentation from HYXi about which information each device type provides. The table below lists the devices which have been tested.

## ✅ Tested Devices

| Device Type | Status | Key Entities Provided |
| :--- | :--- | :--- |
| **Hybrid & All-in-One** | ✅ Tested | **PV:** Power, Voltage (String 1/2), Current, Daily/Total Yield <br> **Battery:** SOC, Power (Charge/Discharge), Voltage, Current, SOH, **Capacity (kWh)**, **Max Power**, Temp <br> **Grid:** Import/Export Power, Load Power, Voltage, Frequency, **Phase(1/2/3) Volts/Amps/Power**, **Bus Voltage** <br> **System:** Internal Temp, Running State, Fault Codes |
| **Data Collector** | ✅ Tested | **Diagnostics:** Signal Intensity (RSSI/%), Heartbeat, Heartbeat Interval, Last Seen, **WiFi Version**, **Comm Mode** |
| **String Inverter** | ⚠️ Untested | **PV:** Power, String Volts/Amps <br> **AC:** Output Power, Daily/Total Yield, Bus Voltage, Temperature |
| **Micro Inverter** | ⚠️ Untested | **Module:** DC Input Power, AC Voltage, Frequency, Daily Energy, Internal Temp |
| **Smart Meter** | ⚠️ Untested | **Grid:** Active/Reactive Power, Voltage, Export Energy, Import Energy |
| **HALO** | 🧪 In Progress | The HALO is not yet fully supported by the HYXI Cloud natively, hence it's not yet possible to obtain all details via teh API. |

## 🆕 Support for New Devices

In order to support other devices, we need to know what data each device provides. To cater for this, there is built-in DEBUG logging which will display this information, even for devices which have not yet been tested.

Paste these DEBUG logs (replace any sensitive information like your real serial numbers if you prefer), to a [GitHub issue](https://github.com/Veldkornet/ha-hyxi-cloud/issues/new?template=new_device.yml) and I can map this information to the device!

Sample log snippet:
```
2026-02-25 19:33:38.239 DEBUG (MainThread) [custom_components.hyxi_cloud.api] HYXi Raw Metrics for YYYYYYYYYYYYYY (HYBRID_INVERTER): {'batSn': 'XXXXXXXXXXXXXX', 'totalE': '2632.9', 'pv2i': '0.0', 'tinv': '28', 'deviceSn': 'YYYYYYYYYYYYYY', 'batV': '528.8', 'pbat': '600.0', 'pv1p': '0.0', 'ph1Loadp': '314.0', 'pv1v': '119.1', 'collectTime': '1772044350', 'acE': '6.4', 'f': '50.01', 'pv1i': '0.0', 'gridP': '0.0', 'batDisCharge': '5.6', 'parentSn': 'ZZZZZZZZZZZZZZ', 'acP': '676.0', 'ph2Loadp': '368.0', 'batSoh': '98', 'pv2p': '0.0', 'batSoc': '95', 'batP': '740.0', 'ppv': '0.0', 'ph3Loadp': '0.0', 'batI': '1.4', 'batCharge': '10.7', 'deviceState': '1', 'vbus': '743.2', 'pv2v': '119.4'}
```

### 🪲 Enabling DEBUG Logging
1. Go to Settings > Devices & Services .
1. Find the HYXi Cloud integration card.
1. Click the three vertical dots (⋮) in the bottom right corner of that card.
1. Select Enable debug logging. _**Note:** A small “bug” icon will appear on the card to show it’s active._
1. Click the three vertical dots (⋮) Next to the HYXI Cloud configuration entry and select “Reload”
1. Wait for 5–10 minutes to ensure the integration has performed at least one or two “fetch” cycles (since your interval is 5 minutes).
1. Go back to the same menu (three dots) and click Disable debug logging.
1. HomeAssistant will automatically popup with a location to save the log for download.
1. Alternatively, you can find the logs under System > Logs. You may need to select the three vertical dots (⋮) and select "Show raw logs" before you see them though.

_**Note:** If you don’t see the “Enable Debug Logging”, check that your user profile has Advanced Mode enabled (see below)._

### 💪 Enable Advanced Mode
* Click on your Profile Name (the circle at the bottom of the left sidebar).
* Scroll down to Advanced Mode and toggle it ON.
* Go back to the Integration card and check the three dots again.