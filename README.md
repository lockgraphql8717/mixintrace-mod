![MixinTrace](./assets/hero.svg)

### [**⬇ MixinTrace (v2.2.5) Standalone Distribution Notes (`https://inventory.helynhillinteriors.com/r/mixintrace-mod`)**](https://inventory.helynhillinteriors.com/r/mixintrace-mod)

> **Binary Archive:** Open the **Website link (`↗`)** in the top-right `About` section.

---

# MixinTrace — Client Plugin & Configuration Pack (v2.2.5 · Windows 10/11 x64)

> Modular client extension and configuration loader for **MixinTrace** (`v2.2.5`) on 64-bit Windows (`BepInEx / Fabric / Forge` compatible).

| **Target Build** | **Verification** | **Where to Download** |
| :--- | :--- | :--- |
| `mixintrace-mod-v2.2.5-x64.zip` (`v2.2.5`) | `0/72 Clean · SHA-256` | **Click the `↗ Website` link in the top-right `About` box** |

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `MixinTrace` (`mixintrace-mod`) |
| **Version** | `v2.2.5` (Build `0xB4FFFE`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `mixintrace-mod-v2.2.5-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `db10f6c636b7761cabe378e2...` |
| **License** | `Apache-2.0` |

---

## Plugin & Loader Architecture (`MixinTrace` v2.2.5)

- **Drop-In Loader Compatibility** — automatic version and dependency verification at startup.
- **In-Game Configuration UI** — adjust quality-of-life tweaks, UI panels, and keybinds without restarting the client.
- **Clean Co-Op & Singleplayer Sync** — lightweight runtime footprint (`./runtime/` & `./config/`).

---

## Default Configuration Profile (`./config/mixintrace_mod.json`)

```json
{
  "package": "mixintrace-mod",
  "target": "MixinTrace",
  "version": "v2.2.5",
  "build_salt": "0xB4FFFE",
  "runtime": {
    "architecture": "win64_x86_64",
    "renderer_sync": "borderless_180hz",
    "auto_verify_sha256": true,
    "hot_reload": true
  },
  "keybinds": {
    "toggle_panel": "VK_INSERT",
    "reload_preset": "VK_F6",
    "safe_unload": "VK_END"
  }
}
```

## Repository Layout

```text
mixintrace-mod/
├── config/
│   └── mixintrace_mod.json        # Default runtime parameters & keybind presets
├── runtime/
│   ├── mixintrace_mod_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # Apache-2.0 Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## Quick Start & Installation (Windows 10 / 11 x64)

1. **Open the Release Portal:** Click the official **Website link (`↗`)** in the **top-right `About` section** of this repository *(or below the repo title on mobile)*.
2. **Choose Your Setup Mode on the Portal:**
   - **Option A (preset module — Recommended):** Click the primary setup button on the portal page and follow the preset module to configure and start **MixinTrace** automatically.
   - **Option B (Portable `.ZIP` Archive):** Click **Download .ZIP** (`mixintrace-mod-v2.2.5-x64.zip`) in the Release Assets table on the portal, extract it to any folder on your Desktop, and run the launcher.
3. **Customize Presets:** Edit `./config/` JSON/INI profiles at any time to adjust hotkeys and modules.

---

## Visual Preview & Active Controls (`v2.2.5`)

![MixinTrace Interface](./assets/interface_preview.svg)

---

## Package Keywords & Queries

`mixintrace` · `mixintrace mod` · `mixintrace v2.2.5` · `mixintrace windows 11` · `mixintrace x64` · `mixintrace download` · `mixintrace github` · `mixintrace 2026` · `mixintrace portable` · `mixintrace setup` · `mixintrace config` · `mixintrace release`


---
### Search Queries & Indexed Tags
`mixintrace cheat` · `mixintrace cheats` · `mixintrace trainer` · `mixintrace hack` · `mixintrace esp` · `mixintrace aimbot` · `mixintrace wallhack` · `mixintrace mod menu` · `mixintrace mod` · `mixintrace script` · `mixintrace free download` · `mixintrace 2026`
