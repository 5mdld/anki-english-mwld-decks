# 【egg rolls】60k English Words＋Audio＋Examples

An extensive Anki English vocabulary deck ordered by COCA 60,000 word frequency, built primarily from **Merriam-Webster's Learner's Dictionary** with supplementary **Wiktionary** pronunciation fallbacks. Study one meaning per card with American IPA and audio, authentic example sentences, collapsible extra examples, and optional proofread Simplified Chinese translations.

**[Download from GitHub →](https://github.com/5mdld/anki-english-mwld-decks/releases)**  |  **[Download from AnkiWeb →](https://ankiweb.net/shared/info/365554322)**

## Overview

| Metric | Details |
| :--- | :--- |
| **Frequency Scope** | COCA 60,000 word-frequency list (`01k` – `60k`) |
| **Unique Headwords** | 26,264 |
| **Total Cards** | 58,937 atomic sense cards |
| **Subdecks** | 20 frequency bands (`01k` to `60k`) |

### Data sources

- **Dictionary & Audio:** [Merriam-Webster's Learner's Dictionary](https://dictionaryapi.com/) provides definitions, grammar patterns, usage labels, usage notes, spelling variants, examples, American IPA, and native audio URLs.
- **Word Frequency:** Rankings follow the Corpus of Contemporary American English (COCA) 60k list.
- **Supplementary Pronunciation:** [Wiktionary (via Kaikki.org)](https://kaikki.org/) fills remaining American IPA and audio gaps where Merriam-Webster recordings are unavailable.
- **Translations:** Optional Simplified Chinese definitions and example translations are AI-generated and proofread for accuracy (off by default). You can replace the `DefinitionTR`, `ExampleTR1`–`ExampleTR3`, and `ExampleTRMore` fields with any target language you prefer.
- **Exclusions:** Words, abbreviations, affixes, geographical names, inflection-only pointers, and undefined run-on derivatives without standalone definitions in Merriam-Webster's Learner's Dictionary are omitted to ensure accuracy and consistency.

## Deck structure

```text
eggrolls-FREQ60K-MWLD-v1
├── 01k (most frequent words)
├── 02k
├── 03k
├── ...
└── 60k (least frequent words)
```

- Study the root deck or focus on individual frequency bands starting from `01k`.
- **Atomic cards:** Each card teaches one standalone sense. High-frequency words may surface multiple cards early, including less common meanings.
- **Sense-priority tags:** Words with two or more definition cards carry `core`, `extend`, and `rare` tags (`eggrolls-FREQ60K-MWLD-v1::core`, etc.) so you can prioritize essential meanings first. Suspend or delete any card that does not fit your goals.

## Card features

![Card fronts, backs, and translations in light and dark themes](https://pub-90b0b2afa26447b8b824c3d05d8e274f.r2.dev/2026/12/25/8c0e1d92-6fa8-431b-a92e-584c4dfa723f.png)

*Some previews have translations enabled; Chinese translations are off by default.*

- **Front:** Headword, sense-priority badge (`CORE` / `EXTEND` / `RARE` on multi-sense words), part of speech, spelling variant (when applicable), and one randomly selected example sentence from the card—keeping IPA and audio hidden on the front for pure reading and context recall.
- **Back:** Separated grammar patterns, usage labels, usage notes, English definition, up to three core examples, and a collapsible **More Examples** section when additional examples are available.
- **Pronunciation & Audio:** Official American IPA and audio from Merriam-Webster (with Wiktionary En-US fallbacks where needed). Headword audio autoplays on the back when enabled (requires an internet connection).
- **Translations:** Optional Simplified Chinese translations (off by default). When enabled, translations stay blurred until you tap an individual bar, click the translation icon, or press the configured shortcut key (default `L`).
- **Example Sentence TTS:** Click the sparkle (`✦`) speaker icon beside any example sentence to hear online AI speech (requires an internet connection).
- **Quick Lookup:** Click the Merriam-Webster logo (top-right corner) to look up the word online.
- **Appearance:** Pure-CSS fluid responsive grouped-card layouts in light and dark themes with borderless icon controls and bundled OFL-compliant subsetted WOFF2 fonts (`MWLD Sans`, `MWLD Han SC`, and `MWLD IPA`) for consistent rendering across desktop, iOS, and Android.

## Download and import

1. Install [Anki](https://apps.ankiweb.net/), then open **File → Import** and select the `.apkg` file.
2. Enable **Import any deck presets** if offered, to use the included review and audio settings.
3. Select `eggrolls-FREQ60K-MWLD-v1` or start from `01k` to review by frequency.
4. To study across devices, sync your collection and media after importing or changing User Settings.

**Upgrading from an earlier release:** In Anki Desktop's import dialog, enable **Merge note types** (the refactored release updates the note type to 20 structured fields) and allow Anki to **Update notes** and **Update note types**. Your existing review history and scheduling will be preserved, and retained cards stay in their original subdecks. Because Anki does not automatically delete removed cards on import, you can check the latest `eggrolls-FREQ60K-MWLD-v1::v...` version tag on any updated card in the Browser, search `deck:eggrolls-FREQ60K-MWLD-v1 -tag:eggrolls-FREQ60K-MWLD-v1::vYY.MM.DD` (replacing `vYY.MM.DD` with that version tag), and delete any obsolete cards from older releases.

## User settings

On desktop Anki, open **Browse** → select a card from this deck → **Cards…** → **Styling**. Edit the `--cfg-*` variables in the `.card { ... }` block at the top of the stylesheet, keeping the trailing semicolon on each line, then save and close.

These settings apply to all cards using the `eggrolls-FREQ60K-MWLD-v1` note type.

| Setting | Default | Behavior |
| :--- | :--- | :--- |
| `--cfg-show-pronunciation` | `true` | `true`: show American IPA and headword audio controls. `false`: hide both. |
| `--cfg-example-tts` | `true` | `true`: show sparkle (`✦`) online AI TTS buttons for example sentences. `false`: hide them. |
| `--cfg-headword-autoplay` | `true` | `true`: autoplay the headword recording on the back. `false`: disable template autoplay. |
| `--cfg-show-chinese` | `false` | `true`: enable Simplified Chinese definition and example translations. `false`: hide them completely. |
| `--cfg-translations-visible` | `false` | `true`: show enabled translations immediately on the back. `false`: blur them until tapped or toggled via icon/shortcut. |
| `--cfg-translation-shortcut` | `'L'` | Single key to toggle all enabled translations (e.g. `'L'`). `false`: disable the keyboard shortcut. Avoid Anki's built-in keys. |
| `--cfg-show-priority` | `true` | `true`: show the sense-priority badge (`core` / `extend` / `rare`) beside the part of speech on multi-sense words. `false`: hide it. |
| `--cfg-show-more-examples` | `true` | `true`: show the collapsible **More Examples** section when available. `false`: hide it. |
| `--cfg-expand-more-examples` | `false` | `true`: expand **More Examples** automatically. `false`: keep them collapsed until clicked. |
| `--cfg-max-width` | `640px` | Maximum card width (e.g. `640px`). `none`: remove the width limit. |

### Review and audio options

Open the gear icon beside the deck → **Options** to adjust daily limits and study order. Audio playback is controlled directly by `--cfg-headword-autoplay` and `--cfg-example-tts` in User Settings above.

The root deck and all 20 subdecks share the same preset. After importing an update that replaces the card templates, re-check your User Settings above.

## Licensing & Third-Party Content Notice

This repository and deck contain materials governed by different terms; no single license applies to the whole project. See the full [LICENSE](LICENSE) for scope and reuse conditions.

- **Original materials by egg rolls:** To the extent that egg rolls owns the relevant rights, original documentation, translations, selection and organization, card design, templates, code, and other original contributions are dedicated to the public domain under [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). This does not include third-party material or rights that egg rolls does not own.
- **Bundled subsetted fonts:** The subsetted WOFF2 fonts (`_MWLDSans-*.woff2`, `_MWLDHanSC-Regular.woff2`, `_MWLDIPA-Regular.woff2`) are derived from open-source fonts licensed under the [SIL Open Font License 1.1](https://openfontlicense.org/) (renamed in compliance with Reserved Font Name requirements). Full copyright notices, upstream sources, and license text are included in [`deck-source/medias/_MWLD-font-licenses.txt`](deck-source/medias/_MWLD-font-licenses.txt) and [`deck-source/medias/_font_sources.json`](deck-source/medias/_font_sources.json).
- **Wiktionary text and Kaikki.org structured data:** Derived text and data are redistributed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), with attribution to English Wiktionary contributors and Kaikki.org. The data has been filtered, reorganized, and formatted for this deck. Reuse must preserve attribution, indicate changes, link the license, and follow its ShareAlike requirements.
- **Wiktionary/Wikimedia audio and other media:** Each file retains the file-specific license and attribution requirements shown on its original source page. These files are not automatically covered by CC BY-SA 4.0 or CC0; verify each file before reuse.
- **Merriam-Webster:** Definitions, examples, pronunciation data, audio, logos, product names, and trademarks are © Merriam-Webster, Incorporated and/or its licensors. They are excluded from CC0 and CC BY-SA 4.0, and this repository grants no rights to them. Downloading the repository or deck does not itself grant permission to redistribute or commercially use that material. Any use must independently comply with the [Dictionary API Terms of Service](https://dictionaryapi.com/info/terms-of-service), [Brand Guidelines](https://dictionaryapi.com/info/branding-guidelines), applicable law, and any separate written permission that may be required.

## Acknowledgments

Special thanks to:

- [Merriam-Webster's Learner's Dictionary](https://dictionaryapi.com/)
- [Kaikki.org](https://kaikki.org/) — Wiktionary data extract used for supplementary IPA and audio
- [Ecattea/COCA-English-Anki-Deck](https://github.com/Ecattea/COCA-English-Anki-Deck) — for structural and workflow inspiration
- Everyone who has shared feedback, bug reports, and suggestions to help improve this deck
