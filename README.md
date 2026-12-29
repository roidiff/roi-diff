# roi-diff

**Deterministic Offline Validator, Cross-Cycle Diff & Multi-Source Reconciliation CLI for EU DORA Register of Information (`xBRL-CSV` / EBA Reporting Framework 4.0 `DORA010100`).**

## Scope & Architecture
- **100% Local & Zero-Egress:** Runs entirely offline on Python 3.12 (`Polars` + locked in-memory `DuckDB` + `Pydantic v2`). Zero cloud uploads, zero telemetry, zero LLM inference, and zero GDPR DPA required.
- **Full EBA 4.0 Taxonomy Coverage:** Validates all 15 templates (`b_01.01.csv` to `b_99.01.csv`) and all 120 columns, including packaging gatekeepers (`Checks 103, 306, 714 rs: prefix, 720, 805–809`).
- **2027 Filing Cycle Controls:** Covers the 6 CSSF December 2026 targeted data-quality controls and ESA Wave 2 Ultimate Parent Undertaking relational checks (`B_05.01.c0110`).
- **Deterministic Outputs:** Byte-reproducible `report.json` and `findings.sarif` (OASIS SARIF 2.1.0) with four strict technical statuses (`PASS`, `FAIL`, `UNKNOWN`, `NOT_APPLICABLE`).

## Quick Start (v0.1 Public Release — January 2027)
```bash
uvx roi-diff check ./ENTITYLEI00000000000.CON_LU_DORA010100_DORA_2026-12-31_20270120120000000.zip
```

## Commercial Offline Bundles (2027 Cycle)
Extended offline capabilities—including bundled **GLEIF Level 1 & Level 2 Parquet** verification, **2025 vs. 2026 Cross-Cycle Diff**, **ERP Master-Data Join**, **NCA Rejection Feedback Parser**, and **White-Label HTML Remediation Boards**—are available for single entities and ManCo/advisory teams via the official product page once domain deployment completes.

## Regulatory Notice
`roi-diff` executes deterministic technical syntax and relational checks only. It does not provide legal, regulatory, or supervisory advice and makes zero guarantee of NCA portal acceptance.
