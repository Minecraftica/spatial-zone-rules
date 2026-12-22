# Spatial Zone Rules Engine (`minecraftica_zone_rules`)

**Modular Spatial Rule Zones, Data-Driven Physical Material SSOT, Universal Construction Edit Mode, Unified Edit HUD SPI, Built-In Obsidian UI with Inline RGB Picker & Custom Physics Regions for Minecraft 1.20.1, 1.21.1 & 26.3**
**模块化空间区域规则引擎：统一物理材质与锚定目录、通用施工编辑模式与统一编辑 HUD 扩展底座、内置黑曜石界面与 RGB 调色器、四层优先级叠栈与重力/物理区（MC 1.20.1 / 1.21.1 / 26.3 零前置单 JAR）**

[![Exhibition Portal](https://img.shields.io/badge/Portal-minecraftica.github.io-1D9A5C)](https://minecraftica.github.io) [![Latest Release](https://img.shields.io/github/v/release/Minecraftica/spatial-zone-rules?include_prereleases&label=Release)](https://github.com/Minecraftica/spatial-zone-rules/releases)
[![Minecraft](https://img.shields.io/badge/Minecraft-1.20.1%20%7C%201.21.1%20%7C%2026.3-4c9a2a)](https://github.com/Minecraftica/spatial-zone-rules/releases)
[![Zero Dependencies](https://img.shields.io/badge/Dependencies-Zero%20(No%20KFF)-0b7285)](#installation--安装方式)
[![License](https://img.shields.io/badge/License-All%20Rights%20Reserved-555555)](LICENSE)

> **Release Portal Notice / 仓库说明**: This repository is the official public release hub, documentation portal, and issue tracker for **Spatial Zone Rules Engine**. Compiled zero-dependency single JARs are published under [GitHub Releases](https://github.com/Minecraftica/spatial-zone-rules/releases); source code remains private (`All Rights Reserved`).

---

## Visual Showcase · 实机画面 (`v0.1.0-beta.5` · MC 1.21.1)

| 3D Zone Wireframes & Localized Badges (3D 线框与精简中文铭牌) | Obsidian Bounds & Sliders Editor (黑曜石边界滑条配置界面) | Interactive Inline RGB Color Picker (内嵌式实时 RGB 调色器) |
| :---: | :---: | :---: |
| ![3D Wireframes](media/world-blocks-wireframes.png) | ![Bounds UI](media/controller-bounds-ui.png) | ![RGB Picker](media/controller-rgb-picker.png) |

---

## Key Features · 核心特性

- **Zero Dependencies (零前置单 JAR)**: Pure `javafml` single JAR with relocated internals — drop directly into `mods/`. **No Kotlin for Forge required.**
- **Shared Physical Material & Structural-Anchor SSOT (`NEW in v0.1.0-beta.5` · 统一物理材质目录与数据包覆写)**:
  - Ships a canonical, data-driven catalog of **26 physical material profiles** (density/mass `kg`, structural yield, flexural strength, failure style, and terrain-anchor classification) consumed across the entire Minecraftica Physics Trilogy with zero-allocation warmed lookups (`4,096`-entry bounded cache).
  - Supports **datapack overrides** under `data/<namespace>/zone_rules/physical_materials/*.json` with fail-closed validation and baseline isolation.
  - Added `/zrules material <query>` to inspect any material ID or namespaced block ID live in-game!
- **Unified Edit HUD SPI, Coordinate-Card Avoidance & MC 26.3 Iris Opaque Wireframes (`NEW in v0.1.0-beta.5`)**:
  - Addon mods (`Structural Collapse Engine v0.1.0-beta.4` & `Spatial Gravity Fields Engine v0.1.0-beta.1`) now plug into `ZoneClientPreviewRegistry.registerEditHudContributor` so overlapping edit zones compose **one single unified Amber HUD pill** instead of stacking duplicate banners.
  - Shared `ZoneClientHudLayout` automatically clears top-left coordinate cards (`[0..192, 0..40]`) and respects F1 HUD hiding.
  - MC `26.3` 3D wireframes use fully opaque strokes with zero translucent/filled debug primitives for seamless compatibility with **Iris 1.11.7+mc26.3** and custom shaderpacks.
- **Universal Zone Edit Mode & Addon Extension SPI (通用施工编辑模式与扩展底座)**:
  - **Pause All Rules While Remodeling (`施工编辑模式`)**: Toggle Edit Mode on any Zone Controller, Domain Rule Core, or command zone (`/zrules edit <id|here> toggle`) to cleanly suspend all active spatial rules (gravity, fog, gamerules, structural collapse, and gravity fields) inside that volume.
  - **Exploit-Proof Priority & Ownership Isolation**: Admin Edit Mode zones pause themselves and lower-priority zones inside them, while Survival Player Cores can only pause their own/same-owner rules and **never** bypass higher-priority Admin protections or another player's core.
  - **Optional Admin Builder Flight Assist (`施工飞行辅助`)**: Opt-in toggle for Admin zones in Edit Mode granting authorized builders transient flight + single-impact safe-landing grace upon exiting the boundary — zero inventory changes, zero duplication risk.
  - **Generic Server & Client SPIs**: Symmetric `ZoneEditModeLifecycleListener` (`onEditModeEntered` / `onEditModeExited`) and `ZoneClientPreviewRegistry` 3D overlay/badge/HUD extensions.
- **Built-In Obsidian Precision UI (`1.20.1 / 1.21.1 / 26.3` · 内置黑曜石界面)**:
  - **In-World Interactive Blocks**: Place the admin **Zone Rules Controller (`场景规则控制器`)** or survival-craftable **Domain Rule Core (`领域规则核心`)** and right-click to edit live (default room-aligned Box volume with 1-click Box/Sphere toggle).
  - **Custom `ObsidianSlider` & Inline RGB Color Picker**: Zero thumb-over-text overlap, crisp bottom progress rails, live `#RRGGBB (R, G, B)` banner preview, dedicated R/G/B sliders, and 6 curated preset swatches.
  - **100% Bilingual Localization (`en_us` / `zh_cn`)**: 141 matching translation keys across all bounds controls, 24 module parameters, enum options, and 3D badges, plus compact Scale 3 (`427×240`) support and Mods List Config / keybinds.
- **Four-Layer Priority Stack (`L0`–`L3`) & Physics Trilogy Synergy**:
  - Deterministic conflict resolution from `L0` hard safety/protection down to `L3` feathered ambient mood, with white-box `/zrules inspect` diagnostics.
  - **Native Soft Synergy**: Pairs seamlessly with **[`Structural Collapse Engine`](https://github.com/Minecraftica/structural-collapse)** (`L0` safe-haven veto, `L1` gravity scaling, Edit Mode pause, unified HUD) and **[`Spatial Gravity Fields Engine`](https://github.com/Minecraftica/spatial-gravity-fields)** (shared physical material mass & terrain anchors, priority Edit Mode, unified HUD & 3D gravity preview arrows).

---

## Installation · 安装方式

1. Download the matching JAR from [GitHub Releases](https://github.com/Minecraftica/spatial-zone-rules/releases):
   - **MC 1.20.1 (Forge 47.x / NeoForge 47.1.x)**: `minecraftica_zone_rules-<version>+mc1.20.1-forge-neoforge.jar` (Java 17+)
   - **MC 1.21.1 (NeoForge 21.1.x)**: `minecraftica_zone_rules-<version>+mc1.21.1-neoforge.jar` (Java 21+)
   - **MC 26.3 (NeoForge 26.3.0.102+)**: `minecraftica_zone_rules-<version>+mc26.3-neoforge.jar` (Java 25)
2. Place the JAR into your `mods/` folder (required on both server and client).
3. *(Optional)* Drop the matching `example_zone_rules-mc<version>-datapack.zip` into `<world>/datapacks/` for ready-to-explore demo zones and a sample physical-material override.
4. No extra library mods are needed. Verify optional checksums against `SHA256SUMS.txt`.

---

## Quick Start Commands · 快速上手指令

```mcfunction
# Inspect registered rule modules, existing zones, active rules, and physical materials
/zrules modules
/zrules list
/zrules inspect
/zrules material minecraft:iron_block

# Create a protected safe-haven zone (OP level 2)
/zrules add spawn_haven -32 60 -32 32 140 32 "minecraftica_zone_rules:vanilla_gamerules" safe_haven 80

# Attach a low-gravity moon physics module to an existing zone
/zrules module attach spawn_haven "minecraftica_zone_rules:spatial_physics" low_gravity_moon

# Toggle Construction Edit Mode on a zone or the zone you are standing inside
/zrules edit here toggle
/zrules edit spawn_haven on
/zrules edit_assist spawn_haven on

# Tune individual module parameters or detach/remove zones
/zrules module tune spawn_haven "minecraftica_zone_rules:spatial_physics" <param> <value>
/zrules module detach spawn_haven "minecraftica_zone_rules:spatial_physics"
/zrules remove spawn_haven
```

---

## Verified Compatibility Matrix (`v0.1.0-beta.5`)

> **Physics Trilogy Paired Release**: Pair `Spatial Zone Rules Engine v0.1.0-beta.5` with **`Structural Collapse Engine v0.1.0-beta.4`** and **`Spatial Gravity Fields Engine v0.1.0-beta.1`** for shared physical material mass/anchors, unified Edit Mode HUD pills, and synchronized priority rules!

| Target | Loader & Java | Verified Scope |
| :--- | :--- | :--- |
| **MC 1.20.1** | Forge `47.3.12` (Java 17) | Standalone server (`9/9`) + **17-mod Collapse co-load (`10/10`)** (`VS2`, `Create 6`, `Clockwork`, `Eureka`, `Kelvin`, `ModernFix`, `FerriteCore`, `minecraftica_collapse 0.1.0-beta.4`) + **Gravity Fields co-load (`42/42`)** (`spatial_gravity_fields 0.1.0-beta.1`) |
| **MC 1.21.1** | NeoForge `21.1.172` (Java 21) | Standalone server (`8/8`) + **Gravity Fields co-load (`42/42`)** + datapack material override + **L5 Built-In UI Visual QA (Scale 2 & compact Scale 3 `427×240`)** |
| **MC 26.3** | NeoForge `26.3.0.102` (Java 25) | Standalone zero-dep server (`8/8`, 0 Kotlin ABI leaks) + **Gravity Fields co-load (`37/37`)** + live **Iris `1.11.7+mc26.3`** opaque wireframe visual QA (`0` shader errors) |

---

## License · 许可协议

Copyright © 2026 Minecraftica Team. **All Rights Reserved.** See [LICENSE](LICENSE) for full terms (free for personal play, servers, and Modrinth/CurseForge modpacks).
