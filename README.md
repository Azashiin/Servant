# Servant NeoForge 1.21.1

Dedicated NeoForge 1.21.1 build of Servant.

## Beta Scope

- Prisoner Servants can appear in Pillager Outposts.
- Easement Seals bind Servants and remain linked through the dedicated Seal slot.
- Reinforced Easement Seals promote one Assistant per player.
- Servants use humanoid rendering, equipment rendering, Curios inventory slots, and Sophisticated Backpacks support.
- Workers use Servant Workbenches for farming, lumberjack, and mining deposit automation.
- Workbench tiers:
  - Basic: 1 worker, 16 block radius.
  - Advanced: 2 workers, 32 block radius.
  - Ultimate: 5 workers, 64 block radius.
- Assistants can imitate selected player actions, manage tools, protect owner drops, and follow across dimensions.

## Build

```powershell
.\gradlew.bat build --console=plain
```

The distributable jar is generated in `build/libs`.

## Optional Compat

- Curios is compile-time API based and optional at runtime.
- Sophisticated Backpacks/Core are compile-only jars loaded from `../research` for integration code.

## Publication Files

- `MOD_DESCRIPTION.md`
- `CHANGELOG.md`
- `ASSISTANT_BEHAVIOR.md`
- `MOD_REVIEW_OVERVIEW.md`
