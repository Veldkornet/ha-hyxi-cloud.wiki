# Available Sensors

The **Hyxi Cloud** integration automatically discovers sensors based on your hardware (Inverters and Batteries). Below is the standard list of sensors provided for Hybrid Inverter systems.

### ☀️ Solar Production
| Sensor ID | Name | Unit | Description |
| :--- | :--- | :--- | :--- |
| `sensor.hyxi_pv_power` | PV Power | W | Current real-time solar production. |
| `sensor.hyxi_daily_yield` | Daily Yield | kWh | Solar energy produced today. |
| `sensor.hyxi_total_yield` | Total Yield | kWh | Cumulative lifetime solar production. |

### 🔋 Battery Storage
| Sensor ID | Name | Unit | Description |
| :--- | :--- | :--- | :--- |
| `sensor.hyxi_battery_soc` | Battery SoC | % | Current battery state of charge. |
| `sensor.hyxi_battery_power` | Battery Power | W | Real-time flow (+ for charging, - for discharging). |
| `sensor.hyxi_daily_charge` | Daily Charge | kWh | Energy sent to battery today. |
| `sensor.hyxi_daily_discharge` | Daily Discharge | kWh | Energy pulled from battery today. |
| `sensor.hyxi_total_charge` | Total Charge | kWh | Cumulative energy sent to battery. |
| `sensor.hyxi_total_discharge` | Total Discharge | kWh | Cumulative energy pulled from battery. |

### 🏠 Grid & Load
| Sensor ID | Name | Unit | Description |
| :--- | :--- | :--- | :--- |
| `sensor.hyxi_grid_power` | Grid Power | W | Real-time grid flow (+ for import, - for export). |
| `sensor.hyxi_load_power` | Load Power | W | Current total house power consumption. |
