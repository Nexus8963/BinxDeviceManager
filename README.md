![Binx Device Manager — Logitech Gaming Gear Control for Linux](screenshots/banner.png)

# Binx Device Manager

Fast, lightweight native C++/Qt6 control center for configuring **Logitech gaming mice and keyboards** on Linux — with no heavy background services.

![Binx Device Manager — Device Overview](screenshots/01-device-overview-top.png)

## Download & Install

Grab the latest release from the [**Releases page**](https://github.com/Nexus8963/BinxDeviceManager/releases/latest):

### Ubuntu / Zorin OS / Linux Mint / Debian (`.deb` — Recommended)
Download [`binx-device-manager_1.0.6_amd64.deb`](https://github.com/Nexus8963/BinxDeviceManager/releases/download/v1.0.6/binx-device-manager_1.0.6_amd64.deb) and double-click it — or install via terminal:
```bash
sudo apt install ./binx-device-manager_1.0.6_amd64.deb
```
> Includes automatic `udev` rules — your mouse, keyboard, and PC macros work immediately after installation with no extra setup.

### Universal Linux — Flatpak (`.flatpak`)
Works on Fedora, Nobara, Arch, SteamOS, Mint, Zorin OS, Ubuntu, and more. Download [`binx-device-manager_1.0.6_x86_64.flatpak`](https://github.com/Nexus8963/BinxDeviceManager/releases/download/v1.0.6/binx-device-manager_1.0.6_x86_64.flatpak) and run:
```bash
flatpak install --user ./binx-device-manager_1.0.6_x86_64.flatpak
flatpak run io.github.nexus8963.BinxDeviceManager
```
*(First-time Flatpak users should also install the one-time udev rules below so the host grants `/dev/hidraw*` and `/dev/uinput` access.)*

### Portable Archive (`.tar.gz`)
Download [`binx-device-manager-1.0.6-beta-linux-x86_64.tar.gz`](https://github.com/Nexus8963/BinxDeviceManager/releases/download/v1.0.6/binx-device-manager-1.0.6-beta-linux-x86_64.tar.gz), extract it, and run `./install.sh`.

> **Note on Snap:** The Snap Store release is temporarily paused while `snapd` adds proper desktop `/dev/hidraw*` support under strict confinement. Use `.deb`, `.flatpak`, or `.tar.gz` in the meantime.

## Key Features
- **DPI & Sensor Control:** Adjust DPI stages, active DPI, Sniper DPI Shift, Lightforce switch mode, and USB polling rate (125–1000 Hz) with live hardware preview.
- **Interactive 2D Mouse & Keyboard Diagrams with Live RGB:** Top and side mouse views plus full keyboard view with real-time 30 FPS RGB lighting preview directly on the hardware graphic.
- **Logitech G815 Keyboard Control:** Per-Key Freestyle RGB painting, reactive Ripple & Starlight effects, programmable G1–G5 macro keys, physical M1–M3 profile & MR live macro recording sync, brightness, and Game Mode key locking.
- **8-Zone Freestyle & Animation Studio:** Design custom LED colors and keyframe timeline animations for supported models such as G502 X PLUS, and play live or flash directly to mouse memory.
- **Onboard Hardware Profiles:** Read, edit, back up, and safely flash profiles directly to your mouse's onboard memory.
- **PC Macros:** Built-in macro recorder with Simple (hardware-compatible) and Advanced (PC) macro support.
- **Multi-Language Interface & Built-in Manual:** Full support for 9 languages (Danish, English, German, Swedish, Norwegian, Dutch, French, Spanish, and Finnish), built-in User Guide, and live update checking.

## Screenshots

### Keyboard Overview & Live RGB (Logitech G815 LIGHTSYNC)
![Keyboard Overview — Logitech G815 LIGHTSYNC](screenshots/06-keyboard-overview.png)

| Side-View Mapping & RGB Lighting | 8-Zone Freestyle RGB Editor |
| :---: | :---: |
| ![Side View and RGB Lighting](screenshots/04-device-overview-side-rgb.png) | ![8-Zone Freestyle RGB Editor](screenshots/02-rgb-freestyle.png) |

| Macro Recorder | Custom LED Color Picker |
| :---: | :---: |
| ![Macro Recorder](screenshots/03-macro-recorder.png) | ![Custom LED Color Picker](screenshots/05-color-picker.png) |

## Supported Hardware

### Mice
- **Logitech G502 X Series:** G502 X, G502 X LIGHTSPEED, G502 X PLUS (with 8-zone RGB & Animation Studio)
- **Logitech G502 HERO / Proteus Spectrum / HERO LIGHTSPEED**
- **Logitech G305 / G304 LIGHTSPEED Wireless**
- **Logitech G203 / G102 LIGHTSYNC & Prodigy**
- **Additional HID++ Logitech gaming mice** (G Pro, G403/G703, G900/G903, and more)

### Keyboards
- **Logitech G815 LIGHTSYNC RGB** (Per-Key Freestyle, Ripple/Starlight, G1–G5, M1–M3 & MR sync, Game Mode)
- *More Logitech keyboards and mice coming in future releases.*

## Hardware Permissions (Linux udev)
The `.deb` package installs these automatically. For Flatpak or manual installs, run this one-time command so non-root users can access Logitech HID++ devices (`/dev/hidraw*`) and PC macros (`/dev/uinput`):

```bash
printf 'ACTION=="add|change", KERNEL=="hidraw*", ATTRS{idVendor}=="046d", TAG+="uaccess", MODE="0666"\nACTION=="add|change", KERNEL=="event*", SUBSYSTEM=="input", ATTRS{idVendor}=="046d", TAG+="uaccess", MODE="0666"\nKERNEL=="uinput", SUBSYSTEM=="misc", TAG+="uaccess", MODE="0666", OPTIONS+="static_node=uinput"\n' | sudo tee /etc/udev/rules.d/70-logitech-hidpp.rules >/dev/null && sudo udevadm control --reload-rules && sudo udevadm trigger
```

## Feedback & Bug Reports
Use **Help → Report a Bug / Send Feedback...** inside the app (automatically pre-fills system & device diagnostics), or open an [Issue on GitHub](https://github.com/Nexus8963/BinxDeviceManager/issues).

## License
Proprietary Freeware — see [LICENSE](LICENSE) for full terms.
