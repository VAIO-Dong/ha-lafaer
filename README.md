# ha-lafaer

English | [简体中文](README.zh-CN.md)

Manage Lafaer LWR01 and LWR02 presence sensors directly from Home Assistant.
View readings, control the LED, and fine-tune detection from a dedicated sidebar
panel.

## Features

- Discover, take over, rename, and manage supported sensors.
- View presence, illuminance, battery level, and device information.
- View temperature and humidity on LWR02, or power source on LWR01.
- Adjust detection mode, sensitivity, presence timeout, and low-light reporting,
  depending on the model.
- Configure LWR02 radar distance segments and thresholds with live energy charts.
- Run radar self-learning, identify a device, and reset settings.
- View debug information and optionally record logs.
- English, Simplified Chinese, and Traditional Chinese, following your Home
  Assistant language. Other languages fall back to English.

This is a configuration and status panel. It does **not** provide continuously
updated entities for dashboards or automations. Continue using your Matter
integration for those features where supported by the device. Firmware updates
are not included.

## Requirements

- Home Assistant with support for custom integrations. The declared minimum
  version is **2024.12.0**; using a current supported release is recommended.
- Lafaer **LWR01** or **LWR02**, already connected to a Thread network.
- A **Thread Border Router** and IPv6 connectivity from Home Assistant to the
  sensor. Automatic discovery also requires mDNS access.

The integration does not add devices to a Thread network. Your phone or browser
does not need to be near the sensor; connectivity from Home Assistant is what
matters.

<!-- ha-marketplace:exclude-start -->

## Installation

### Marketplace (Home Assistant 2026.11 or later)

