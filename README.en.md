# Tomb of Annihilation — Text only — Spanish Translation

[Español](README.md) | **English**

[![Latest release](https://img.shields.io/github/v/release/foundryvtt-sinregistrar/translate-dnd5e-tomb-annihilation-es?label=release)](https://github.com/foundryvtt-sinregistrar/translate-dnd5e-tomb-annihilation-es/releases/latest)
[![Total downloads](https://img.shields.io/github/downloads/foundryvtt-sinregistrar/translate-dnd5e-tomb-annihilation-es/total?label=total%20downloads)](https://github.com/foundryvtt-sinregistrar/translate-dnd5e-tomb-annihilation-es/releases)

Translation for Foundry VTT using Babele. Module ID: `translate-dnd5e-tomb-annihilation-es`.

## Compatibility

Versions declared in the **1.14.3** manifest. “—” marks an unspecified value.

| Component | Minimum version | Verified version |
| --- | --- | --- |
| Foundry VTT | 14.368 | 14.370 |
| dnd5e | 6.0.3 | 6.1.1 |
| Babele | 2.9.1 | — |
| `dnd-tomb-annihilation` | 2.0.0 | — |

Install **Tomb of Annihilation** separately and meet Babele’s dependencies.

Testing on Foundry 14.370 and dnd5e 6.1.1 covered a full import and persistence after reloading. [Import validation (Spanish)](https://github.com/foundryvtt-sinregistrar/translate-dnd5e-tomb-annihilation-es/blob/v1.14.3/dev-tools/VALIDACION-DND5E-6.1.1.md)

Checked on September 28, 2026 with Foundry 14.368, dnd5e 6.0.3 and Babele 2.9.1: loaded 698 documents across 5 compendiums, checked names and explicit text fields, and imported and visually reviewed one sample. This is not an exhaustive linguistic or functional review; some English labels from the original content remain.

## Installation

1. In Foundry’s Add-on Modules browser, select **Install Module**.
2. Paste this URL into the manifest field and install the translation.

   ```text
   https://github.com/foundryvtt-sinregistrar/translate-dnd5e-tomb-annihilation-es/releases/latest/download/module.json
   ```

To install from a ZIP, download `translate-dnd5e-tomb-annihilation-es.zip` from [releases](https://github.com/foundryvtt-sinregistrar/translate-dnd5e-tomb-annihilation-es/releases). With Foundry stopped, extract the folder into `Data/modules/` and check for the manifest at `Data/modules/translate-dnd5e-tomb-annihilation-es/module.json`. Then start Foundry.

## Activation and use

1. Open a dnd5e world.
2. Enable Babele, its dependencies, Tomb of Annihilation, and this translation.
3. Set Foundry’s language to **Spanish (Español)** and reload the world.
4. Open one of the compendiums listed under the translation scope and check its names and descriptions.

Babele automatically registers Spanish (`es`) and regional variants such as `es-ES`.

### Before importing the adventure

Disable **Sync imported Adventure token names** in Babele and try a fresh import in a test world.

## Translation scope

Text-only test variant. Includes five compendiums and 126 interface keys. Project reports record the textual review as closed; complete functional validation remains pending. The package replaces 47 Spanish image paths with paths from the official module and does not include images. Labels within those images remain in their original language.

- `dnd-tomb-annihilation.actors.json`.
- `dnd-tomb-annihilation.adventures.json`.
- `dnd-tomb-annihilation.items.json`.
- `dnd-tomb-annihilation.macros.json`.
- `dnd-tomb-annihilation.tables.json`.

## Updating

Update through Foundry or replace the folder with the published ZIP while Foundry is stopped. Reload the world. Previously imported copies do not synchronize automatically: review differences before replacing documents with your own changes.

[Changelog](CHANGELOG.md)

## Limitations

The full and text-only variants share a module ID. Install one variant at a time. Rebuilding the full variant requires the project’s private Spanish assets.

Coverage and QA results apply to the cases described under Compatibility. The translation ZIP contains the files Babele needs and excludes private sources, PDFs, OCR, and full official exports.

## Support

Report problems in [issues](https://github.com/foundryvtt-sinregistrar/translate-dnd5e-tomb-annihilation-es/issues), including versions, affected compendium/document, steps, expected and observed results, and whether it is an imported copy.

## Development

The [development guide](https://github.com/foundryvtt-sinregistrar/translate-dnd5e-tomb-annihilation-es/blob/main/DEVELOPER.md) is available in the repository and excluded from the installable ZIP.

## License and credits

Original contributions by `foundryvtt-sinregistrar` are available under the [MIT license](LICENSE.md), within the scope stated there. The translated source content and other third-party materials retain their rights and terms; MIT grants no additional permissions over them.

Unofficial translation, not affiliated with Wizards of the Coast or Foundry VTT. Official product materials belong to their respective owners. Module author: [foundryvtt-sinregistrar](https://github.com/foundryvtt-sinregistrar).
