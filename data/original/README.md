# Data Notice

**The files in this folder do not contain real personal data.**

All personally identifiable information (PII) in the source customer emails (names, addresses, contract and account numbers, meter numbers, IBANs, phone numbers, email addresses, etc.) was replaced with synthetic values generated with [Faker](https://faker.readthedocs.io/) **before** the data was added to this repository. No version of these files in the repository's history contains the real values.

## Contents

| Path | Description |
|---|---|
| `golden_dataset_pseudonymized/` | The email texts with pseudonymized (fake) PII. This is the input to our anonymization pipeline, and the reference texts for the manually annotated gold standard. |
| `golden_dataset_anonymized_granular/` | The same emails with every PII span replaced by a granular placeholder such as `<<VORNAME>>` or `<<VERTRAGSNUMMER>>`. |
| `original_with_spans.json`, `ground_truth.json`, `doccano/` | Character-level PII annotations for the pseudonymized texts. |
| `ground_truth_split/` | Train / validation / test splits of the annotations. |

"Pseudonymized" means that the PII was replaced with realistic synthetic values, so the texts still look like real customer emails. "Anonymized" means that the PII was replaced with placeholder labels.
