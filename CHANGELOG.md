# Changelog

## v0.1.0-beta.3 (2026-12-21)

### Highlights / 更新亮点
- **MC 26.3 Standalone Zero-Dep Support (NeoForge 26.3.0.102 · Java 25)**: Official standalone single JAR (minecraftica_zone_rules-0.1.0-beta.3+mc26.3-neoforge.jar) and MC 26.3 starter example datapack verified with real FML packaged-JAR server smoke (6/6 checks PASS, zero KFF / zero external Kotlin).
- **Default Room-Aligned Box Volume + One-Click Box/Sphere Toggle (1.20.1 / 1.21.1 / 26.3)**: Both Scene Zone Controller and Domain Rule Core now default to room-aligned rectangular Box volumes (halfX / halfY / halfZ) with instant in-UI switching to Sphere (adius) and protocol v2 network sync.

## `v0.1.0-beta.2` (2026-12-20)

Major built-in UI polish & localization release across **MC 1.20.1** and **MC 1.21.1**.

### Highlights
- **Obsidian Precision Config Screen Upgrade (`ZoneControllerConfigScreen`)**:
  - Replaced vanilla sliders with custom `ObsidianSlider` controls (left caption, right tabular value, colored bottom progress rail + white pip, zero thumb-over-text overlap).
  - Added an **interactive inline RGB Color Picker** for `COLOR_RGB` fields (such as ambient fog color) with live `#RRGGBB (R, G, B)` banner preview, dedicated R/G/B colored sliders, and 6 curated quick swatches.
  - Polished active tab contextual accent underlines, centered pagination (`page / total`), and compact Scale 3 (`427×240`) layout clearing the vanilla hotbar cleanly.
- **100% Bilingual Localization (`en_us` / `zh_cn`)**:
  - Localized all bounds steppers, all 24 built-in rule module fields, enum option values, and compact 3D floating zone badges (`ZoneBoundsVisualizer`), and automatically hide 3D badges while modal screens are open.
- **Mods List Config Hook & Keybindings**:
  - Added `ZoneRulesClientSettingsScreen` accessible directly from the Forge (`1.20.1`) / NeoForge (`1.21.1`) Mods List Config button, plus assignable keybinds (`Cycle Bounds Preview`, `Open Display Settings`).
- **L5 Graphical Client Verification**:
  - Verified all 7 UI screens and 3D wireframes in a live MC `1.21.1` graphical client at both Scale 2 and Scale 3 (`PASS`, 0 critical/high defects), plus verified `MC 1.20.1` 17-mod co-load with `minecraftica_collapse 0.1.0-beta.2`.

---

## `v0.1.0-beta.1` (2026-12-20)

First public beta release of **Spatial Zone Rules Engine** (`minecraftica_zone_rules`) for **MC 1.20.1** and **MC 1.21.1**.

### Highlights
- **Zero-Dependency Single JARs**: Relocated internal runtime (`javafml`, no Kotlin for Forge required) for MC `1.20.1` (Forge 47 / NeoForge 47.1, Java 17) and MC `1.21.1` (NeoForge 21.1, Java 21).
- **Spatial Rule Engine**:
  - Composite zones with deterministic four-layer priority stacks (`L0`–`L3`), boundary feathering, and white-box `/zrules inspect` diagnostics.
  - Pluggable modules including `minecraftica_zone_rules:vanilla_gamerules` (`safe_haven`, destruction/explosion/mob griefing controls) and `minecraftica_zone_rules:spatial_physics` (`low_gravity_moon` & custom gravity scales).
  - Datapack loading + `/zrules` command authoring + 3D wireframe client preview.
- **Ecosystem Integration**:
  - Pure Java-ABI service bridge (`ZoneRulesServerService.worldFactsAt`) consumed directly by `Structural Collapse Engine` (`minecraftica_collapse`) for live safe-haven veto and gravity scaling.
  - Verified server + client compatibility alongside Valkyrien Skies 2, Create 6, Embeddium, Oculus, ModernFix, and FerriteCore on MC 1.20.1.

