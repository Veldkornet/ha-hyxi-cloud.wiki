# 📟 Local Modbus (RS485)

> **In Development.** Telemetry, diagnostics, and settings reads work reliably over both supported families.

As an alternative to the HYXI Cloud API, the integration can talk directly to **one** inverter over RS485 Modbus:

* No developer account, no Access/Secret Key, no internet dependency.
* Polls far faster than the cloud allows.
* Gives access to some settings the cloud API doesn't expose control for.
* Trade-off: only one device (no multi-device discovery, no real-time push, no remote access away from your LAN).

## Supported models

| Family | Models | Register map source |
| :--- | :--- | :--- |
| **Hybrid Inverter** | HYX-H(5\~12)K-HT *(incl. H10K-HT)*, HYX-H(15\~25)K-HT, HYX-H(6\~15)K-HTA, HYX-H(6\~15)K-HTAC | HYXIPower *RS485_MODBUS RTU Hybrid Inverter Protocol*, V4.1 |
| **Micro ESS (HALO)** | HYX-MS3000AC | HYXIPower *Micro Storage RS485 MODBUS* protocol, V1.0 |

Both maps cover live telemetry (grid/off-grid power, PV strings, battery/BMS detail, energy counters), charge/discharge control at the client level, and a first slice of hardware settings (feed-in power limit, VPP minimum SOC on HALO, or max charge/discharge current on Hybrid) exposed as number entities and power on/off/restart buttons on Hybrid.

Every register's provenance — which vendor document it came from, what's confirmed against real hardware vs. inferred, and known caveats — is tracked in [`docs/modbus-provenance.md`](https://github.com/Veldkornet/ha-hyxi-cloud/blob/main/docs/modbus-provenance.md) in the repo. That file is the source of truth if a value looks wrong; this page is just the setup guide.

## Wiring

| Family | Connector | Pins | Serial settings |
| :--- | :--- | :--- | :--- |
| **Hybrid Inverter** | Inverter's COM port (RJ45) | PIN5 = RS485 A, PIN6 = RS485 B | 115200bps, no parity, 8 data bits, 1 stop bit |
| **Micro ESS (HALO)** | Not specified by HYXI's protocol document | *Reported:* PIN7 = RS485 A, PIN8 = RS485 B *(unverified — see below)* | 115200bps, no parity, 8 data bits, 1 stop bit |

> **HALO's connector isn't in HYXI's own protocol document** — it gives only the serial parameters above, no pin numbers, no terminal labels, no connector type. The PIN7/8 assignment above comes from [issue #662](https://github.com/Veldkornet/ha-hyxi-cloud/issues/662#issue-5218550482) and a [matching Home Assistant community post](https://community.home-assistant.io/t/hyxipower-integration/926093/28) — both from the same contributor who supplied the HALO protocol document itself, stating HYXI confirmed the pin assignment to them directly. That's a more trustworthy channel than a random third party, but it's still a relayed claim, not text in the document, and it hasn't been checked against real hardware. Worth trying, but don't treat it as settled; confirm continuity/behavior before trusting it blindly, and don't assume it matches Hybrid's RJ45/PIN5-6 layout either way.

Both families also require a minimum gap between messages before the next one — **Hybrid: >500ms, HALO: >200ms** — which the integration applies automatically once it detects your family, so it's nothing you need to configure, but it's worth knowing if you're troubleshooting timeouts on a slower adapter.

## Setup

You don't need to know your exact inverter family or wire framing ahead of time — the integration probes the bus during setup and detects both automatically.

1. Wire your RS485 adapter to the inverter per the table above.
2. Go to **Settings** > **Devices & Services** > **Add Integration** > **HYXI**.
3. Choose **Local Modbus (RS485, no account)** as the transport.
4. Choose your connection type:
   * **Serial port** — a USB RS485 adapter plugged directly into the Home Assistant host. Enter the device path and baud rate.
   * **Modbus TCP gateway** — an RS485-to-Ethernet adapter. See [Configuring a TCP gateway](#configuring-a-tcp-gateway) below.
5. Enter the **slave address** (unit ID) — 1 is the usual default.
6. Submit. The integration probes the bus, identifies the family, and creates the matching entities.

### Configuring a TCP gateway

If you're using an RS485-to-Ethernet gateway rather than a USB adapter, its serial side needs to match the table above — **115200bps, no parity, 8 data bits, 1 stop bit** for either family. Beyond that:

* **Protocol/mode** — either works, and both are detected automatically: a gateway that speaks native Modbus-TCP/MBAP framing and translates to RTU on the wire (e.g. Waveshare's **"Modbus TCP to RTU"**) is tried first, then a transparent/passthrough gateway that just tunnels raw RTU frames over TCP (e.g. Waveshare's **"Protocol: None"**). You don't need to know which yours is, but if your gateway lets you pick, the MBAP-translating mode gets identified fastest.
* **Port** — 502 is the Modbus-TCP default; use whatever the gateway is actually configured to.
* **Slave/unit ID** — must match the inverter's own Modbus address, not an address you invent for the gateway. Both families default to **1**: Hybrid's address lives in register 3121, HALO's in register 4004 — change it on the inverter/HALO itself first if you need something else.

## Known caveats

* **HALO control works differently locally than in the cloud.** Over the cloud API, HALO's Power On/Off control is implemented but disabled because HYXI's API rejects it for third-party apps (see [[Supported Devices]]). Over local Modbus, that cloud-specific restriction doesn't apply — HALO gets the same mode buttons (Idle/Charge/Discharge/Self-Consume) and charge/discharge power numbers a three-phase cloud device gets, driven by the register map's VPP dispatch block.

## More detail

* [README: Local Modbus (RS485)](https://github.com/Veldkornet/ha-hyxi-cloud#-local-modbus-rs485--in-development) — the canonical description of this feature.
* [`docs/modbus-provenance.md`](https://github.com/Veldkornet/ha-hyxi-cloud/blob/main/docs/modbus-provenance.md) — full per-register source, wiring, and pinout detail.
* [[Available Sensors]] and [[Local Energy Manager]] for what you get once it's connected.
