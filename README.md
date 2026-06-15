# ETL Testing Strategy

## Overview

This document outlines the end-to-end QA strategy for validating ETL pipelines and data migration projects, based on real-world experience validating a large-scale migration from on-premise systems to Google Cloud Platform (BigQuery), including 100+ business-critical reports migrated from IBM Cognos to Tableau.

---

## ETL Testing Phases

### Phase 1 — Source System Profiling (Pre-ETL)
Before any ETL run, baseline the source data:
- Record row counts per table, per partition
- Profile nulls, duplicates, and value distributions
- Document expected data types and formats
- Identify business rules and transformation logic from specs

### Phase 2 — Extract Validation
Verify data is correctly extracted from source:
- Source row counts match extraction log counts
- No data truncation during extraction
- Extraction timestamp and scope are correct

### Phase 3 — Transform Validation
Validate business rules and transformations:
- Calculated fields use correct formulas
- Lookup/reference data is correctly applied
- String transformations (case, trim) are applied consistently
- Date/timezone conversions are accurate
- Aggregations (SUM, AVG, COUNT) match expected values

### Phase 4 — Load Validation
Confirm data lands correctly in the target:
- Target row counts match source row counts
- Primary keys and unique constraints are respected
- Foreign key relationships are intact (referential integrity)
- No orphan records exist
- Data types in target match schema definitions

### Phase 5 — KPI Reconciliation
Side-by-side comparison of reports/dashboards:
- Extract KPI values from legacy system (e.g. Cognos)
- Extract KPI values from migrated system (e.g. Tableau)
- Compare with variance threshold (typically < 0.01%)
- Document and escalate any mismatches

### Phase 6 — UAT & Sign-off
- Business users validate dashboards match expected output
- Edge cases and historical data verified
- Performance benchmarks met
- Stakeholder sign-off obtained

---

## Test Case Categories

| Category | Description | Priority |
|---|---|---|
| Row Count | Source = Target record counts | Critical |
| Null Checks | No nulls in NOT NULL columns | Critical |
| Duplicate Checks | No duplicate PKs | Critical |
| Format Validation | Dates, emails, codes follow expected formats | High |
| Transformation | Business rules correctly applied | High |
| Aggregation | SUM/AVG/COUNT match source | High |
| Referential Integrity | FK relationships preserved | High |
| KPI Reconciliation | Legacy vs migrated report values match | Critical |
| Performance | Queries return within SLA thresholds | Medium |

---

## Defect Classification

| Severity | Example |
|---|---|
| Critical | Row count mismatch, revenue KPI variance > 0.01% |
| High | Null values in required columns, duplicate PKs |
| Medium | Date format inconsistency, orphan records |
| Low | Column naming differences, whitespace issues |

---

## Tools Used

| Purpose | Tool |
|---|---|
| Test automation | Python + pytest |
| Data querying | SQL (BigQuery / PostgreSQL) |
| Data validation | pandas |
| API testing | Postman |
| Test management | Jira |
| Reporting | pytest-html |
| CI/CD | GitHub Actions |

---

## Author

**Ashwini Deshpande** — ISTQB Certified QA Engineer
[LinkedIn](https://www.linkedin.com/in/dashwini) | [GitHub](https://github.com/ashwini-qa)
