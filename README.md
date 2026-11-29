# 🌙 Luna Mod Menu

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11-blue?style=flat-square&logo=windows)](https://lunagta-menu.github.io/)
[![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)
[![Price](https://img.shields.io/badge/Price-Free-brightgreen?style=flat-square)](https://lunagta-menu.github.io/)
[![Status](https://img.shields.io/badge/Status-Discontinued-orange?style=flat-square)](#status)

A free internal mod menu for **Grand Theft Auto V** on PC — recovery, protections, vehicle spawning, teleportation and 100+ features in one clean interface.

**Website:⏬** https://lunagta-menu.github.io/

![Luna Mod Menu](public/luna-mod-menu-hero.webp)

---

## Features

- **Recovery** — Rank up and unlock content, vehicles and items
- **Protections** — Network, script-event and report protections against crashes and kicks
- **Self Options** — God Mode, wanted-level control, model changer, walk styles, fly mode
- **Vehicle Spawning** — Spawn any vehicle instantly, with modifications
- **Weapons** — Full weapon set with max ammo
- **Teleportation** — Travel anywhere on the map instantly
- **World Editing** — Weather, time and environment controls
- **Online Tools** — Money drop, off-the-radar, bodyguard spawn and more

Full feature list: [docs/FEATURES.md](docs/FEATURES.md)

---

## Requirements

| Requirement | Details |
| --- | --- |
| Game | Grand Theft Auto V (PC — Steam, Epic Games or Rockstar Launcher) |
| OS | Windows 10 / 11 (64-bit) |
| Script Hook V | Latest version |
| ASI Loader | Included with Script Hook V |
| ScriptHookV.NET | Latest version |

> Luna is a **Windows-only, PC-only** menu. There is no Mac or console version.

---

## Installation

1. Download the free release (19.5 MB) from the [project website](https://lunagta-menu.github.io/).
2. Extract the archive with WinRAR or 7-Zip.
3. Install **Script Hook V**, the **ASI Loader** and **ScriptHookV.NET** in your GTA V folder (where `GTA5.exe` is).
4. Copy the menu files (`.asi` / `.dll`) into your GTA V root directory, or `ModMenu.dll` into the `scripts` folder.
5. Launch GTA V and load into Story Mode.
6. Press **F5** to open the menu.

Detailed guide: [docs/INSTALL.md](docs/INSTALL.md)

---

## Controls

| Key | Action |
| --- | --- |
| `F5` | Open the menu |
| `NUM2` / `NUM8` | Move down / up |
| `NUM0` | Go back |
| `NUM9` | Boost (when enabled) |
| `NUM3` | Disable boost |

> Laptops without a numpad: press `Ctrl + Windows + O` to open the Windows on-screen keyboard.

---

## Status

Luna was originally a paid menu by the Luna Cheats team. The team shut down after legal action from Take-Two Interactive, and Luna is now **discontinued and no longer updated**. The free release (January 30, 2023) is still available here.

Because it is no longer maintained, the free release **may not work on the latest GTA V patches or on GTA V Enhanced**. If it does not work on your game version, try a maintained free menu such as Kiddion's Modest Menu or Menyoo.

---

## Safety

- **Story Mode** is the safest way to use any mod menu.
- Using any menu in **GTA Online** can get your Rockstar account banned — no menu is undetectable forever.
- The original Luna site is gone, so fake "Luna" downloads with malware are common. Only download from this repo or the project website. Never download a Luna file that asks for a password, a survey or a payment.
- Windows Defender will flag the menu. Only whitelist files you trust.

---

## Project Structure

```
.
├── index.html                  # Project website (GitHub Pages)
├── public/
│   ├── luna-mod-menu-hero.webp # Hero image
│   └── favicon.svg
├── styles/
│   └── globals.css             # Website styles
├── docs/
│   ├── FEATURES.md
│   ├── INSTALL.md
│   ├── FAQ.md
│   └── TROUBLESHOOTING.md
├── .github/
│   ├── ISSUE_TEMPLATE/
│   ├── PULL_REQUEST_TEMPLATE.md
│   └── workflows/deploy.yml    # GitHub Pages deploy
├── CHANGELOG.md
├── CODE_OF_CONDUCT.md
├── CONTRIBUTING.md
├── SECURITY.md
├── DEPLOYMENT.md
├── LICENSE
├── robots.txt
└── sitemap.xml
```

---

## Documentation

- [Installation Guide](docs/INSTALL.md)
- [Features](docs/FEATURES.md)
- [FAQ](docs/FAQ.md)
- [Troubleshooting](docs/TROUBLESHOOTING.md)

## Contributing

Contributions are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for how to report issues and submit changes.

## License

This project is licensed under the MIT License — see [LICENSE](LICENSE) for details.

---

**Disclaimer:** This project is not affiliated with Rockstar Games, Take-Two Interactive or the original Luna Cheats team. Grand Theft Auto and GTA are trademarks of Take-Two Interactive. Use at your own risk.
