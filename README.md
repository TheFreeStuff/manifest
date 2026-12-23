# The Angel OS

A custom ROM based on LineageOS 24 (Android 17) with its own visual language: glass surfaces, continuous corners, spring motion and system-wide personalization.

**Status:** early alpha. Reference device: Xiaomi Redmi Note 13 4G (`sapphire` / `sapphiren`).

## Repositories

| Project | Path | Purpose |
|---|---|---|
| [frameworks_angel](https://github.com/TheFreeStuff/frameworks_angel) | `frameworks/angel` | Angel UI: design tokens, glass engine, components |
| [packages_apps_AngelStudio](https://github.com/TheFreeStuff/packages_apps_AngelStudio) | `packages/apps/AngelStudio` | Personalization app |
| [vendor_angel](https://github.com/TheFreeStuff/vendor_angel) | `vendor/angel` | Product configuration, boot animation, tools |

## Build

```bash
mkdir angel && cd angel
repo init -u https://github.com/TheFreeStuff/manifest -b angel-17 --git-lfs --depth=1
repo sync -c -j8 --no-tags

vendor/angel/tools/generate-keys.sh   # once; back up ~/.angel-keys and never publish it
vendor/angel/tools/build.sh sapphire
```

The zip is written to `out/target/product/sapphire/`.

## Manifest layout

- `default.xml` and `snippets/lineage.xml` come from [LineageOS/android](https://github.com/LineageOS/android).
- `snippets/angel.xml` lists The Angel OS projects.
- `snippets/sapphire.xml` lists the reference device, its kernel and HALs.

## Credits

LineageOS, the Android Open Source Project, and the sapphire trees by [saroj-nokia](https://github.com/saroj-nokia) and [sapphire-sm6225](https://github.com/sapphire-sm6225).
