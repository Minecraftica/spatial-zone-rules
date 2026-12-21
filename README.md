# Spatial Zone Rules Engine (`minecraftica_zone_rules`)

**Modular, Opt-In Spatial Rule Zones, Built-In Obsidian UI with Inline RGB Picker, Priority Stacks & Custom Physics Regions for Minecraft 1.20.1 & 1.21.1**
**模块化空间区域规则引擎：内置黑曜石配置界面与 RGB 调色器、复合区域、四层优先级叠栈、安全生存保护与重力/物理区（零前置单 JAR）**

[![Exhibition Portal](https://img.shields.io/badge/Portal-minecraftica.github.io-1D9A5C)](https://minecraftica.github.io) [![Latest Release](https://img.shields.io/github/v/release/Minecraftica/spatial-zone-rules?include_prereleases&label=Release)](https://github.com/Minecraftica/spatial-zone-rules/releases)
[![Minecraft](https://img.shields.io/badge/Minecraft-1.20.1%20%7C%201.21.1-4c9a2a)](https://github.com/Minecraftica/spatial-zone-rules/releases)
[![Zero Dependencies](https://img.shields.io/badge/Dependencies-Zero%20(No%20KFF)-0b7285)](#installation--安装方式)
[![License](https://img.shields.io/badge/License-All%20Rights%20Reserved-555555)](LICENSE)

> **Release Portal Notice / 仓库说明**: This repository is the official public release hub, documentation portal, and issue tracker for **Spatial Zone Rules Engine**. Compiled zero-dependency single JARs are published under [GitHub Releases](https://github.com/Minecraftica/spatial-zone-rules/releases); source code remains private (`All Rights Reserved`).

---

## Visual Showcase · 实机画面 (`v0.1.0-beta.3` · MC 1.21.1)

| 3D Zone Wireframes & Localized Badges (3D 线框与精简中文铭牌) | Obsidian Bounds & Sliders Editor (黑曜石边界滑条配置界面) | Interactive Inline RGB Color Picker (内嵌式实时 RGB 调色器) |
| :---: | :---: | :---: |
| ![3D Wireframes](media/world-blocks-wireframes.png) | ![Bounds UI](media/controller-bounds-ui.png) | ![RGB Picker](media/controller-rgb-picker.png) |

---

## Key Features · 核心特性

- **Zero Dependencies (零前置单 JAR)**: Pure `javafml` single JAR with relocated internals — drop directly into `mods/`. **No Kotlin for Forge required.**
- **Upgraded Built-In Obsidian Precision UI (`NEW in v0.1.0-beta.3` · 全新内置黑曜石界面)**:
  - **In-World Interactive Blocks**: Place the admin **Zone Rules Controller (`场景规则控制器`)** or survival-craftable **Domain Rule Core (`领域规则核心`)** and right-click to edit live.
  - **Custom `ObsidianSlider` & Inline RGB Color Picker**: Zero thumb-over-text overlap, crisp bottom progress rails, live `#RRGGBB (R, G, B)` banner preview, dedicated R/G/B sliders, and 6 curated preset swatches for fog & ambient tinting.
  - **100% Bilingual Localization (`en_us` / `zh_cn`)**: Every bounds control, all 24 module parameters, enum options, and 3D world badges are fully localized.
  - **Compact Scale 3 Support + Mods List Config & Keybinds**: Cleanly clears the vanilla hotbar even at 720p Auto GUI Scale 3 (`427×240`); includes a dedicated Client Display Settings screen reachable from the Forge/NeoForge Mods List and assignable keybindings.
- **Four-Layer Priority Stack (`L0`–`L3`)**:
  - Clean deterministic conflict resolution when overlapping zones exist (`L0` hard safety/protection overrides down to `L3` continuous ambient mood blending).
  - White-box `/zrules inspect` diagnostics show exactly which zone and layer governs any coordinate.
- **Pluggable Rule Modules (可插拔规则模块)**:
  - **Vanilla Game Rules & Safe Havens (`minecraftica_zone_rules:vanilla_gamerules`)**: Per-zone block destruction control, explosion blocking, mob griefing veto, safe havens (`safe_haven`), PvP/keep-inventory/fall-damage controls.
  - **Spatial Physics (`minecraftica_zone_rules:spatial_physics`)**: Custom gravity scales (e.g. `low_gravity_moon` `0.30×`, high-gravity arenas) with smooth boundary feathering.
  - **Ambient Mood (`minecraftica_zone_rules:ambient_mood`)**: Smoothly feathered local fog color, density, and ambient particles.
  - **Survival Safety Cage**: Prevents soft-locks and validates boundaries server-side.
- **Datapack & Command Authoring (数据包 + 指令双驱动)**: Export datapack JSON straight from the UI, author zones via commands, or ship reusable map zones inside standard Minecraft datapacks (example datapacks attached to every release!).
- **Native Synergy with Structural Collapse Engine ([`minecraftica_collapse`](https://github.com/Minecraftica/structural-collapse))**:
  - When both mods are installed, `L0` protected zones automatically veto building collapses & ruin writes inside safe havens, while `spatial_physics` gravity multipliers naturally accelerate or slow down collapsing structures in real time!

---

## Installation · 安装方式

1. Download the matching JAR from [GitHub Releases](https://github.com/Minecraftica/spatial-zone-rules/releases):
   - **MC 1.20.1 (Forge 47.x / NeoForge 47.1.x)**: `minecraftica_zone_rules-<version>+mc1.20.1-forge-neoforge.jar` (Java 17+)
   - **MC 1.21.1 (NeoForge 21.1.x)**: `minecraftica_zone_rules-<version>+mc1.21.1-neoforge.jar` (Java 21+)
2. Place the JAR into your `mods/` folder (required on both server and client).
3. *(Optional)* Drop the matching `example_zone_rules-mc<version>-datapack.zip` into `<world>/datapacks/` for ready-to-explore demo zones.
4. No extra library mods are needed. Verify optional checksums against `SHA256SUMS.txt`.

---

## Quick Start Commands · 快速上手指令

```mcfunction
# Inspect registered rule modules, existing zones, and active rules at your position
/zrules modules
/zrules list
/zrules inspect

# Create a protected safe-haven zone (OP level 2)
/zrules add spawn_haven -32 60 -32 32 140 32 "minecraftica_zone_rules:vanilla_gamerules" safe_haven 80

# Attach a low-gravity moon physics module to an existing zone
/zrules module attach spawn_haven "minecraftica_zone_rules:spatial_physics" low_gravity_moon

# Tune individual module parameters or detach/remove zones
/zrules module tune spawn_haven "minecraftica_zone_rules:spatial_physics" <param> <value>
/zrules module detach spawn_haven "minecraftica_zone_rules:spatial_physics"
/zrules remove spawn_haven
```

---

## Verified Compatibility Matrix (`v0.1.0-beta.3`)

| Target | Loader & Java | Verified Scope |
| :--- | :--- | :--- |
| **MC 1.20.1** | Forge `47.3.12` (Java 17) | Standalone server smoke + **17-mod server & 24-mod client co-load** (`Embeddium`, `Oculus`, `Valkyrien Skies 2`, `Create 6`, `Clockwork`, `Eureka`, `Kelvin`, `ModernFix`, `FerriteCore`, `minecraftica_collapse 0.1.0-beta.3`) |
| **MC 1.21.1** | NeoForge `21.1.172` (Java 21) | Standalone server smoke + datapack reload + **L5 Built-In UI Visual QA (Scale 2 & compact Scale 3 `427×240`)** |

---

## License · 许可协议

Copyright © 2026 Minecraftica Team. **All Rights Reserved.** See [LICENSE](LICENSE) for full terms (free for personal play, servers, and Modrinth/CurseForge modpacks).

