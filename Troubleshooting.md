# 🛠️ Troubleshooting

## "Invalid Credentials" (AK/SK)
**Important:** This integration does NOT use your mobile app email and password. It requires **Open API Credentials** (Access Key and Secret Key). 
1. Log in to the [HYXiPOWER Developer Platform](https://open.hyxicloud.com).
2. Create an "Application" to generate your **Access Key (AK)** and **Secret Key (SK)**.
3. If you get an "Invalid Auth" error, ensure your application status is "Approved" in the HYXi portal.

## Data not updating
The HYXi Cloud API typically updates every 5–10 minutes. If the app shows new data but Home Assistant doesn't, wait at least 15 minutes before assuming there is an error.

---

## ⏱️ Understanding Data Timestamps

This integration provides three distinct timestamp sensors. Because solar data travels through multiple stages (Inverter → Logger → Cloud → Home Assistant), these sensors help you identify exactly where a delay or connection break is occurring.



### The Three "Hops" of Data

| Sensor Name | Technical Key | Description | What it monitors |
| :--- | :--- | :--- | :--- |
| **Data Collected Time** | `collectTime` | The actual moment the Inverter measured the solar/battery metrics. | **The Hardware:** Tells you if the Inverter is active and communicating with its logger. |
| **Last Cloud Sync** | `last_seen` | The moment the HYXi Cloud servers received the data packet from your home. | **The WiFi/Internet:** Tells you if your Data Logger stick has a stable connection to the internet. |
| **Integration Last Updated** | `integration_last_updated` | The moment Home Assistant successfully fetched data from the HYXi API. | **The API Bridge:** Tells you if your API keys are working and if the HYXi Cloud service is reachable. |

---

### 🔍 Diagnostic Scenarios

If your data feels "frozen" or "stale," compare these three sensors:

#### 🔴 Scenario A: Everything is old
* **Symptoms:** All three sensors show a time from several hours ago.
* **Likely Cause:** The HYXi Cloud API is down, or your **Access Keys** have expired.
* **Fix:** Look for a "Repairs" notification in Home Assistant. Click **Reconfigure** to update your keys.

#### 🟡 Scenario B: Integration is new, but Cloud Sync is old
* **Symptoms:** *Integration Last Updated* says "Just now," but the others are old.
* **Likely Cause:** Home Assistant is talking to the cloud fine, but the cloud hasn't heard from your home. 
* **Fix:** Check your Data Logger (WiFi/Ethernet stick). Ensure your home internet is working and the stick has a green "Link" LED.

#### 🔵 Scenario C: Cloud Sync is new, but Collected Time is old
* **Symptoms:** The cloud is receiving packets, but the data inside them is old.
* **Likely Cause:** Communication break between the Inverter and the Logger.
* **Fix:** Check the RS485/USB connection between the stick and the inverter. *Note: Data may also pause if the inverter is in "Deep Sleep" at night.*

---

### 📊 Dashboard Tips
Add these three sensors to a **History Graph** card. In a healthy system, all three lines should track closely together. This allows you to spot "latency" at a glance!