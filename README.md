# MuktoPhonetic — মুক্ত ফোনেটিক

**Mukto Phonetic (মুক্ত ফোনেটিক)** হলো [Mukto Keyboard](https://mukto.bd)-এর অফিসিয়াল বাংলা ফোনেটিক লেআউটের কী-ম্যাপ ও রিলিজ প্যাক। English অক্ষরে টাইপ করলেই বাংলা হবে — যেমন `ami banglay gan gai` → আমি বাংলায় গান গাই।

Official versioned **Mukto Phonetic** layout pack for **Mukto Keyboard** (`mukto_phonetic_v1` format).

## উদাহরণ / Examples

| টাইপ | ফলাফল |
|---|---|
| `ami` | আমি |
| `bangla` | বাংলা |
| `kemon acho` | কেমন আছো |
| `oyyap` | অ্যাপ |
| `hoiche` | হইছে |
| `quran` | কুরান |
| `barhi` | বাড়ি |
| `caxqd` | চাঁদ |

## মূল নিয়ম / Key rules

- `y` শুধু য় ও য-ফলা; য সবসময় `z` দিয়ে (`zabo` → যাবো)
- `q` হুবহু `k`-এর মতো কাজ করে (`quran` → কুরান); চন্দ্রবিন্দু `xq` (`caxqd` → চাঁদ)
- `rri` = ঋ, `rh` = ড়, `rhh` = ঢ়
- ট/ঠ/ড/ঢ = `thh`/`thhh`/`dhh`/`dhhh`
- শব্দের শুরুতে `oyy` = অ্য (`oyyap` → অ্যাপ); `oy` = অয় (`oyon` → অয়ন)
- `zz` = য-ফলা (্য), `zzz` = হসন্ত (্)
- ঐ-কার (ৈ) শুধু `oii` দিয়ে, ঔ-কার (ৌ) শুধু `ouu` দিয়ে
- খণ্ড ত শুধু `tq` দিয়ে (`utqsob` → উৎসব)

## ডাউনলোড / Download

সর্বশেষ রিলিজের ফাইল সবসময় একই লিংকে পাওয়া যাবে:

```
https://github.com/JSOrganizations/MuktoPhonetic/releases/latest/download/manifest.json
https://github.com/JSOrganizations/MuktoPhonetic/releases/latest/download/mukto_phonetic_map.json
https://github.com/JSOrganizations/MuktoPhonetic/releases/latest/download/mukto_phonetic_words.json
https://github.com/JSOrganizations/MuktoPhonetic/releases/latest/download/mukto_phonetic_extras.json
https://github.com/JSOrganizations/MuktoPhonetic/releases/latest/download/mukto_map_v3_words.json
```

## Release Assets

| File | Purpose |
|---|---|
| `manifest.json` | Release metadata (`version`, `versionName`, `license`, `minAppVersionCode`) and `sha256` checksums + byte sizes for every asset. |
| `mukto_phonetic_map.json` | Compiled phonetic grammar & key-mapping rules, ready for direct loading into Mukto Keyboard's native engine. |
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
