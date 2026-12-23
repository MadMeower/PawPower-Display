# Paw Power Display

[Paw Power home](https://pawpower.cat-fi.com/) · [Battery](https://github.com/MadMeower/PawPower) · [Tracer](https://github.com/MadMeower/PawPower-Tracer) · **Display** · [Website](https://github.com/MadMeower/PawPower-Web)

[![Buy Donut a treat](https://img.shields.io/badge/Buy_Donut_a_treat-FFCC75?style=for-the-badge)](https://catscifi.com/#treats)

Monitor a WonVon/Junctek shunt on a Waveshare ESP32-S3-Touch-LCD-4.3B-BOX. The touchscreen, SD history and local browser dashboard run on the board. The optional server is separate.

[Download the Display source ZIP](https://github.com/MadMeower/PawPower-Display/archive/refs/heads/main.zip) · [Original module documentation](https://github.com/MadMeower/PawPower/tree/95f1fe673eb66c9c5e274de46e5f13201d132684/modules)

![Local dashboard using sample battery readings](dashboard.jpg)

*The screenshot shows the browser dashboard with sample data. The physical display uses a separate touchscreen layout.*

## Set up the project

1. Extract the ZIP. Keep PawPower-Display.yaml alongside pawpower_shared, pawpower_common and cloud_upload. Keep all three folders even for local use.
2. Copy secrets.yaml.example to secrets.yaml for a new setup. For an existing setup, merge the required keys into your own file. Supply your Wi-Fi and web credentials and a unique display_api_key. Leave the optional upload placeholders alone for local use.
3. Open PawPower-Display.yaml in ESPHome Device Builder. The source specifies ESPHome 2026.10.2 or newer. Review the board, battery profile and time zone for your equipment. Validate and compile before installing.
4. After installation, find the board on your router’s DHCP list and open its local web address.

## Hardware and connections

~~~text
Battery shunt  ── RS-485 ──  Waveshare Display  ── CAN ──  Inverter
                                  │
                               Wi-Fi
                                  │
                            Local browser
~~~

| Interface | TX GPIO | RX GPIO |
| --- | --- | --- |
| RS-485 | 44 | 43 |
| CAN | 15 | 16 |

These are firmware GPIO assignments, not connector pin numbers. See [panel configuration](pawpower_shared/display-hardware.yaml) and the [original setup and control notes](https://github.com/MadMeower/PawPower/blob/95f1fe673eb66c9c5e274de46e5f13201d132684/modules/README.md#shunt-and-inverter-controls) before using the bridge.

## Source notes

This standalone edition packages the Display files from [PawPower commit 95f1fe6](https://github.com/MadMeower/PawPower/commit/95f1fe673eb66c9c5e274de46e5f13201d132684). No firmware behavior was changed. No precompiled binary is included. This extraction has not been tested on hardware. Cloud uploads default to off for new installations. A device may restore a previously saved choice.

The software is free. Donut’s optional treat button supports Dave’s Cat-Fi books.