1. Open [Lafaer in your Home Assistant Marketplace](https://my.home-assistant.io/redirect/marketplace_repository/?owner=VAIO-Dong&repository=ha-lafaer&category=integration), or go to **Settings → Marketplace → Add from link** and enter `https://github.com/VAIO-Dong/ha-lafaer`.
2. Connect GitHub if prompted, then open **Lafaer** and select **Install**.
3. Complete the integration setup when it opens, or follow
   [Set up Lafaer](#set-up-lafaer). Restart Home Assistant if Marketplace asks
   you to.

If you use HACS, upgrading Home Assistant to 2026.11 or later automatically
carries over your Lafaer installation and custom repository. Manage subsequent
updates in Marketplace.

### HACS (Home Assistant 2024.12 through 2026.10)

1. Open HACS and select **Custom repositories** from its menu.
2. Add `https://github.com/VAIO-Dong/ha-lafaer` with type **Integration**.
3. Find **Lafaer** and download it.
4. Restart Home Assistant and follow [Set up Lafaer](#set-up-lafaer).

### Manual installation

1. Download the source code from the
   [latest release](https://github.com/VAIO-Dong/ha-lafaer/releases/latest).
2. Copy `custom_components/lafaer` into your Home Assistant configuration
   directory. The resulting path should be
   `/config/custom_components/lafaer/manifest.json`.
3. Restart Home Assistant and follow [Set up Lafaer](#set-up-lafaer).

To update, use Marketplace or HACS, or replace the files if you installed
manually. Then restart Home Assistant and refresh your browser.

<!-- ha-marketplace:exclude-end -->

## Getting started

### Set up Lafaer

To set up Lafaer after installation, open **Settings → Devices & services →
Add integration**, search for **Lafaer**, and complete setup. Open **Lafaer** in
the sidebar.

### Add a sensor

The device list separates managed sensors from newly discovered devices.
Choose **Take over** to add a sensor, or **Scan** to search again. Manual
takeover is available in the top-right menu.

> **App management and Home Assistant management are mutually exclusive.**
> A sensor can store only one management key. Taking it over replaces the App
> key, so the App can no longer manage it. Pairing through the App again
> invalidates Home Assistant's key.

Saved devices and discovery history appear immediately. New discoveries appear
as the scan progresses, so you can open or take over a device without waiting
for the scan to finish. Multiple open panels share the same scan.

**Discovered** means the device's service was found, not that a management
connection has succeeded. **Not found this time** is shown only after a complete
scan. Check **Last seen** if a discovered device cannot be opened.

An **ICD** badge identifies a sensor detected in Matter long idle time (LIT)
mode. Hover over or tap the badge for details. The sensor may be asleep, making
connections slower or causing a timeout. Briefly press its button to wake it,
then try connecting again. No badge does not necessarily mean a device is not ICD.

Managed devices can be renamed or removed directly from the list, even when
offline. Removal clears only this integration's local management record and
cached discovery; it does not reset the sensor or remove it from Matter.

Devices not found in the latest scan appear under the collapsed **Discovery
history** section. Remove individual discovery records or use **Clear history**
to clear all historical records, keeping managed devices and current discoveries.
Removed discoveries can appear again when found in a later scan.

![Managed and discovered sensors](assets/screenshots/device-list.png)

### View readings and control a device

Open a managed sensor to see its information and current readings.

| Model | Readings |
| --- | --- |
| LWR01 | Presence, illuminance, power source, and battery level when available |
| LWR02 | Presence, illuminance, temperature, humidity, and battery level |

The overview also provides the LED switch, **Identify Device**, and
**Advanced Settings**. Use the edit icon beside the name to rename the device
in this panel.

![Device information, readings, and controls](assets/screenshots/device-overview.png)

### Adjust detection

Open **Advanced Settings** to change the available device and detection
settings. On LWR02, PIR-only mode shows infrared settings, radar-only mode shows
radar settings, and hybrid mode provides both.

Expand **Radar advanced settings** to configure distance segments and energy
thresholds. Click a distance segment to enable or disable detection in that
segment. In the charts, bars show current energy and horizontal lines show
configured thresholds.

Selecting a sensitivity preset fills the corresponding thresholds. Editing a
threshold changes the selection to **Custom**. Use the **Save** button for the
settings group to apply changes.

<details>
<summary>View infrared and radar settings</summary>

<img src="assets/screenshots/radar-settings.png" alt="Infrared settings, radar distance segments, and energy thresholds" width="800">

</details>

Screenshots show LWR02. Available settings vary by model and firmware.

## Important notes

- **Battery use:** the panel connects only when needed for management. Hiding the
  browser tab pauses updates; after one minute, an unused connection is closed.
  Returning may take a few seconds to reconnect.
- **Self-learning:** after starting, leave the detection area within the
  30-second countdown. Wait for the completion notification before adjusting
  settings.
- **Energy charts:** presence-hold energy can take time to appear while the
  radar is running.
- **Reset radar parameters** takes effect immediately. Device removal and
  factory reset are available in the top-right menu and require confirmation.
- Removing a device from this panel does not remove it from your Matter
  controller.
- This is a custom integration. Check detection behavior after changing
  settings before relying on it for important automations.

## Troubleshooting

**The sidebar entry is missing:** make sure you added the integration after
installing its files. Restart Home Assistant and refresh your browser.

**No devices are found:** check that mDNS discovery can reach Home Assistant,
especially across VLANs or container networks.

**A device is found but cannot connect:** check Home Assistant's IPv6 route to
the sensor and access to UDP port **5683**. Being reachable from another Matter
controller does not guarantee it is reachable from Home Assistant. Also check
whether the App has taken over management again.

**Need help with an error?**

1. In **Settings → Devices & services → Lafaer**, enable debug logging from the
   integration menu.
2. Reproduce the issue, then disable debug logging to download the log.
3. Open a [GitHub issue](https://github.com/VAIO-Dong/ha-lafaer/issues) with your
   Home Assistant and integration versions, sensor model and firmware, steps
   to reproduce, and relevant logs.

Logs are available under **Settings → System → Logs → Home Assistant Core**.
The panel's top-right menu also offers a **Debug** view, and persistent recording
can be enabled in the integration options.

Review attachments before posting. Do not share passwords, management keys,
tokens, or your full Home Assistant configuration.

## License and trademarks

The integration code is licensed under [Apache-2.0](LICENSE).
Lafaer and Home Assistant names and trademarks belong to their respective owners
and are used here to identify compatible products. This project's license does
not grant rights to those trademarks.
