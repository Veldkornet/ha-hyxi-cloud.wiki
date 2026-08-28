# 🔧 Device Control

The integration can write control commands to compatible inverters — operating-mode buttons, charge/discharge power targets, peak shaving, battery-protection thresholds, and micro-inverter controls — over the HYXI Cloud API. The automated [[Local Energy Manager]] is built on top of these controls.

> **Controls are opt-in.** To stop Home Assistant fighting an external device manager or a grid-curtailment schedule, every control entity (mode buttons, power numbers, switches) is hidden until you turn it on:
>
> 1. **Settings → Devices & Services → HYXI → Configure**.
> 2. Tick **Enable Device Control & Protection** and save.
> 3. The integration reloads and the control entities appear.

Controls are scoped per device type — each device only gets the controls it actually supports.

## Hybrid Inverter / All-in-One

The HYXI API defines these controls by **phase type** (Single-Phase / Three-Phase). The integration auto-detects the phase type and exposes the matching set:

| Phase | Controls | controlId |
| :--- | :--- | :--- |
| **Three-Phase** | Operating Mode buttons — Idle / Charge / Discharge / Self-Consumption | 1062–1065 |
| **Three-Phase** | Target Charge / Discharge Power | — |
| **Single-Phase** | Peak Shaving buttons — Turn Off / Force Charge / Force Discharge / Stop / Hold | 1021 |
| **Single-Phase** | Frequency Control — Enable / Disable | 1020 |

### Phase detection

Determined in priority order:

1. **Model-name suffix** — `-HT` / `-HTA` / `-ET` → Three-Phase; `-HS` / `-LS` → Single-Phase.
2. **Runtime metrics** — phase-power keys (`ph2Loadp` / `ph3Loadp` / `ph2p` / `ph3p`) or a non-zero phase 2/3 voltage (`ph2v` / `ph3v`) → Three-Phase.

> If the phase type can't be determined from either the model name or runtime metrics, **no control entities are created** — a safety measure to avoid sending unsupported commands. If you think your device should have controls, open a [GitHub issue](https://github.com/Veldkornet/ha-hyxi-cloud/issues) with the model number.

## Micro Inverter

| Control | controlId |
| :--- | :--- |
| Power On / Off | 3011 |
| Power Limit (0–100 %) | 3012 |
| Restart | 3013 |

## Micro ESS (HALO) — unsupported controls

> **Operating Mode / Peak Shaving / Frequency Control (controlIds 1020, 1021, 1062–1065):** not supported. These describe PV–battery interplay (e.g. "PV charges the battery first, shortfall from grid") that assumes the controlled device has its own PV input. AC-coupled Micro ESS units like the HYX-MS3000AC have only AC in/out and battery terminals — no PV/DC input — so these controls don't apply, regardless of device type.
>
> **Power On/Off (controlId 1011):** implemented in code but **currently disabled**. It's the one Energy Storage Control instruction with no PV dependency, so it's architecturally applicable to AC-coupled units — but community testing against a live HYX-MS3000AC found HYXI's API rejects the write with `B003026` ("The current application does not have permission to call this API"), and the HYXI developer portal has no way to request that access (it only issues an AccessKey/SecretKey pair). This is a platform-side restriction. The switch entity is fully built and tested but gated off by `MICRO_ESS_CONTROL_SUPPORTED = False`; it will be re-enabled if HYXI grants control-API access for this device type.

Over **[[Local Modbus RS485]]**, that cloud restriction doesn't apply — HALO gets the same Idle/Charge/Discharge/Self-Consume buttons and charge/discharge power numbers a three-phase cloud device gets, driven by the register map's VPP dispatch block.

## Battery protection

Enabling **Device Control & Protection** also exposes the SOC minimum/maximum protection number entities. These are always respected by the [[Local Energy Manager]] — it manages *within* those limits, never past them.

## See also

* [[Local Energy Manager]] — the automated engine that drives these controls from your P1 meter, solar, SOC, and forecast.
* [[Available Sensors]] — the read-only sensors, separate from these control entities.
* [[Troubleshooting]] — if a control echoes back instead of taking effect.
