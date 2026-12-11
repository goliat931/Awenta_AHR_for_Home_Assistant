# Awenta HRV for Home Assistant

[![HACS Custom][hacs-badge]][hacs]
[![GitHub Release][release-badge]][releases]
[![HACS validation][hacs-validate-badge]][hacs-validate]
[![hassfest][hassfest-badge]][hassfest]
[![License][license-badge]](LICENSE)

Custom integration for **Awenta** heat recovery ventilators (HRV / recuperators, e.g. Awenta AHR / Awenta PRO) controlled through the Awenta cloud (the same account you use in the Awenta mobile app).

State changes are pushed to Home Assistant in real time over a WebSocket connection – no polling.

🇵🇱 [Polska wersja dokumentacji](README.pl.md)

## Features

| Platform | Entity | Description |
| --- | --- | --- |
| `fan` | *Device name* | On/off and 3 speed levels (33 % / 66 % / 100 %). Remembers the last speed. |
| `select` | Mode | Operating mode: `Recuperation` (heat recovery), `Supply`, `Extract`. |
| `sensor` | Temperature | Temperature measured by the unit (°C). |
| `sensor` | Humidity | Relative humidity measured by the unit (%). |
| `sensor` | Filter time left | Hours left until the filter must be replaced – the same value the Awenta app shows (e.g. `2160 h` = 90 days). Attribute `days_left`. |
| `binary_sensor` | Filter replacement | Turns **on** (problem) when the filter counter reaches 0 – the moment the unit starts blinking red. |

Other highlights:

- **Cloud push** – changes made on the device or in the mobile app appear immediately.
- **Availability** – entities become *unavailable* when the connection to a device is lost, instead of showing stale values.
- **Re-authentication** – if your password changes, Home Assistant asks you to sign in again.
- **Translations** – English and Polish.
- **Multiple devices** – every unit on the account is added as a separate device.

## Requirements

- Home Assistant **2024.11** or newer.
- An Awenta account with the ventilation unit added in the Awenta mobile app.
- Internet access from Home Assistant to `ahr.awenta.pl` (ports 443 and 31990).

## Installation

### HACS (recommended)

[![Open your Home Assistant instance and open this repository inside HACS.][my-hacs-badge]][my-hacs]

1. Click the button above, **or** in Home Assistant open **HACS → ⋮ (top right) → Custom repositories**, add  
   `https://github.com/goliat931/Awenta_AHR_for_Home_Assistant` with type **Integration**.
2. Search for **Awenta HRV** in HACS and click **Download**.
3. Restart Home Assistant.

HACS will notify you about new versions in **Settings → Updates**.

### Manual

1. Download `awenta_ahr.zip` from the [latest release][releases].
2. Unpack it into `<config>/custom_components/awenta_ahr/` (create the folder if needed).
3. Restart Home Assistant.

## Configuration

[![Open your Home Assistant instance and start setting up the integration.][my-config-badge]][my-config]

1. Go to **Settings → Devices & services → Add integration** and search for **Awenta HRV** (or click the button above).
2. Enter the **email** and **password** of your Awenta app account.
3. All ventilation units assigned to the account are discovered automatically.

Configuration is done entirely in the UI – no YAML needed.

## Example automation

Get a notification when the filter must be replaced:

```yaml
automation:
  - alias: "HRV – replace the filter"
    triggers:
      - trigger: state
        entity_id: binary_sensor.recuperator_filter_replacement
        to: "on"
    actions:
      - action: notify.notify
        data:
          message: "Time to replace the filter in the Awenta ventilation unit."
```

Replace `binary_sensor.recuperator_filter_replacement` with your entity ID.

> **Note:** resetting the filter counter after a replacement is done on the device / in the Awenta app. The reset command is not known from the API yet, so the integration does not send it.

## Troubleshooting

Enable debug logging in `configuration.yaml`, restart and reproduce the problem:

```yaml
logger:
  default: warning
  logs:
    custom_components.awenta_ahr: debug
```

Then attach the log to a [GitHub issue][issues].

Alternatively use **Settings → Devices & services → Awenta HRV → ⋮ → Enable debug logging**.

## Removal

1. **Settings → Devices & services → Awenta HRV → ⋮ → Delete**.
2. If installed via HACS: **HACS → Awenta HRV → ⋮ → Remove**, then restart Home Assistant.

## Disclaimer

This is an unofficial, community-maintained integration. It is not affiliated with or endorsed by Awenta. It uses the same cloud API as the official mobile app, which may change without notice. The Awenta name and logo are trademarks of their respective owner.

## Credits

The original project was created by **MateiiK** – if you find it useful you can [buy him a coffee](https://www.buymeacoffee.com/MateiK).

Technical notes about the cloud API: [WEBSOCKET_API.md](WEBSOCKET_API.md).

## License

[MIT](LICENSE)

[hacs]: https://hacs.xyz
[hacs-badge]: https://img.shields.io/badge/HACS-Custom-41BDF5.svg
[release-badge]: https://img.shields.io/github/v/release/goliat931/Awenta_AHR_for_Home_Assistant
[releases]: https://github.com/goliat931/Awenta_AHR_for_Home_Assistant/releases
[hacs-validate-badge]: https://github.com/goliat931/Awenta_AHR_for_Home_Assistant/actions/workflows/validate.yaml/badge.svg
[hacs-validate]: https://github.com/goliat931/Awenta_AHR_for_Home_Assistant/actions/workflows/validate.yaml
[hassfest-badge]: https://github.com/goliat931/Awenta_AHR_for_Home_Assistant/actions/workflows/hassfest.yaml/badge.svg
[hassfest]: https://github.com/goliat931/Awenta_AHR_for_Home_Assistant/actions/workflows/hassfest.yaml
[license-badge]: https://img.shields.io/github/license/goliat931/Awenta_AHR_for_Home_Assistant
[issues]: https://github.com/goliat931/Awenta_AHR_for_Home_Assistant/issues
[my-hacs-badge]: https://my.home-assistant.io/badges/hacs_repository.svg
[my-hacs]: https://my.home-assistant.io/redirect/hacs_repository/?owner=goliat931&repository=Awenta_AHR_for_Home_Assistant&category=integration
[my-config-badge]: https://my.home-assistant.io/badges/config_flow_start.svg
[my-config]: https://my.home-assistant.io/redirect/config_flow_start/?domain=awenta_ahr
