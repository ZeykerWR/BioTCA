# Third-party data and notices

Any license granted for the original BioTCA code excludes third-party material. Keep this file and the accompanying notices with the source, supplementary dictionary and Windows distribution. No upstream endorsement is implied.

## CMUdict

[Carnegie Mellon University Pronouncing Dictionary](https://github.com/cmusphinx/cmudict), copyright 1993–2015 Carnegie Mellon University. The unmodified dictionary from [cmudict 1.1.1](https://pypi.org/project/cmudict/1.1.1/) retains the [two-clause notice and disclaimer](LICENSES/CMUdict-LICENSE.txt). Its terms apply to source and binary redistribution.

## Supplementary dictionary

The JSON contains two independently attributed groups. BioTCA distributes its adapted compilation under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). The original rights and notices for the underlying material remain in effect. This applies to the data, independently of the Python code.

- **medical and symbols**. [Medical Pronunciation Dictionary](https://github.com/team-telnyx/medical-pronunciation-dictionary/blob/f144cfd9676062218c1a1a046f70596b09afd84e/data/terms_master.json), copyright 2026 Telnyx, Inc., [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) with [original notice](LICENSES/LICENSE-DATA). We split terms and aliases, counted pronunciation segments, discarded inconsistent counts and selected acronyms. The result has 822 word entries and 141 symbols.
- **ipa**. [WikiPronunciationDict](https://github.com/DanielSWolf/wiki-pronunciation-dict/blob/bbad73d8648fe22f4ffbaff72cc1b61ac6c0aabc/dictionaries/en.json), copyright 2020 Daniel Wolf, [MIT notice](LICENSES/LICENCIA_WIKI.txt), derived from [English Wiktionary contributors](https://en.wiktionary.org/wiki/Wiktionary:Copyrights). We counted vowel nuclei in normalized pronunciations and retained 63,661 words with stable positive counts. The adapted table is shared under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). For a specific word, use its English Wiktionary entry and revision history to identify contributors. Upstream extraction and BioTCA calculations modified the original entries.

The JSON SHA-256 is `444b884d82239c4ef99814e0b978690acadb2608284561045a299ae246965be0`. The Windows package installs Python dependencies separately. Each package retains its own terms.
