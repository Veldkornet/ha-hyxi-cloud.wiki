# 🔋 Energy Manager Standalone (Beta)

The **Energy Manager Standalone** is an automated battery control engine that runs a 15-second decision loop inside Home Assistant. It reads your P1 smart meter, solar production, battery SOC, and (optionally) a solar forecast to automatically manage your inverter's operating mode — charge, discharge, self-consume, or idle.

This is the **Standalone** engine: it decides locally from real-time sensor data and rules you configure. A future **Day Ahead** engine (optimizing against dynamic energy prices) is planned separately.

> **It builds on top of Battery Protection, not instead of it.** SOC minimum/maximum limits are read from the existing protection number entities and are always respected.

## Prerequisites

* **Enable Device Control & Protection** turned on first (integration **Configure** menu).
* A **P1 smart meter** entity (a power sensor) already set up in Home Assistant.

## Enabling it

1. **Settings** > **Devices & Services** > **HYXI** > **Configure**.
2. Enable **Device Control & Protection** and save.
3. Re-open **Configure** — **Enable Energy Manager Standalone (Beta)** is now visible.
4. Enable it and set:
   * **P1 Smart Meter** — your grid power sensor (required).
   * **Inverter to Control**.
   * Optionally: solar forecast entities (works with [Forecast.Solar](https://www.home-assistant.io/integrations/forecast_solar/) or [Solcast](https://github.com/BJReplay/ha-solcast-solar)), and a manual battery capacity override.
5. Save. The Energy Manager is still **off** at this point — you must also turn on the **Energy Manager** switch entity. Night Mode, High Load Assist, and Export Limiting are each separate switches, off by default, enabled individually.

## Decision priorities

Every 15 seconds, the engine checks these in order — the first match wins:

| Priority | Condition | Action |
| :--- | :--- | :--- |
| 1. Emergency Low SOC | SOC below minimum | Charge from solar, or grid if allowed, else idle |
| 2. Over-Max SOC | SOC above maximum | Forced discharge |
| 2b. Export Limiting | Grid export over the configured max (single-phase only, switch must be on) | Charge battery to absorb it, or curtail PV if the battery's full |
| 3. High Load Assist | Home load over threshold (switch must be on) | Battery assist, if it won't drain below the night reserve — otherwise idle |
| 4. Night Mode | Nighttime (switch must be on) | Self-consume, or idle once at the SOC minimum |
| 5. Solar Optimization | Solar producing, battery below max | Smart-charge from solar, tuned to keep grid import/export near zero |
| Default | None of the above | Self-consume |

Full formulas (night SOC target, export-limiting thresholds, solar charge entry/exit logic) are in the README's [Energy Manager Standalone](https://github.com/Veldkornet/ha-hyxi-cloud#energy-manager-standalone-beta) section — this page covers the shape of it, that one is the exact reference.

## Entity reference

All Energy Manager entities live on a virtual **Energy Manager** device linked to your inverter.

**Switches** (all default OFF):

| Entity | Purpose |
| :--- | :--- |
| Energy Manager | Master on/off for the decision loop |
| Night Mode | Night self-consume + battery preservation |
| High Load Battery Assist | Battery assist during high home loads |
| Export Limiting | Cap grid export by charging the battery (single-phase only) |
| Grid Charge Allowed | Allow grid charging during low-SOC emergencies (lives on the inverter device) |

**Sensors:**

| Entity | Purpose |
| :--- | :--- |
| EM Decision | Active decision label (e.g. `solar_charge`, `night_self_consume`) |
| EM Last Action | Last mode command sent, e.g. `charge @ 2500W` |
| EM Status | `running`, `stopped`, `disabled`, `cooldown`, `dry_run`, or `error` |
| Battery Energy Available | Usable energy above the SOC minimum (Wh) |
| Hours Until Sunrise / Sunset | From `sun.sun` |
| P1 Average Power | Rolling average of P1 meter readings |

**Binary sensors:** Night Mode Active, High Load Detected.

**Key number parameters** (all tunable, defaults in parentheses): High Load Threshold (6500W), Max Charge/Discharge Power (5000W), Min Solar for Charge (1000W), Night Buffer (5%), Avg Night Consumption (400W, auto-updates hourly), Max Grid Export (0W). The README has the full table with ranges for all ~15 parameters.

**Events:** fires `hyxi_em_mode_changed` on every mode change (`sn`, `mode`, `power`, `previous_mode`, `decision`, `dry_run`) — usable in automations, e.g. to log or notify on mode switches.

## More detail

* [README: Energy Manager Standalone](https://github.com/Veldkornet/ha-hyxi-cloud#energy-manager-standalone-beta) — full parameter tables, exact formulas, and worked examples (this page is a summary of it).
* [[Available Sensors]] for the rest of the integration's entities.
* [[Troubleshooting]] if `EM Status` shows anything other than `running` when you expect it to be active.
