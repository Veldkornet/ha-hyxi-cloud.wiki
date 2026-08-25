# Installation Guide

There are two ways to install the Hyxi Cloud integration. Using HACS is highly recommended as it handles updates and dependencies automatically.

## Method 1: HACS (Recommended)

### Step 1: Add Custom Repository
1. Open **Home Assistant**.
2. Go to **HACS** > **Integrations**.
3. Click the **three dots** in the top right corner and select **Custom repositories**.
4. Paste your repository URL: `https://github.com/Veldkornet/ha-hyxi-cloud`
5. Select **Integration** as the category and click **Add**.

### Step 2: Install
1. Click **Explore & Download Repositories** in the bottom right.
2. Search for **HYXI**.
3. Click **Download**.
4. **Restart Home Assistant.**

_Want an upcoming feature before it reaches stable? See [Trying Upcoming Features (Beta Channel)](https://github.com/Veldkornet/ha-hyxi-cloud#trying-upcoming-features-beta-channel) in the README._

---

## Method 2: Manual Installation

1. Download the latest [Release](https://github.com/Veldkornet/ha-hyxi-cloud/releases).
2. Extract the `custom_components/hyxi_cloud/` folder from the zip file.
3. Using SFTP or Samba, copy that folder into your Home Assistant `/config/custom_components/` directory.
4. Your structure should look like this:
   `/config/custom_components/hyxi_cloud/__init__.py`
5. **Restart Home Assistant.**

---

## Configuration

Once installed and restarted, go to **Settings** > **Devices & Services** > **Add Integration** and search for **HYXI**. Setup opens with a choice of **transport**:

| Transport | Needs | Best for |
| :--- | :--- | :--- |
| **HYXI Cloud** (default) | An Open API Access Key + Secret Key | Most users — multi-device discovery, real-time push, remote access |
| **Local Modbus (RS485)** | A wired RS485 connection (USB adapter or TCP gateway) to one inverter | No account/internet dependency, faster polling — see [[Local Modbus RS485]] for its own setup steps |

The rest of this page covers the **HYXI Cloud** path.

### Getting your Access Key and Secret Key

```
Important: This integration does NOT use your HYXi mobile app email/password to log in.
It authenticates with Open API credentials instead.
```

1. Log in to the [HYXIPower Developer Platform](https://open.hyxicloud.com/#/quickStart) using the **same email address** your devices are registered to in the HYXi app.
2. Create an **Application** to generate an **Access Key (AK)** and **Secret Key (SK)**.

### Adding the integration

1. Go to **Settings** > **Devices & Services**.
2. Click **Add Integration** in the bottom right and search for **HYXI**.
3. Leave the transport as **HYXI Cloud (online account)**.
4. Enter:
   * **Access Key**
   * **Secret Key**
   * **Region** — Europe, North America, or China, matching where your HYXi account is registered.
5. Click **Submit**.

The integration will automatically discover your inverter and all associated sensors. See [[Supported Devices]] for what to expect per device type, and [[Available Sensors]] for the entities it creates.

Optional features (adjustable later under **Configure** on the integration card) include polling interval, device control, real-time push subscriptions, and the Energy Manager — see the README's [Optional Features](https://github.com/Veldkornet/ha-hyxi-cloud#optional-features-options-flow) section for the full list.
