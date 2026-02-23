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
2. Search for **Hyxi Cloud**.
3. Click **Download** and select the latest version (v1.0.8 or higher).
4. **Restart Home Assistant.**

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

Once installed and restarted, follow these steps to link your account:

_Ensure you have a developer account and have created an application to obtain an Access Key and Secret Key. See [Step 1 & 2 of the Quick Start Guide](https://open.hyxicloud.com/#/quickStart) for details._

```
Important: Use the same email address that your devices are registered to in the HYXi app.
```

1. Go to **Settings** > **Devices & Services**.
2. Click **Add Integration** in the bottom right.
3. Search for **Hyxi Cloud**.
4. Enter your Hyxi App credentials:
   * **Username:** Your email or phone number.
   * **Password:** Your Hyxi app password.
5. Click **Submit**.

The integration will automatically discover your Inverter and all associated sensors.
