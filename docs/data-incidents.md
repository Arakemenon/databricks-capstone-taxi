# NYC Yellow Taxi Data – Data Incidents

## 1. Purpose

This document records unexpected issues encountered during data ingestion, processing, transformation and validation.

Each incident will include its discovery date, description, impact, resolution and status.

## 2. Incident Log

No incidents have been documented yet.

| Incident ID | Date | Description | Impact | Resolution | Status |
|---|---|---|---|---|---|
| None | - | No incidents recorded yet | - | - | - |

## 3. Incident Categories

The following categories will be used when documenting incidents:

- Source data issues
- File ingestion failures
- Schema mismatches
- Data quality issues
- Transformation errors
- Databricks execution failures
- Storage and permission issues

## 4. Incident Documentation Template

Use the following template when a new incident occurs.

### Incident ID: INC-001

- **Date discovered:**
- **Category:**
- **Description:**
- **Root cause:**
- **Impact:**
- **Resolution:**
- **Status:** Open / Resolved

## 5. Lessons Learned

Lessons learned and preventive actions will be added as incidents are investigated and resolved.

## 2026-11-26 — Unexpected pickup years in Bronze

**Issue:** The Bronze table contains 8 records with pickup years outside the expected January–March 2026 project period.

**Findings:**
- 1 record has a pickup date in 2008 and a drop-off date in 2009.
- 1 record has a pickup date in 2009.
- 6 records have pickup dates on December 31, 2025.
- Among the 2025 records, 2 have matching pickup timestamps with opposite fare amounts, suggesting a possible fare reversal or adjustment.

**Decision:**
- Preserve all records in Bronze.
- Investigate and document unexpected dates.
- Exclude records outside the project reporting period from Silver, using an explicit date-range rule.
- Do not remove records from Bronze merely because their fares are negative.

**Status:** Investigated; Silver quality rules to be implemented.


## 2026-11-26 — Unexpected pickup dates in Bronze

**Issue:** The Bronze table `workspace.taxi.bronze_yellow_trips` contains 10 records outside the expected January–March 2026 project period.

**Findings:**
- 1 record from December 2008.
- 1 record from January 2009.
- 6 records from December 2025.
- 2 records from April 2026.
- Two December 2025 records have matching pickup timestamps and opposite fare amounts, suggesting a possible fare reversal or adjustment.

**Investigation:** Queried pickup years, inspected the unexpected records, and grouped the data by pickup month.

**Decision:**
- Preserve all records in Bronze.
- Filter Silver to pickup timestamps from January 1, 2026 (inclusive) to April 1, 2026 (exclusive).
- Keep records with negative fares in Bronze; investigate and apply appropriate quality rules in Silver rather than deleting them from raw data.

**Verification:** The date filter returns 11,077,196 records, matching the expected January, February, and March 2026 data.

**Status:** Investigated; date filter verified.
