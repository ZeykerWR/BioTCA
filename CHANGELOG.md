# Release notes

## 4.0.1

First public distribution candidate of Biomedical Title Complexity Analyzer, previously named AFI. This version applies the revised plural rules used for the internal evaluation. The exported version field keeps its historical name.

The distribution copy reports the exception class instead of raw OpenAlex request details in warnings. This change protects request parameters. It does not modify tokenization, dictionaries, score calculations or column names. A regression test checks warning text without contacting OpenAlex.

The Windows executable is unsigned. Only local scoring, packaging and simulated OpenAlex responses were checked. Live OpenAlex results are outside the reproducibility checks.
