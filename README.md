# NHS Genomic Test Finder

Claude skill for looking up NHS England genomic tests for rare and inherited diseases, based on the National Genomic Test Directory v9.0 (April 2026, 2026/27 commissioning year).

Covers 457 clinical indications across Neurology, Cardiology, Endocrinology, Haematology, Metabolic, Oncology, Prenatal, and more.

## What it does
- Search by condition name, syndrome, or gene
- Look up specific R-codes and test IDs
- Filter by commissioning category or specialty group
- Surface what has changed since the last version
- Cross-references with the monogenic-obesity-diagnosis skill for obesity-related indications

## Data
Reference: `skills/nhs-genomic-test-finder/references/genomic-test-directory.csv`
457 rows | Columns: indication_id, test_id, clinical_indication, target_genes, test_method, commissioning_category, specialist_group, eligibility_section, changes_since_last_version

Source: NHS England National Genomic Test Directory for Rare and Inherited Disease v9.0, April 2026.

## Cowork Plugin

This skill is packaged as a Cowork plugin for Claude desktop.

### Plugin metadata

| Field       | Value                                                     |
|-------------|-----------------------------------------------------------|
| Name        | `nhs-genomic-test-finder`                                 |
| Version     | `1.0.0`                                                   |
| Author      | Om Lakhani / Mellitus Health Tech                         |
| License     | MIT                                                       |
| Keywords    | NHS, genomics, rare disease, R-codes, genetics, UK        |

### Installation

1. Clone or download this repo
2. Drop the folder into your Cowork plugins directory
3. Restart Claude desktop
4. The skill becomes available as `/nhs-genomic-test-finder`

### Folder structure

```
nhs-genomic-test-finder/
├── .claude-plugin/
│   └── plugin.json
├── skills/
│   └── nhs-genomic-test-finder/
│       ├── SKILL.md
│       └── references/
│           └── genomic-test-directory.csv   ← 457-row reference table (466 lines incl. header + notes)
└── README.md
```

## Disclaimer

This skill is a clinical decision-support tool for qualified healthcare professionals. It does not replace clinical judgement or local genetics team advice. Always verify against the current NHS Genomic Test Directory before ordering a test.

## Author
Om Lakhani / Mellitus Health Tech
dromlakhani@mellitushealthtech.com
