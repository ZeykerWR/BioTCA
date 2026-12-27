# BioTCA

**Biomedical Title Complexity Analyzer** · 4.0.1 · Windows · English biomedical titles

BioTCA calculates title-level Fog and Flesch measures, counts acronyms and numbers and shows how individual words contributed to a score. Use the intermediate results to inspect why scores differ. These measures do not establish comprehension or reading grade.

**Software authors** · [Aitor Vázquez Barrios](https://orcid.org/0000-0001-7196-4374) and [Ramón Baeza Trinidad](https://orcid.org/0000-0002-7854-3115)

**Affiliations shared by both authors**

1. Grupo de Investigación en Cuidados y Salud (GRUPAC), Universidad de La Rioja, Logroño, Spain
2. Hospital Universitario San Pedro, Logroño, Spain

![BioTCA on Windows](docs/windows.png)

## Access and citation

This repository contains documentation, citation metadata and synthetic examples. The implementation is private. The [BioTCA Noncommercial Use License 1.0](LICENSE.md) permits noncommercial personal, educational and research use of the unmodified program. Cite both authors, the software and its version when reporting results. Commercial use, redistribution and derivative versions require written permission, subject to statutory exceptions. See the [Spanish terms](LICENSE.md) and [separate dictionary notices](THIRD_PARTY.md).

[Request access on Zenodo](https://doi.org/10.5281/zenodo.25691688) · State your intended use and confirm acceptance of the license.

> Vázquez Barrios, A., & Baeza Trinidad, R. (2026). BioTCA: Biomedical Title Complexity Analyzer (version 4.0.1) [Computer software]. Zenodo. https://doi.org/10.5281/zenodo.25691688

## Try the Windows package

1. Obtain the official Windows package, extract it and read and accept the terms in LICENSE.md before installation. Use a 64-bit Windows installation with CPython 3.12 and Tk. Setup uses uv when available or the Windows Python launcher.
2. Run `setup-windows.cmd` from Command Prompt. It downloads dependencies and checks the five synthetic examples. Start `start-windows.cmd` after setup.
3. Choose [titles.csv](examples/titles.csv) as input and a new XLSX file as output. Map **Title column** to **title** and press **Process**. The first example has six units, eight syllables and a Fog 3 score of 2.4. Compare the output with [expected.csv](examples/expected.csv).

For an offline batch run after installation:

```bat
start-windows.cmd --batch examples\titles.csv title demo.xlsx
```

With OpenAlex disabled, scoring stays local. Enabling it sends bibliographic queries to OpenAlex and may include a contact email and API key. Use only public citations. Keep credentials, logs and identifiable data private.

[Scoring and limitations](docs/METHODS.md) · [Citation file](CITATION.cff) · [Version notes](CHANGELOG.md)
