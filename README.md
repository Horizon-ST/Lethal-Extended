## Repository layout

The repository root is a source workspace, not the immediate Thunderstore packages. Each package directory has its own `manifest.json`, `README.md`, `CHANGELOG.md`, and `icon.png`.

| Directory | Purpose |
| --- | --- |
| [`LethalExtendedModManager/`](./LethalExtendedModManager/) | The main modpack package. Its manifest use the Lethal-Extended category packages as dependencies. Its README contains player-facing pack information |
| [`LE_Cosmetics/`](./LE_Cosmetics/) | Cosmetic content. |
| [`LE_Costumes/`](./LE_Costumes/) | Suits and character models. |
| [`LE_Dependencies/`](./LE_Dependencies/) | Shared libraries and other packages required by the modpack. |
| [`LE_Fixes/`](./LE_Fixes/) | Bug-fix packages. |
| [`LE_Misc/`](./LE_Misc/) | Miscellaneous utility and supporting mods. |
| [`LE_Mods/`](./LE_Mods/) | Main gameplay, content, and feature mods. This package also contains custom song data and plugin assets. |
| [`LE_Moons/`](./LE_Moons/) | Moon content. |
| [`LE_Performance/`](./LE_Performance/) | Performance-related packages. |
| [`Ready2Update.json`](./Ready2Update.json) | Package update tracking data, grouped under `update-ready` and `uptodate`. |

### Files inside a package

- **`manifest.json`** identifies the package, gives its version and description, and declares its dependencies. The main package manifest ties together the category packages; category manifests list their required upstream packages.
- **`README.md`** and **`CHANGELOG.md`** document that package. Keep package-specific details and change history in the corresponding directory.
- **`icon.png`** is the package icon.
- **`config/`** contains configuration files and related data.
- **`plugins/`** contains plugin payloads and assets.

Keep paths and filename casing intact. Package managers use the package contents and their relative paths, so moving a file can change where it is installed or prevent a mod from finding it.

### Music specific docs

**`/LE_Mods/Custom Songs/Boombox Music/` & `/LE_Mods/plugins/CustomSongs/`** each contain a **`songs.json`** file.

These .json files are simply lists of songs included in the pack, as the songs themselves are ignored via the projects gitignore. If you want to request a song swap, simply change out the song name and artist name in the .jsons for your pull request.

## How package versions fit together

The main package depends on the Lethal-Extended category packages, and those packages can depend on third-party packages. When changing a dependency or package version:

1. Update the dependency entry in the manifest for the package that owns it.
2. If a category package's version changes, update the corresponding dependency version in `LethalExtendedModManager/manifest.json`.
3. Record additions, updates, and removals in the affected package's `CHANGELOG.md`.
4. Check that the package name and version references are consistent across the manifests before creating your pull request.

Use the existing manifest format and exact Thunderstore package identifiers. If you remove a mod, ensure that you also remove any dependencies it had (excluding ones required by other mods)