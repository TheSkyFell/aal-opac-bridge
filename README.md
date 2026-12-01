# Automated Logistics: OPAC Parties

A NeoForge 1.21.1 mod, made for the Create: Mint & Machine modpack. Mod ID: `aal_opac_bridge`.

- Create Aeronautics: Automated Logistics asks FTB Teams who is on whose team. Without FTB Teams, this answers from Open Parties and Claims parties instead: station, transponder and logistics terminal permissions, and per-team vehicle limits.
- Does nothing when FTB Teams is installed.
- Needs Automated Logistics 0.7.x (it patches that version's `FtbTeamsCompat`) and Open Parties and Claims 0.30 or later.

**Settings:** none

## Reporting a problem

Open an issue at [TheSkyFell/aal-opac-bridge/issues](https://github.com/TheSkyFell/aal-opac-bridge/issues/new/choose). The form asks for the mod and NeoForge versions and a link to the game log (`logs/latest.log`) or crash report.

## Building

```
./gradlew build
```

The jar lands in `build/libs/`. GitHub Actions builds every push; the latest jar and build log are pushed to the `ci-output` branch and attached to each run as an artifact.

The plain-Java rules have unit tests (`./gradlew test`, also run by `build`).

Other mods' classes come from `stubs/`: compile-only stand-ins whose signatures are copied from the exact versions in the modpack. They are never packaged, and CI fails if a stub class ends up in the jar. If a mod this depends on changes its API, update the matching stub.

MIT-licensed (`LICENSE`). Moved here from [TheSkyFell/mint-machine-mods](https://github.com/TheSkyFell/mint-machine-mods), with its history.
