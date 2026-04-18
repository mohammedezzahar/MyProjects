# Bank Reconciliation Pipeline

## Overview
An automated end-to-end Python and SQL ETL pipeline built to instantly match transactions between external bank statements and internal corporate accounting ledgers.

## Moroccan Market Context (BAM & Digitization)
As **Bank Al-Maghrib (BAM)** accelerates Morocco's financial sector modernization, digital transformation is becoming a top priority for corporate accounting. BAM's initiatives to support secure, interoperable payment systems and fintech integration necessitate that businesses adopt robust back-office automation. This reconciliation pipeline reflects adherence to the high standards required by modern Moroccan banking ecosystems, reducing manual intervention in favor of speed and accuracy.

## Challenge
Processing thousands of transactions across multiple bank accounts manually was creating a severe bottleneck during monthly closings. Inconsistent vendor descriptions, date offsets, and human data-entry errors complicated the matching process.

## Methodology
- **Data Extraction**: Automated the retrieval of statements from various banking APIs and PDF formats into a unified CSV/SQL structure.
- **Fuzzy Matching Logic**: Implemented Levenshtein distance algorithms to match slightly varied transaction descriptions between internal and external records.
- **Exception Reporting**: Developed a dashboard to isolate unmatched entries for manual review, significantly speeding up the audit cycle.

## Impact & Results
- **15 hrs/week Saved** for the finance team.
- **95% Error Reduction** via automated matching.
- **100% Transaction Coverage** achieving Big 4-grade audit patterns.

## Tech Stack
`Python`, `Pandas`, `SQL`, `Excel VBA`
