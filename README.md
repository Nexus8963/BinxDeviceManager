# Binx Device Manager

Fast, lightweight native C++/Qt6 control center for configuring Logitech gaming mice on Linux — with no heavy background services.

![Binx Device Manager — Device Overview](screenshots/01-device-overview-top.png)

## Download & Install

Grab the latest release from the [**Releases page**](https://github.com/Nexus8963/BinxDeviceManager/releases/latest):

### Ubuntu / Zorin OS / Linux Mint / Debian (`.deb` — Recommended)
Download [`binx-device-manager_1.0.5_amd64.deb`](https://github.com/Nexus8963/BinxDeviceManager/releases/download/v1.0.5/binx-device-manager_1.0.5_amd64.deb) and double-click it — or install via terminal:
```bash
sudo apt install ./binx-device-manager_1.0.5_amd64.deb
```
> Includes automatic `udev` rules — your mouse and PC macros work immediately after installation with no extra setup.

### Universal Linux — Flatpak (`.flatpak`)
Works on Fedora, Nobara, Arch, SteamOS, Mint, Zorin OS, Ubuntu, and more. Download [`binx-device-manager_1.0.5_x86_64.flatpak`](https://github.com/Nexus8963/BinxDeviceManager/releases/download/v1.0.5/binx-device-manager_1.0.5_x86_64.flatpak) and run:
```bash
flatpak install --user ./binx-device-manager_1.0.5_x86_64.flatpak
flatpak run io.github.nexus8963.BinxDeviceManager
```
*(First-time Flatpak users should also install the one-time udev rules below so the host grants `/dev/hidraw*` and `/dev/uinput` access.)*

### Portable Archive (`.tar.gz`)
Download [`binx-device-manager-1.0.5-beta-linux-x86_64.tar.gz`](https://github.com/Nexus8963/BinxDeviceManager/releases/download/v1.0.5/binx-device-manager-1.0.5-beta-linux-x86_64.tar.gz), extract it, and run `./install.sh`.

## Key Features
- **DPI & Sensor Control:** Adjust DPI stages, active DPI, lift-off distance, and USB polling rate (125–1000 Hz) with live hardware preview.
- **Onboard Hardware Profiles:** Read, edit, back up, and safely flash profiles directly to your mouse's onboard memory.
- **Interactive 2D Mouse Diagrams:** Top and side views for intuitive button remapping and G-Shift layer configuration.
- **RGB Lighting & Freestyle Animations:** Customize RGB lighting effects, custom LED colors, and 8-zone Freestyle timeline animations on supported models (such as G502 X PLUS).
- **PC Macros:** Built-in macro recorder with Simple (hardware-compatible) and Advanced (PC) macro support.
- **Multi-Language Interface:** Full support for 9 languages (Danish, English, German, Swedish, Norwegian, Dutch, French, Spanish, and Finnish) plus live update checking.

## Screenshots

| Side-View Mapping & RGB Lighting | 8-Zone Freestyle RGB Editor |
| :---: | :---: |
| ![Side View and RGB Lighting](screenshots/04-device-overview-side-rgb.png) | ![8-Zone Freestyle RGB Editor](screenshots/02-rgb-freestyle.png) |

| Macro Recorder | Custom LED Color Picker |
| :---: | :---: |
| ![Macro Recorder](screenshots/03-macro-recorder.png) | ![Custom LED Color Picker](screenshots/05-color-picker.png) |

## Supported Mice
- **Logitech G502 X Series:** G502 X, G502 X LIGHTSPEED, G502 X PLUS
- **Logitech G502 HERO / Proteus Spectrum / HERO LIGHTSPEED**
- **Logitech G305 / G304 LIGHTSPEED Wireless**
- **Logitech G203 / G102 LIGHTSYNC & Prodigy**
- *More Logitech mice and keyboards coming in future releases.*

## Hardware Permissions (Linux udev)
The `.deb` package installs these automatically. For Flatpak or manual installs, run this one-time command so non-root users can access Logitech HID++ devices (`/dev/hidraw*`) and PC macros (`/dev/uinput`):

```bash
printf 'ACTION=="add|change", KERNEL=="hidraw*", ATTRS{idVendor}=="046d", TAG+="uaccess", MODE="0666"\nACTION=="add|change", KERNEL=="event*", SUBSYSTEM=="input", ATTRS{idVendor}=="046d", TAG+="uaccess", MODE="0666"\nKERNEL=="uinput", SUBSYSTEM=="misc", TAG+="uaccess", MODE="0666", OPTIONS+="static_node=uinput"\n' | sudo tee /etc/udev/rules.d/70-logitech-hidpp.rules >/dev/null && sudo udevadm control --reload-rules && sudo udevadm trigger
```

## Feedback & Bug Reports
Use **Help → Report a Bug / Send Feedback...** inside the app (automatically pre-fills system & mouse diagnostics), or open an [Issue on GitHub](https://github.com/Nexus8963/BinxDeviceManager/issues).

## License
Proprietary Freeware — see [LICENSE](LICENSE) for full terms.
