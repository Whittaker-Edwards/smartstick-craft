# smartstick-craft

Build recipes for shipping the **Craft apps** on the Smart Stick, a USB drive that comes with free desktop programs for Windows and Mac.

The Craft apps (WordCraft, PhotoCraft, PDFCraft and the rest) are free, open-source desktop programs written by the **ArtCraft team and contributors** ([github.com/storytold](https://github.com/storytold), [getartcraft.com](https://getartcraft.com)). **We did not write them.** This repository holds only what we need to build their published releases unchanged and package them to run from the stick. It contains none of their source code.

This repository is not made, endorsed or supported by the ArtCraft team. For anything about the apps themselves, go to the ArtCraft team's own repositories.

## Licences

### The apps we ship

Each app is copyright (c) 2026 ArtCraft Team and that app's contributors. Each one is licensed under the **MIT License or the Apache License 2.0**, at your option. We redistribute them under those terms.

| App | Upstream | Release we build | Licence |
|---|---|---|---|
| WordCraft | [storytold/wordcraft](https://github.com/storytold/wordcraft) | [v0.19.1](https://github.com/storytold/wordcraft/tree/5d658dc033f3139926839bffd6ae0eef558c210c) | MIT OR Apache-2.0 |
| PhotoCraft | [storytold/photocraft](https://github.com/storytold/photocraft) | [v0.23.1](https://github.com/storytold/photocraft/tree/45066c48292e92229ada3459a83453439514c83d) | MIT OR Apache-2.0 |
| FilmCraft | [storytold/filmcraft](https://github.com/storytold/filmcraft) | [v0.21.0](https://github.com/storytold/filmcraft/tree/1d72183dba1a424c16404741982472f98e294253) | MIT OR Apache-2.0 |
| PDFCraft | [storytold/pdfcraft](https://github.com/storytold/pdfcraft) | [v0.23.2](https://github.com/storytold/pdfcraft/tree/1955e5635f37405e001a086eb00f06762d3296a7) | MIT OR Apache-2.0 |
| GridCraft | [storytold/gridcraft](https://github.com/storytold/gridcraft) | [v0.20.0](https://github.com/storytold/gridcraft/tree/fc9fd456b70041e7beced6d295085b83349c3ea3) | MIT OR Apache-2.0 |
| LightCraft | [storytold/lightcraft](https://github.com/storytold/lightcraft) | [v0.22.0](https://github.com/storytold/lightcraft/tree/84fad67b66816941bd8b35adf86f60ec5155413c) | MIT OR Apache-2.0 |

Each app also bundles third-party material under its own licence. This is mainly fonts under the **SIL Open Font License 1.1**. Some apps also include word lists or hyphenation patterns (public domain, CC0, MIT or BSD-3-Clause). PDFCraft includes the Ocrs OCR models by Robert Knight under **CC BY-SA 4.0**; their licence and credits ship in its `models/` folder. Each app lists this material in its `NOTICE` and `ATTRIBUTION.md`.

What we ship with every app on the stick, in both its Windows and Mac folders (`PC/.apps/<App>/licences/` and `Mac/.apps/<App>/licences/`):

- `LICENSE-MIT` and `LICENSE-APACHE`
- `NOTICE`
- `ATTRIBUTION.md`
- the `OFL-*.txt` text for every font the build includes

The build copies these from the exact upstream commit, and packaging stops if an app's `LICENSE-*`, `NOTICE` or `ATTRIBUTION.md` is missing.

### Trademarks

"ArtCraft", its wordmark and its logos are trademarks of the ArtCraft Team. They are not open source, and the licences above do not cover them (see each app's `docs/brand/LICENSE-brand.txt`). We build the apps unchanged from their release tags, so the apps look as their authors made them. We never use the ArtCraft name or logo to name, advertise or market our own product. If we ever ship a modified build, we will remove the ArtCraft marks from it as that licence requires.

### This repository

The scripts and workflow in this repository are our own work, under the [MIT License](LICENSE). That licence covers only these files, not the apps they build.

## What's here

| Path | What it is |
|---|---|
| `apps.json` | The upstream releases we build, pinned by tag **and** commit, plus the `craft-fonts` commit each release used. |
| `.github/workflows/build.yml` | GitHub Actions. Builds each app with the app's **own** packaging scripts, giving an unsigned Windows x64 portable zip and an ad-hoc signed Mac universal DMG, plus the licence files. No signing keys or secrets live here. |
| `scripts/build-mac-local.sh` | The same Mac build, run on your own Mac. |
| `scripts/restore-fetched-models.py` | Some apps download files during their build (PDFCraft's OCR models). If one of those links stops working, this takes the identical file, checked by SHA-256, from the app's own published release for the same version. |
| `scripts/package-stick.sh` | Turns the builds into the stick's folder layout, then signs them. Signing needs our private signing kit and keys, so only we can run the signing part. |
| `scripts/check-mac.sh` | Checks packaged Mac apps: universal (Apple silicon + Intel), Developer ID signature with hardened runtime, Gatekeeper, stapled notarisation. |
| [`BUILDING.md`](BUILDING.md) | Step-by-step build instructions. |

## How it works

1. **Pin.** `apps.json` names each app's GitHub repo, release tag and the commit behind that tag. To update an app, change the tag and commit together.
2. **Build.** For each app, the workflow (or `build-mac-local.sh`) checks out that exact commit, along with the fonts and translations the release used. Then it runs the app's own `packaging/windows/package.ps1` or `packaging/macos/package.sh`. We change nothing in the apps' code.
3. **Package.** `package-stick.sh` lays each app out as one folder per platform:

   ```
   PC/.apps/<App>/
     <App>.exe                      small starter that checks the files, then opens the app
     app-windows/                   the upstream build, plus craft-versions.json
     manifest-windows.json (+ .minisig)
     licences/
   Mac/.apps/<App>/
     <App>.app                      the same starter for Mac
     app-mac/                       the upstream build, plus craft-versions.json
     manifest-mac.json (+ .minisig)
     licences/
   ```

   It signs the Windows programs with Authenticode and the Mac apps with an Apple Developer ID. Each manifest lists every file with its checksum and is signed with an offline key. The starter only opens the app if every file matches.

   `craft-versions.json` pins each app to the version on the stick. Recent releases of the apps can check GitHub for a newer version and replace themselves, which would break the signed copy on the stick. With this file in place they offer no update and contact nothing; the stick gets new versions from its own updater instead. Older releases have no update check and ignore the file.

You can use steps 1 and 2 to build the Craft apps for yourself. Step 3's signing is specific to the Smart Stick.

## Running the build on GitHub

Go to Actions > **Build** > Run workflow. Leave the app list empty to build all of them, or enter ids such as `wordcraft,pdfcraft`. Each app's builds come out as workflow artifacts: `<id>-windows` and `<id>-mac`.

Mac jobs only run while this repository is public. On a private repository, GitHub bills Mac runners at 10x, so the jobs skip themselves and the run shows a warning saying why. A pull request that changes `apps.json`, the workflow or the scripts builds WordCraft, PDFCraft and LightCraft as a check (LightCraft keeps its ATTRIBUTION.md in a different place).
