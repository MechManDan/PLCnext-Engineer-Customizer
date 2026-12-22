# PLCnext Engineer Customizer

Standalone Windows utility for customizing PLCnext Engineer themes (Dark & Colorblind modes), workspace defaults, and UI behavior.

**Download:** Get `PLCnextEngineerCustomizer.exe` from the [Latest Release](https://github.com/MechManDan/PLCnext-Engineer-Customizer/releases/latest) (or browse [All Releases](https://github.com/MechManDan/PLCnext-Engineer-Customizer/releases)).

---

## Overview

Standalone Windows desktop utility for customizing **PLCnext Engineer** visual themes (Dark & Colorblind modes), hidden editor defaults, and standard PLCnext Engineer configuration options across installed versions.

---

## Features

### Tab 1 — Themes & Customizer Tweaks *(Not in PLCnext Engineer's Options Menu)*
- **UI Color Themes (`ColorTheme.xaml`, no Admin required):**
  - **Stock (Original Phoenix Contact)** — Cleanly removes `ColorTheme.xaml` to restore stock appearance.
  - **MMD Dark**, **MMD Colorblind Dark (Okabe-Ito)**, and **MMD Colorblind Light (Okabe-Ito)** *(built into the executable)*.
  - **User-Added Themes & Commented Template Export** — Export any built-in theme as a 100%-commented `.xaml` file for manual customization; drop any custom `.xaml` theme into a `ColorSchemes` folder next to `PLCnextEngineerCustomizer.exe` (or directly alongside the `.exe`) to auto-discover it in the app, or browse any `.xaml` file on disk.
- **Hidden Workspace & Variables Defaults (`User.config`, no Admin required):**
  - Startup Window State (`Maximized` / `Normal`), Enforce Data List Update, Variables Hybrid Clipboard & copy row limit.
- **Hidden Graphic Editor Defaults (`User.config`, no Admin required):**
  - Initial Worksheet Zoom, Zoom Slider & Overview Minimap visibility, Wire Routing Optimization, Editor Animations, Contact & FB Instance label ellipsis truncation, Max Contact Lines, Multiple SFC Worksheets per POU, and Safety Empty Network Comments.
- **Optional Program Files Power Tweaks *(🔒 Admin Required only when changed)*:**
  - **SFC Toolbar:** Add a 1-click **Inline Transition** (`Edit.SwitchTransitionMode`) button directly to the SFC toolbar.
  - **SFC Default Coded Transition Language:** Switch new coded SFC Transition templates between **ST**, **LD**, and **NOLD**.
  - **Logic Analyzer Trace Palette:** Switch the 16 trace colors between Stock Phoenix Contact and Colorblind-Safe (Okabe-Ito).

### Tab 2 — PLCnext Engineer Options *(Also Editable in Extras → Options)*
- **Tool & Project:** Auto-Save + Interval, Auto-Increment Names on Paste, Archive Diagnostics Check, Cross-Reference Auto-Collection.
- **Structured Text (ST) Editor:** Indentation Mode (`None` / `Block` / `Smart`), Tab Size, Convert Tabs to Spaces, Line Numbers & Format, Show Whitespace, Auto-Complete Brackets, Word Wrap & Virtual Spaces.
- **Compiler & EN/ENO:** Default EN/ENO pins in FBD/LD, ST EN/ENO tooltips, Extended Identifiers, Writing to `VAR_INPUT`, Dynamic SFC Info Arrays.
- **NOLD Graphic Editor:** Unlimited Page Width vs Fixed Rung Width (8–16 contacts).
- **Online & Download:** Optimized Online Download, Channel Timeout & Polling Interval, Write & Start Safety menu toggles.
- **HMI Editor:** Show Grid, Snap to Grid, Grid Cell Size, Rotation Rounding Step.

### Cross-Version Copy, Live Validation, Startup Backup Cleanup & Auto-Updates
- **Inline Copy From Dropdown (`Copy from [None ▾] to [2026.0 ▾]`):** Pick another installed PLCnext Engineer version directly in the top toolbar to surface inline difference badges with individual opt-in/opt-out checkboxes beneath each differing setting in the main window (selecting `None` returns to clean normal editing).
- **Live Disk Sync & Automatic Post-Exit Conflict Resolution:** Automatically reloads external disk changes when clean, detects when `PLCNENG64.exe` closes after you applied tweaks while it was open, and opens a per-setting conflict picker if PLCnext Engineer overwrote any applied setting on exit.
- **Startup Health Check & Automatic `User.config` Backup Cleanup:** Monitors PLCnext Engineer startup when it launches — if it fails to open cleanly, all `.bak` backups are preserved for recovery; once the IDE opens cleanly, standard `User.config.*.bak` backups are automatically purged to keep your profile directory clutter-free (while `ColorTheme.xaml.*.bak` and Program Files backups remain available in **Backup Manager**).
- Matches **PLCnext Engineer Shortcut Manager** with 4 app themes (`Default` OS-following, `Light`, `Dark`, `Colorblind`) and GitHub Releases auto-updating.

---

## How to Use

### 1. Download & Launch
1. Download `PLCnextEngineerCustomizer.exe` from the [Releases](https://github.com/MechManDan/PLCnext-Engineer-Customizer/releases) page.
2. Run `PLCnextEngineerCustomizer.exe` on Windows (no separate Python installation required).

### 2. Configure & Apply
1. Select your target **PLCnext Engineer version** from the top dropdown.
2. Use **Themes & Customizer Tweaks** for themes and hidden tweaks not available in PLCnext Engineer, or **PLCnext Engineer Options (Editable in PnE)** for standard options.
3. Click **Apply Changes** (timestamped `.bak` backups are created automatically).
4. **Close and reopen PLCnext Engineer** for all changes to take effect.

---

## Changelog

### v0.1.1-alpha (2026-12-22)

#### Features & Improvements
- add white Phoenix Contact logo for dark themes and CVD-safe status pills (`60b527b`)

#### Bug Fixes
- unify UI/table dividers, status pill text contrast, and PROFINET filter column borders (`eb04b81`)

### v0.1.0-alpha (2026-12-21)

#### Features & Improvements
- release PLCnext Engineer Customizer v0.1.0-alpha desktop utility with two-tab UI, inline cross-version copy, live sync, tabbed backup manager, GitHub Sponsors link, and auto-updater (`e53250d`)
- add config/theme backend with live Merged.config defaults, locked MMD themes, and adjacent user theme discovery (`7893902`)
- add verified Dark & Colorblind theme engine, ColorSchemes templates, and theming docs (`88d769e`)

#### Other Changes
- chore: initialize PLCnext Engineer Customizer private development repo (`cfcd8ec`)

---

## License

This project is licensed under the **GNU General Public License v3.0 (GPL-3.0)** — see the [LICENSE](LICENSE) file for details.
