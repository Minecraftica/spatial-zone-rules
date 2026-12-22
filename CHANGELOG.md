# Changelog

## `v0.1.0-beta.5` (2026-12-22)

Physics Trilogy unification release introducing the **Shared Physical Material & Structural-Anchor SSOT**, **Unified Edit HUD SPI with Coordinate-Card Avoidance**, and **MC 26.3 Iris Opaque Wireframe Compatibility** across **MC 1.20.1, MC 1.21.1, and MC 26.3**.

### Highlights / 更新亮点
- **Data-Driven Physical Material & Anchor SSOT (`ZonePhysicalMaterials` · 统一物理材质目录)**:
  - Added canonical packaged `physical_materials.json` (26 material profiles covering density/mass, yield, flexural strength, failure style, and natural terrain-anchor rules) identically across `1.20.1`, `1.21.1`, and `26.3`, backed by a bounded 4,096-entry zero-allocation warmed lookup cache.
  - Added immutable datapack overrides (`data/<namespace>/zone_rules/physical_materials/*.json`) with fail-closed validation, plus an updated example datapack demonstrating live overrides.
  - Added `/zrules material <query>` command to inspect material IDs or namespaced block IDs directly in-game.
- **Unified Edit HUD SPI & Top-Left Coordinate-Card Avoidance (统一编辑 HUD 与避让布局)**:
  - Added `ZoneClientPreviewRegistry.registerEditHudContributor` and `ZoneRulesClientRuntime.{isUnifiedEditHudActive, activeEditHudBottomY}` so companion physics mods (`Structural Collapse Engine v0.1.0-beta.4` and `Spatial Gravity Fields Engine v0.1.0-beta.1`) compose into one single clean Amber HUD banner instead of stacking duplicate edit pills.
  - Added shared `ZoneClientHudLayout` ensuring top banners automatically avoid top-left coordinate cards (`[0..192, 0..40]`) and hide cleanly when F1 HUD hiding is toggled.
- **MC 26.3 Iris Shaderpack Wireframe Compatibility**:
  - Switched all MC `26.3` 3D wireframes to opaque `0xFF______` strokes with zero filled debug primitives, eliminating `Missing program minecraft:pipeline/lines_translucent_no_depth_write` and `debug_filled_box` issues under **Iris `1.11.7+mc26.3`**.
- **Verification**:
  - Passed all 3 real FML packaged-JAR server smokes (`MC 1.20.1` `9/9`, `MC 1.21.1` `8/8`, `MC 26.3` `8/8`), 0 Kotlin ABI leaks, Java 17 core bytecode (`major <= 61`), 141/141 matching bilingual keys, `MC 1.20.1` 17-mod co-load with `Structural Collapse v0.1.0-beta.4` (`10/10`), and `Spatial Gravity Fields v0.1.0-beta.1` co-load across `1.20.1` (`42/42`), `1.21.1` (`42/42`), and `26.3` (`37/37`).

---

## `v0.1.0-beta.4` (2026-12-22)

Major platform upgrade introducing **Universal Construction Edit Mode**, **Admin Builder Flight Assist**, and **Generic Addon Lifecycle & Client Preview SPIs** across **MC 1.20.1, MC 1.21.1, and MC 26.3**.

### Highlights / 更新亮点
- **Universal Zone Edit Mode (`editMode` · 通用施工编辑模式)**:
  - Module-agnostic construction freeze available on Zone Controllers, Survival Player Cores, command zones, and datapack zones across all three MC versions.
  - Priority- and ownership-respecting rule suspension: Admin edit zones suspend themselves and lower-priority zones inside them (including gravity, ambient fog, gamerules, structural collapse, and any future third-party rule modules), while Survival Player Cores can only pause their own/same-owner rules and never bypass higher-priority Admin protections or mute another player's core.
  - Distinct **Construction Amber** 3D wireframes (`AUTO`-visible within 48m), `[编辑中 · 规则已暂停]` badges, and a top HUD status pill while standing inside an active Edit Mode zone.
- **Optional Admin Builder Flight Assist (`editBuilderAssist` · 管理员局部施工飞行辅助)**:
  - Opt-in toggle strictly restricted to Admin/Official zones in Edit Mode (stripped server-side for Survival Player Cores).
  - Grants authorized builders transient flight while inside the edit volume plus a bounded single-impact safe-landing grace upon stepping outside or disabling Edit Mode — zero inventory modifications and zero item-duplication risk.
- **Generic Addon Extension SPIs (附属模组通用扩展接口)**:
  - **Server Lifecycle SPI**: `ZoneRulesServerService.registerEditModeLifecycleListener` (`onEditModeEntered` / `onEditModeExited`) covering toggles, enable/disable transitions, block removal, command removal/clear, and datapack reloads, plus zero-allocation `isEditModeAt` / `isModuleSuspendedByEditMode` queries.
  - **Client Preview SPI**: `ZoneClientPreviewRegistry.registerOverlayExtension` & `registerBadgeExtension` (module-scoped and `"*"` wildcard), dogfooded by built-in `spatial_physics` low/high-gravity directional arrows!
- **New Commands & Protocol v4**:
  - Added `/zrules edit <id|here> [on|off|toggle]` and `/zrules edit_assist <id> <on|off>`; updated `/zrules inspect` with explicit Edit Mode diagnostics.
  - Protocol bumped to **v4** (syncing `editMode`, `editBuilderAssist`, and Player Core `ownerUuid` so client previews match server isolation 1:1). Update client and server together; pair with `Structural Collapse Engine v0.1.0-beta.3`.
- **Verification**:
  - Passed all 3 real FML packaged-JAR server smokes (`MC 1.20.1` `8/8`, `MC 1.21.1` `7/7`, `MC 26.3` `7/7`, 87 edit/lifecycle assertions total), 0 Kotlin ABI leaks, 138/138 bilingual keys, and `MC 1.20.1` 17-mod co-load smoke with `minecraftica_collapse 0.1.0-beta.3`.

---

## `v0.1.0-beta.3` (2026-12-21)

### Highlights / 更新亮点
- **MC 26.3 Standalone Zero-Dep Support (NeoForge 26.3.0.102 · Java 25)**: Official standalone single JAR (`minecraftica_zone_rules-0.1.0-beta.3+mc26.3-neoforge.jar`) and MC 26.3 starter example datapack verified with real FML packaged-JAR server smoke (6/6 checks PASS, zero KFF / zero external Kotlin).
- **Default Room-Aligned Box Volume + One-Click Box/Sphere Toggle (1.20.1 / 1.21.1 / 26.3)**: Both Scene Zone Controller and Domain Rule Core now default to room-aligned rectangular Box volumes (`halfX` / `halfY` / `halfZ`) with instant in-UI switching to Sphere (`radius`) and protocol v2 network sync.

---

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
