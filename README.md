# PLCnext Engineer Customizer

Standalone Windows utility for customizing PLCnext Engineer themes (Dark & Colorblind modes), workspace defaults, and UI behavior.

**Download:** Get `PLCnextEngineerCustomizer.exe` from the [Latest Release](https://github.com/MechManDan/PLCnext-Engineer-Customizer/releases/latest) (or browse [All Releases](https://github.com/MechManDan/PLCnext-Engineer-Customizer/releases)).

---

## Overview

Standalone Windows desktop utility for customizing **PLCnext Engineer** visual themes (Dark & Colorblind modes), workspace and editor defaults, and standard PLCnext Engineer configuration options across installed versions.

---

## Features

### Tab 1 — Themes & Customizer Tweaks *(Not in PLCnext Engineer's Options Menu)*
- **UI Appearance & Color Themes *(no Administrator required)*:**
  - **Stock (Original Phoenix Contact)** — Restores PLCnext Engineer's original light interface.
  - **MMD Dark**, **MMD Colorblind Dark (Okabe-Ito)**, and **MMD Colorblind Light (Okabe-Ito)** *(built into the app)*.
  - **Custom Themes (Fee-for-Service)** — Want a custom color scheme, company-branded look, or specialized high-contrast theme? Request a custom-built theme via [Buy Me a Coffee](https://buymeacoffee.com/MechManDan/e/614284) *(Patreon coming soon)*. Load any custom theme file by placing it in a `ColorSchemes` folder next to `PLCnextEngineerCustomizer.exe` (or alongside the app) and clicking **Rescan Themes**, or browse directly to the file.
- **Workspace & Variables Defaults *(no Administrator required)*:**
  - Startup Window State (`Maximized` / `Normal`), Enforce Data List Update, Variables Hybrid Clipboard & copy row limit.
- **Graphic Editor Defaults *(LD / FBD / NOLD / SFC / Safety, no Administrator required)*:**
  - Initial Worksheet Zoom, Zoom Slider & Overview Minimap visibility, Wire Routing Optimization, Editor Animations, Contact & FB Instance label ellipsis truncation, Max Contact Lines, Multiple SFC Worksheets per POU, and Safety Empty Network Comments.
- **Advanced Installation Tweaks *(Optional — briefly prompts for Administrator only when changed)*:**
  - **SFC Toolbar:** Add a 1-click **Inline Transition** button directly to the SFC toolbar.
  - **SFC Default Coded Transition Language:** Switch the default language for new coded SFC Transitions between **ST**, **LD**, and **NOLD**.
  - **Logic Analyzer Trace Palette:** Switch the 16 trace signal colors between Stock Phoenix Contact and Colorblind-Safe (Okabe-Ito).
  - *Seamless temporary elevation:* When changing an installation tweak, the app elevates briefly just to apply that change and immediately returns to normal permissions while staying open.

### Tab 2 — PLCnext Engineer Options *(Also Editable in Extras → Options)*
- **Tool & Project:** Auto-Save + Interval, Auto-Increment Names on Paste, Archive Diagnostics Check, Cross-Reference Auto-Collection.
- **Structured Text (ST) Editor:** Indentation Mode (`None` / `Block` / `Smart`), Tab Size, Convert Tabs to Spaces, Line Numbers & Format, Show Whitespace, Auto-Complete Brackets, Word Wrap & Virtual Spaces.
- **Compiler & EN/ENO:** Default EN/ENO pins in FBD/LD, ST EN/ENO tooltips, Extended Identifiers, Writing to `VAR_INPUT`, Dynamic SFC Info Arrays.
- **NOLD Graphic Editor:** Unlimited Page Width vs Fixed Rung Width (8–16 contacts).
- **Online & Download:** Optimized Online Download, Channel Timeout & Polling Interval, Write & Start Safety menu toggles.
- **HMI Editor:** Show Grid, Snap to Grid, Grid Cell Size, Rotation Rounding Step.

### Cross-Version Copy, Live Sync, Smart Backups & Auto-Updates
- **Inline Copy From Dropdown (`Copy from [None ▾] to [2026.0 ▾]`):** Pick another installed PLCnext Engineer version directly in the top toolbar to preview differing settings inline with individual checkboxes to include or exclude each change (selecting `None` returns to normal editing).
- **Live Auto-Reload & Conflict Protection:** Automatically detects external changes when clean, watches for PLCnext Engineer closing if you applied changes while it was open, and lets you choose which values to keep if PLCnext Engineer overwrote any applied setting on exit.
- **Smart Backup Management & Automatic Cleanup:** Creates automatic backups before applying changes and lets you restore or clean them up anytime via **Tools → Manage Backups...**. When PLCnext Engineer launches cleanly, old settings backups are automatically cleaned up while preserving recovery backups if startup fails.
- Matches **PLCnext Engineer Shortcut Manager** with 4 app themes (`Default` OS-following, `Light`, `Dark`, `Colorblind`) and automatic GitHub Releases updates.

---

## How to Use

### 1. Download & Launch
1. Download `PLCnextEngineerCustomizer.exe` from the [Releases](https://github.com/MechManDan/PLCnext-Engineer-Customizer/releases) page.
2. Run `PLCnextEngineerCustomizer.exe` on Windows (no separate Python installation required).

### 2. Configure & Apply
1. Select your target **PLCnext Engineer version** from the top dropdown.
2. Use **Themes & Customizer Tweaks** for themes and workflow customizations not available in PLCnext Engineer, or **PLCnext Engineer Options (Editable in PnE)** for standard options.
3. Click **Apply Changes** (backups are created automatically).
4. **Close and reopen PLCnext Engineer** for all changes to take effect.

---

## Changelog

### v0.1.2-alpha (2026-12-23)

#### Features & Improvements
- add Request Custom Theme option (Buy Me a Coffee; Patreon coming soon) and simplify UI copy (`9827568`)
- add temporary self-elevation for installation tweaks and backup actions (`36cbfe3`)

#### Bug Fixes
- restore readable white text on unselected editor tabs in Colorblind Light (`62e4a79`)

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
