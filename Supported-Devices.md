# 🔌 Supported Devices

The integration dynamically adapts to your hardware based on the device types reported by HYXI Cloud (or detected automatically over [[Local Modbus RS485]]).

> **Dynamic Discovery:** Even a device listed below as "Untested" will automatically populate with basic diagnostic entities and any known mapped entities — it isn't all-or-nothing. Full sensor mapping is applied once a device type is confirmed by a real user.

Unfortunately, HYXI doesn't publish which fields each device type reports, so the table below reflects what's actually been confirmed against real hardware.

## ☁️ HYXI Cloud — Tested Devices

| Device Type | Status | Key Entities Provided |
| :--- | :--- | :--- |
| **Hybrid & All-in-One** | ✅ Tested | **PV:** Power, Voltage (String 1/2), Current, Daily/Total Yield <br> **Battery:** SOC, Power (Charge/Discharge), Voltage, Current, SOH, Capacity (kWh), Max Chg/Disch Power, Temp <br> **Grid:** Import/Export Power, Load Power, Voltage, Frequency, Phase (1/2/3) Volts/Amps/Power, Bus Voltage <br> **System:** Internal Temp, Running State, Fault Codes |
| **Data Collector** | ✅ Tested | **Diagnostics:** Signal Intensity (RSSI/%), Heartbeat, Heartbeat Interval, Last Seen, WiFi Version, Comm Mode, App Version |
| **String Inverter** | ⚠️ Untested | **PV:** Power, String Volts/Amps <br> **AC:** Output Power, Daily/Total Yield, Bus Voltage, Temperature |
| **Micro Inverter** | ⚠️ Untested | **Module:** DC Input Power, AC Voltage, Frequency, Daily Energy, Internal Temp |
| **Smart Meter** | ⚠️ Untested | **Grid:** Active/Reactive Power, Voltage, Export Energy, Import Energy |
| **Micro ESS (HALO)** | 🧪 In Progress | HALO isn't yet fully supported natively by HYXI Cloud, so not all detail is obtainable via that API. **Local Modbus support is further along** — see below. |

### 🤝 Call for Testers

Do you own a **String Inverter, Micro Inverter, Standalone Battery, or Multiple Batteries**? Your data can help move these to ✅ Tested — multiple batteries behind one inverter would be a great addition to confirm.

1. Enable Debug Logging in Home Assistant for this integration (steps below).
2. Open a [GitHub Issue](https://github.com/Veldkornet/ha-hyxi-cloud/issues/new?template=new_device.yml) with the debug log lines that mention `hyxi`. This integration masks serial numbers in its own lines, but the downloaded file is Home Assistant's full log, so don't attach it as a whole.
3. We verify the sensor mappings and update the integration.

---

## 📟 Local Modbus (RS485) — Supported Models

A separate, smaller set of models is supported over a direct wired RS485 connection instead of the cloud — see [[Local Modbus RS485]] for setup.

| Family | Models | Register map source |
| :--- | :--- | :--- |
| **Hybrid Inverter** | HYX-H(5\~12)K-HT *(incl. H10K-HT)*, HYX-H(15\~25)K-HT, HYX-H(6\~15)K-HTA, HYX-H(6\~15)K-HTAC | HYXIPower *RS485_MODBUS RTU Hybrid Inverter Protocol*, V4.1 |
| **Micro ESS (HALO)** | HYX-MS3000AC | HYXIPower *Micro Storage RS485 MODBUS* protocol, V1.0 |

Reads work reliably for both. With **Device Control & Protection** enabled, both families also get the mode buttons, Charge/Discharge Power numbers, the Battery Dispatch Control switch, and the [[Local Energy Manager]] — the HALO included, since the cloud-API permission restriction above doesn't apply on a wired connection. Control writes are documented but not all hardware-confirmed; full per-register provenance lives in [`docs/modbus-provenance.md`](https://github.com/Veldkornet/ha-hyxi-cloud/blob/main/docs/modbus-provenance.md).

---

## 🆕 Support for New Devices

To support other devices, we need to know what data each device provides. Built-in DEBUG logging displays this, even for devices that haven't been tested yet.

Sample log snippet (serial numbers and other identifiers are masked automatically):
```
2026-10-15 19:33:38.239 DEBUG (MainThread) [custom_components.hyxi_cloud.sensor] HYXI Processing Device 3f1a9c2e (Normalized Type: hybrid_inverter). Metrics: {'batSn': '8b04d7e1', 'totalE': '2632.9', 'pv2i': '0.0', 'tinv': '28', 'deviceSn': '3f1a9c2e', 'batV': '528.8', 'pbat': '600.0', 'pv1p': '0.0', 'ph1Loadp': '314.0', 'pv1v': '119.1', 'collectTime': '1772044350', 'acE': '6.4', 'f': '50.01', 'pv1i': '0.0', 'gridP': '0.0', 'batDisCharge': '5.6', 'parentSn': 'c27e5a90', 'acP': '676.0', 'ph2Loadp': '368.0', 'batSoh': '98', 'pv2p': '0.0', 'batSoc': '95', 'batP': '740.0', 'ppv': '0.0', 'ph3Loadp': '0.0', 'batI': '1.4', 'batCharge': '10.7', 'deviceState': '1', 'vbus': '743.2', 'pv2v': '119.4'}
```

### 🪲 Enabling DEBUG Logging
1. Go to **Settings > Devices & Services**.
2. Find the HYXI integration card.
3. Click the three vertical dots (⋮) in the bottom right corner of that card.
4. Select **Enable debug logging**. _A small "bug" icon appears on the card while it's active._
5. Click the three vertical dots (⋮) next to the HYXI configuration entry and select **Reload**.
6. Wait 5–10 minutes to let the integration complete at least one or two fetch cycles.
7. Go back to the same menu and click **Disable debug logging** — Home Assistant will prompt you to save the log file.
   _The file is Home Assistant's **full** log, not just this integration's. Before sharing it, keep only the lines that mention `hyxi` and check them: other integrations' lines may hold addresses, tokens or other personal data._
8. Alternatively, find the logs under **System > Logs** (you may need **Show raw logs** from the three-dot menu to see them).

_If you don't see "Enable Debug Logging," check that your user profile has Advanced Mode enabled (below)._

### 💪 Enable Advanced Mode
* Click your profile name (the circle at the bottom of the left sidebar).
* Scroll to **Advanced Mode** and toggle it on.
* Go back to the integration card and check the three dots again.
