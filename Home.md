# Welcome to the HYXI Integration Wiki

This integration brings data from the HYXIPower inverter platform into Home Assistant — either via the **HYXI Cloud** (your account, any supported device) or a **Local Modbus (RS485)** connection straight to one inverter (no account, no internet dependency).

The [repository README](https://github.com/Veldkornet/ha-hyxi-cloud#readme) is the quick start; **this wiki is the full documentation**.

### 📖 Navigation

* [[Installation Guide]] — install, connect, and the optional features
* [[Supported Devices]] — what works, per device type and transport
* [[Available Sensors]] — the entities the integration creates
* [[Device Control]] — mode buttons, power targets, controlId reference
* [[Local Energy Manager]] — the automated battery engine (Beta)
* [[Real-Time Push]] — webhook push subscriptions
* [[Local Modbus RS485]] — the wired RS485 transport
* [[Local Modbus Troubleshooting]] — wrong device type, sensors stuck at zero, no bus
* [[Energy Dashboard Setup]] — wiring it into HA's Energy Dashboard
* [[Troubleshooting]] — credentials, stale data, diagnostics
