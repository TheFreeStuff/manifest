# The Angel OS

A custom ROM based on LineageOS 24 (Android 17) that looks like a painter's workshop: pigments instead of a palette, controls painted in oil, real blur behind them, and a grumpy critic called Calamardo Lisa. Nearly everything can be changed from Angel Studio, inside Settings.

**Status:** early alpha. Reference device: Xiaomi Redmi Note 13 4G (`sapphire` / `sapphiren`).

![The control centre in four of the looks that ship with Angel Studio](images/looks.webp)

![Home screen, app drawer, lock screen and volume slider](images/system.webp)

![The clock of the lock screen behind La Lisa, and the control centre](images/lock.webp)

Screenshots come from the emulator.

## What it does

- **Angel Studio**, inside Settings: 99 options for the colors, materials, shapes, type, control centre, status bar, lock screen and home screen. They change the running system, without a restart.
- **UltraThemes**, chosen in Angel Studio. Each is a whole system with settings of its own, and remembers what you changed in it. *Lisa* is the workshop: oil, pigments, paintings and the critic. *iOS* is a grid of clear glass with pages, modules that can be resized and controls that stretch, with nothing of the workshop in it.
- **A control centre of its own**, with real blur, its own tile editor and controls that fill with paint.
- **Paint a photo**: pick one, or share it from any app, and watch it being painted in oil stroke by stroke before hanging it as wallpaper.
- **Depth on the lock screen**: the clock stands behind La Lisa, or behind whatever you circle with a finger in your own photo.
- **La Lisa is watching**: a live wallpaper whose eyes follow your finger. Poking them is not appreciated.
- **Signed prints**: send your look to a friend as a framed picture. Their Angel Studio reads it and offers to wear it.
- **Improvise**: a quick settings tile that invents a new look. The previous one is always a tap away.
- **Calamardo Lisa**, who comments on all of it from the Studio, the home screen widget and the charging animation.

## Repositories

| Project | Path | Purpose |
|---|---|---|
| [frameworks_angel](https://github.com/TheFreeStuff/frameworks_angel) | `frameworks/angel` | Angel UI: options, materials, components and the control centre |
| [packages_apps_AngelStudio](https://github.com/TheFreeStuff/packages_apps_AngelStudio) | `packages/apps/AngelStudio` | Personalization app |
| [vendor_angel](https://github.com/TheFreeStuff/vendor_angel) | `vendor/angel` | Product configuration, boot animation, wallpapers, fonts, sounds, and the patches to LineageOS |

## Build

```bash
mkdir angel && cd angel
repo init -u https://github.com/TheFreeStuff/manifest -b angel-17 --git-lfs --depth=1
repo sync -c -j8 --no-tags

vendor/angel/tools/generate-keys.sh   # once; back up ~/.angel-keys and never publish it
vendor/angel/tools/build.sh sapphire
```

`build/envsetup.sh` applies the patches of `vendor/angel/patches` to the LineageOS projects by itself.

The zip is written to `out/target/product/sapphire/`.

## Manifest layout

- `default.xml` and `snippets/lineage.xml` come from [LineageOS/android](https://github.com/LineageOS/android).
- `snippets/angel.xml` lists The Angel OS projects.
- `updates/` lists the published builds for the Updater app. It is empty until the first release.
- `snippets/sapphire.xml` lists the reference device, its kernel and HALs.

## Credits

LineageOS, the Android Open Source Project, and the sapphire trees by [saroj-nokia](https://github.com/saroj-nokia) and [sapphire-sm6225](https://github.com/sapphire-sm6225).
