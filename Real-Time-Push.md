# 🔄 Real-Time Push Subscriptions

Instead of waiting for the polling interval, the integration can subscribe to **real-time telemetry and alarm push** from HYXI Cloud. HYXI then pushes data and alarm changes to Home Assistant's webhook endpoint as soon as it receives them.

This is **cloud-only** and **opt-in**.

## Enabling it

1. **Settings → Devices & Services → HYXI → Configure**.
2. Toggle **Enable Real-Time Telemetry & Alarm Push**.
3. Optionally set:
   * **Real-Time Push Rate (s)** — telemetry push rate, default `10`.
   * **Real-Time Push Custom Callback URL** — by default the integration uses the public external URL registered with Home Assistant. If that URL isn't reachable by HYXI Cloud (CGNAT, a custom Nginx proxy, an ngrok / Cloudflare tunnel, …), set a reachable base URL here. **The webhook path must be appended manually.**
4. Save. The integration registers a webhook callback endpoint on your Home Assistant instance and subscribes to HYXI Cloud.

## Diagnostics

Each inverter device gets a **Subscription Status** sensor:

* **State** — `active`, `inactive`, or `error`, depending on subscription health.
* **Attributes** — callback URL, subscriber codes, push rate, last error, and the timestamp of the last received push frame.
* **`known_subscription_codes`** — every subscription code this install has ever registered. This list is **persistent** and survives integration reinstalls (needed for lockout recovery, below).

A stateless **Renew Subscription** button unregisters and re-registers the webhook if it gets stuck.

## Coexistence with polling

You don't need to change or disable the normal polling interval when push is on:

* **Live updates** — a push frame updates your sensors immediately.
* **Poll as heartbeat** — the background poll (default 5 min) still runs, to fetch metrics only available via pull queries (e.g. grid power) and as a fallback.
* **Automatic fallback** — if push frames stop arriving (network disruption, proxy failure, cloud outage), REST polling just carries on.

## Subscription lockouts (`B004002`)

If registration fails with `B004002` ("device serial number has been subscribed to repeatedly"), an orphaned subscription is still registered on HYXI's server. Recovery steps are in [Troubleshooting → Real-Time Push subscription lockouts](Troubleshooting#real-time-push-subscription-lockouts).

## See also

* [[Installation Guide]] — where the option lives, alongside the other optional features.
* [[Troubleshooting]] — lockout recovery and the `hyxi_cloud.cancel_subscription` action.
