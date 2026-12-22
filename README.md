> Players: the description, downloads and discussion are on the [mod portal page](https://mods.factorio.com/mod/Noxys_Swimming-Updated).

# Noxys Swimming Updated

Source of the `Noxys_Swimming-Updated` mod for Factorio 2.1.

## Upstream

A fork of [Noxys Swimming](https://mods.factorio.com/mod/Noxys_Swimming) by Noxy. The upstream repository [NoxyNixie/Noxys_Swimming](https://github.com/NoxyNixie/Noxys_Swimming) ends at 0.5.2, so the base is release 0.5.3 from the mod portal as it is, tagged `v0.5.3`. The fork ports the mod to Factorio 2.1 and lets saves with `Noxys_Swimming` switch over (`migrates_from` in `info.json`, `migrated_storage.lua`). Gameplay is unchanged.

Setting names match upstream. Do not rename them: saves and `mod-settings.dat` depend on them.

## Layout

| Path | What |
| --- | --- |
| `settings.lua` | Startup speeds and the deep water switch, the map setting for vehicle splashes and ripples |
| `data.lua` | Removes the `player` layer from the water tiles (deep water only with the setting), sets walking speed, vehicle friction and walking sounds, defines the splash and ripple smoke |
| `control.lua` | Ripples and splashes around players, corpses in water replaced by a ripple. Drops the storage of a migrated `Noxys_Swimming` save: it holds only the last splash position and an unused corpse list |
| `migrated_storage.lua` | Copy of `lua/migrated_storage.lua` from factorio-mod-tools. The check fails if it differs |
| `locale/` | Setting names in 11 languages |
| `graphics/` | Splash and ripple sprites |
| `sounds/` | Water sounds, sources and licenses in `sounds/Readme.md` |
| `tools/portal/` | Mod portal page: text (`description.md`), other fields (`details.json`), pictures in the text (`inline/`) and the gallery (`images/`) with the script that sets it (`images.sh`) |

## Checks and releases

Checks, the load test and releases run through [factorio-mod-tools](https://github.com/GreenTech-Solutions/factorio-mod-tools) (`.github/workflows/release.yml`). Run `factorio-mod-check` locally before a pull request. A pull request with a release-triggering commit needs a `changes/<name>.<type>` fragment or the `no-notes` label (details in the factorio-mod-tools README). The release workflow writes the version and `changelog.txt`, so do not edit them by hand.

The mod portal page is set from `info.json` and `tools/portal/` on a push to `master` that changes them and after a release (`portal.yml`). The gallery is set on a push that changes it (`gallery.yml`).

## License

[The Unlicense](./UNLICENSE), as the original. The sounds keep their own licenses, listed in `sounds/Readme.md`.

## Credits

- Noxy, the author of Noxys Swimming
- InspectorJ, AGFX and Robinhood76 for the water sounds
