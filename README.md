# MuktoPhonetic Release Pack

Official versioned **Mukto Phonetic** layout pack for **Mukto Keyboard** (`mukto_phonetic_v1` format).

## Release Assets

| File | Purpose |
|---|---|
| `manifest.json` | Release metadata (`version`, `versionName`, `license`, `minAppVersionCode`) and `sha256` checksums + byte sizes for every asset. |
| `mukto_phonetic_map.json` | Compiled phonetic grammar & key-mapping rules (`case_sensitive_chars`, `consonants`, `vowel`, `numbers`, `mapping`), ready for direct loading into Mukto Keyboard's native engine. |
| `mukto_phonetic_words.json` | Curated phonetic word-fix overrides (`keyword → বাংলা`). |
| `mukto_phonetic_extras.json` | Optional post-conversion regex corrections, similar-letter equivalence groups, and phonetic folding map. |
| `mukto_map_v3_words.json` | Editable v3 source definition used to generate this release pack. |

## Verification & Integration

- Download `manifest.json` first and compare `version` against the currently installed pack version.
- Verify every downloaded `.json` asset against its `sha256` checksum in `manifest.json` before swapping files on disk.
- All files in this release are plain UTF-8 JSON and can be loaded directly without compiling binary assets.

## License

Licensed under the **MuktoPhonetic Attribution & Name-Preservation License (v1.0)** — see [LICENSE](LICENSE).

- Free to use, integrate, and distribute, **provided** that original credit (`JSOrganizations / MuktoPhonetic`) and the layout name (**Mukto Phonetic** / **মুক্ত ফোনেটিক**) are preserved and not removed or rebranded.
