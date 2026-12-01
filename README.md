# Binx Device Manager

Fast, lightweight native C++/Qt6 control center for configuring Logitech gaming mice on Linux — with no heavy background services.

![Binx Device Manager — Device Overview](screenshots/01-device-overview-top.png)

## Key Features
- **DPI & Sensor Control:** Adjust DPI stages, active DPI, and USB polling rate (125–1000 Hz) with live hardware preview.
- **Onboard Hardware Profiles:** Read, edit, back up, and safely flash profiles directly to your mouse's onboard memory.
- **Interactive 2D Mouse Diagrams:** Top and side views for intuitive button remapping.
- **RGB Lighting & Freestyle Animations:** Customize RGB lighting effects, including 8-zone Freestyle timeline animations on supported models (such as G502 X PLUS).
- **PC Macros:** Built-in macro recorder and background trigger listener.
- **Multi-Language Interface:** Supports Danish, English, and more.

## Screenshots

| Side-View Mapping & RGB Lighting | 8-Zone Freestyle RGB Editor |
| :---: | :---: |
| ![Side View and RGB Lighting](screenshots/04-device-overview-side-rgb.png) | ![8-Zone Freestyle RGB Editor](screenshots/02-rgb-freestyle.png) |

| Macro Recorder |
| :---: |
| ![Macro Recorder](screenshots/03-macro-recorder.png) |

## Supported Mice
- **Logitech G502 X Series:** G502 X, G502 X LIGHTSPEED, G502 X PLUS
- **Logitech G502 HERO / Proteus Spectrum / HERO LIGHTSPEED**
- **Logitech G305 / G304 LIGHTSPEED Wireless**
- **Logitech G203 / G102 LIGHTSYNC & Prodigy**
- *More Logitech mice and keyboards coming in future releases.*

## Hardware Permissions (Linux udev)
To allow non-root access to Logitech HID++ devices (`/dev/hidraw*`) and PC macros (`/dev/uinput`), install the udev rules once:

```bash
printf 'ACTION=="add|change", KERNEL=="hidraw*", ATTRS{idVendor}=="046d", TAG+="uaccess", MODE="0666"\nACTION=="add|change", KERNEL=="event*", SUBSYSTEM=="input", ATTRS{idVendor}=="046d", TAG+="uaccess", MODE="0666"\nKERNEL=="uinput", SUBSYSTEM=="misc", TAG+="uaccess", MODE="0666", OPTIONS+="static_node=uinput"\n' | sudo tee /etc/udev/rules.d/70-logitech-hidpp.rules >/dev/null && sudo udevadm control --reload-rules && sudo udevadm trigger
```

## Feedback & Bug Reports
Use **Help → Report a bug / Send feedback** inside the app, or email `binx1230@outlook.dk`.

## License
Proprietary Freeware — see [LICENSE](LICENSE) for full terms.
