# Available Sensors

The **HYXI** integration discovers sensors dynamically based on your hardware and connection type ([[Supported Devices]]) — nothing here is a fixed set every install gets. The integration currently ships **154 sensor entities plus 5 binary sensors**, so this page groups them by category with the most useful ones per group, rather than listing all 154 — the full definitive list is always in [`strings.json`](https://github.com/Veldkornet/ha-hyxi-cloud/blob/main/custom_components/hyxi_cloud/strings.json) in the repo, or just browse **Settings > Devices & Services > HYXI > (your device) > \_\_ entities**.

### A note on entity IDs

There's no fixed `sensor.hyxi_xxx` ID scheme. This integration uses Home Assistant's "has entity name" model — your entity IDs are generated from **your device's name** plus the sensor's name. For example, an inverter device named `Hybrid Inverter` with the "Battery State of Charge" sensor becomes `sensor.hybrid_inverter_battery_state_of_charge`. If you rename the device in Home Assistant, new entity IDs follow.

---

### ☀️ Solar / PV Production
Solar Power, PV Power, PV1–PV4 Voltage/Current/Power (per-string), PV Voltage, Yield Today (PV), Energy Today, Total Energy Yield (and Yield B/C on multi-MPPT devices), PV Quantity, and (on systems with microinverters) Microinverters Total AC Power / Total Daily Yield.

### 🔋 Battery & BMS
State of Charge, Power (several variants depending on device: raw, EMS-reported), Voltage, Current, State of Health, Pack Temp, Max/Min Cell Voltage & Temperature, Max Charging/Discharging Current, BMS State, Operating Status, Battery Alarms 1–3, Capacity (kWh and Ah), Nominal Capacity, Pack Count, Max Charge/Discharge Limit, Charge/Discharge Voltage/Current/Power, LLC Bus Voltage.

**Battery energy:** **Total Battery Charge / Discharge** are the lifetime counters — the pair to put on the Energy Dashboard (see [[Energy Dashboard Setup]]). The integration also builds **Battery Charge/Discharge Today / This Week / This Month / This Year** from those counters (local-midnight reset, restart-safe; Today and This Month enabled by default, Week and Year opt-in). On a Hybrid over [[Local Modbus RS485]] the *Today* figures come straight from the inverter's own daily register block so they match the HYXI app exactly. The older `…_totalechg` / `…_batcharge` duplicate sensors were removed in favour of this one canonical pair — repoint any dashboard cards that used them.

### 🏠 Grid & Load
Home Load, Grid Import/Export (instantaneous), On-grid Power/Reactive Power/Power Factor/Apparent Power, On-grid Frequency, Grid Frequency, Grid Status/Mode/Connection Status, Phase 1/2/3 Voltage/Current/Power (both grid-side and load-side), Off-grid (backup) Frequency/Power/Voltage/Current on systems with a backup output, Total Grid Import/Export Energy, Grid Import Energy Today, Reactive Power.

### 🌡️ System & Status
Internal/AC-side/DC-side/Ambient/Boost/DSP Temperature, Bus Voltage, Rated Power/Voltage/Frequency, Device State/Type, Inverter Status, Fault Status, Run Command, Operating Mode, Insulation Resistance, Leakage Current, Self-test Status, Switch Status, Meter Online, Connected Devices (child device count), AC Energy/Power/Voltage.

### 📡 Connectivity & Cloud Diagnostics
Connection Status *(binary)*, Active Problems *(binary)*, Data Collection Time, Last Cloud Sync, Integration Last Updated — see [[Troubleshooting]] for how to read these three together — plus Wi-Fi Signal Strength/Quality, Wi-Fi Module Software, Application Software, Control Software (Master/Secondary), Communication Mode, Connection Type (Cloud vs. Modbus), Real-Time Subscription Status, Work Mode *(binary)*, Last Sent Mode.

### 🔋 Energy Manager (Beta)
EM Decision, EM Last Action, EM Status, Battery Energy Available, Hours Until Sunrise/Sunset, P1 Average Power, plus Night Mode Active and High Load Detected *(binary)*. Only created if you've enabled the Energy Manager — see [[Local Energy Manager]] for the full entity reference.

---

### 🔧 Controls (switches, numbers, buttons)
Separate from the read-only sensors above: mode buttons, peak shaving, charge/discharge power targets, SOC protection thresholds, the Battery Dispatch Control switch and Refresh Settings button (Modbus), microinverter controls, and Energy Manager parameters are all their own entity domains (`switch`, `number`, `button`), hidden by default until you enable **Device Control & Protection**. Battery controls and the Energy Manager need a [[Local Modbus RS485]] entry; a cloud entry only gets the microinverter controls. There's also a `hyxi_cloud.set_battery_mode` action for automations. See [[Device Control]] for the full controlId mapping per device type, and [[Local Energy Manager]] for that feature's specific controls.
