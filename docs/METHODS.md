# Scoring and reproducibility

Each title counts as one sentence. Let N be the number of tokens and S the sum of assigned syllables. Let Ck count ordinary word tokens with at least k syllables. Acronyms, numbers and mixed acronym-number tokens contribute one syllable each and are excluded from Ck. A mixed token counts in both descriptive flags but only once in N. Empty titles have missing scores.

| Field | Calculation |
| --- | --- |
| n_words | N, including symbols and numbers |
| mean_syllables_per_word | S / N |
| fog_title_3 | 0.4 × (N + 100 × C3 / N) |
| fog_title_4 | 0.4 × (N + 100 × C4 / N) |
| flesch_title | 206.835 − 1.015 × N − 84.6 × S / N |
| acronym_ratio, number_ratio | Corresponding token count divided by N |

For example, one additional complex word in a ten-token title changes Fog by four points at constant N. Inspect disagreements at token level before interpreting group differences.

Tokenization applies context rules for hyphens, digits and abbreviations. Syllable estimation uses the first CMUdict pronunciation, supplementary tables, spelling and inflection rules, and a fallback estimate. For compounds the component detail can be inspected separately. The pipeline records both dictionary hashes. The batch interface enables the audit automatically.

The optional ICTC sums four within-file population z scores for N, the four-syllable complex word ratio, acronym ratio and number ratio. It requires all four components. Process the intended reference population together. Combining scores standardized in different files changes the reference population.

Only the Windows build was tested. The lexical rules target English. Agreement with a computational reference is not evidence that readers will understand a title. The five examples are regression checks. They do not reproduce the study population, comparator software or manuscript tables.
