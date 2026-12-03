# LocalExile-Mods-Friitche

Mods for [LocalExile](https://github.com/LocalExile/LocalExile) by **Friitche**, laid out as
[LocalExile-Mods](https://github.com/LocalExile/LocalExile-Mods): one folder per mod under `mods/`, and the `mods.json`
index that Waypoint's Browse panel reads.

## To install a mod

In Waypoint's Browse panel, add this repository by its URL (`https://github.com/Friitche/LocalExile-Mods-Friitche`),
then install the mod from there. By hand: build the mod's project into your LocalExile's `Mods/Binaries/<id>/` (see
LocalExile's mod guide), and start the game as usual.

## Mods

| Mod | What it does |
|---|---|
| [DPS Meter](mods/dpsmeter/README.md) | A WoW-style damage meter: damage done by skill, damage taken by type, healing by source, for the current fight or in total |

## Updating a mod

Bump `version` in the mod's `mod.json`, then run `tools/build-index.ps1` from the repository root and commit `mods.json`
with the change.
