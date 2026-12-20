# Changelog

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
