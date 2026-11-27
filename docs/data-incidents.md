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

## 2026-11-26 — Unexpected dates and invalid trip distances

### Issue

The Bronze table `workspace.taxi.bronze_yellow_trips` contains records outside the expected January–March 2026 project period and records with suspicious trip distances.

### Findings

**Unexpected pickup dates:**
- 1 record from December 2008.
- 1 record from January 2009.
- 6 records from December 2025.
- 2 records from April 2026.

A total of 10 records are outside the project period.

**Trip-distance quality:**
- 370,198 records have zero trip distance.
- 0 records have negative trip distance.
- 1,883 records have trip distance greater than 50 miles.
- 495 records have trip distance greater than 100 miles.
- 312 records have trip distance greater than 500 miles.
- Maximum reported trip distance is 328,522.2 miles.

The longest-distance records have unusually large distances compared with their trip durations and fare amounts, indicating likely invalid distance values.

### Investigation

- Queried pickup years and months.
- Inspected records with unexpected pickup dates.
- Inspected the 20 longest trips.
- Calculated the expected row count after applying the proposed date and distance filters.

### Decisions

- Preserve all original records in Bronze.
- Filter Silver to pickup timestamps from January 1, 2026 (inclusive) to April 1, 2026 (exclusive).
- Exclude zero-distance trips from the cleaned Silver table.
- Exclude trips with distances greater than 100 miles from the cleaned Silver table.
- Treat the 100-mile threshold as a project-specific quality rule, not an official TLC rule.

### Verification

- Date-filtered records: 11,077,196.
- Records after applying the distance rule: 10,706,503.
- Cleaned Silver table: `workspace.taxi.silver_yellow_trips`.

The cleaned Silver table contains 10,706,503 records.

### Status

Investigated and applied to Silver. Bronze remains unchanged.

### Timestamp quality findings

**Issue:** Some trips have invalid or zero-duration timestamps.

**Findings:**
- 5 records have drop-off timestamps earlier than pickup timestamps.
- 131,170 records have identical pickup and drop-off timestamps.
- All 131,170 zero-duration records have positive trip distances and positive total fares.

**Investigation:** Inspected all 5 records with drop-off before pickup and profiled the zero-duration records.

**Decision:**
- Exclude trips where drop-off is before pickup from Silver.
- Retain zero-duration trips in Silver for now because they have positive distance and fare.
- Exclude zero-duration trips from duration- and speed-based analysis where appropriate.
- Preserve all original records in Bronze.

**Verification:**
- Expected Silver rows after timestamp filtering: 10,706,498.
- Final Silver row count: 10,706,498.

**Status:** Investigated and applied to Silver.

### 2026-11-27 — Negative and zero fare amounts in Silver

**Finding**

During Silver-layer fare profiling, some records were found with negative or zero `fare_amount` and/or `total_amount` values.

The quality check identified:

| Quality category | Rows |
|---|---:|
| Negative fare or total | 81,482 |
| Zero fare or total, with no negative amount | 4,786 |
| Positive fare and total | 10,620,230 |
| **Total Silver rows** | **10,706,498** |

**Decision**

These records were retained in Silver because negative amounts may represent adjustments or other transaction types. Their exact meaning has not been established.

**Action taken**

Added the `fare_quality_flag` column to `workspace.taxi.silver_yellow_trips`.

Records were assigned one of these values:

- `NEGATIVE_FARE_OR_TOTAL`
- `ZERO_FARE_OR_TOTAL`
- `OK`

No rows were removed and no fare amounts were changed.

**Rule**

This is a project-specific data-quality classification, not an official NYC TLC rule. Gold-layer analyses may apply additional business rules depending on the question being answered.

### 2026-11-27 — Missing and zero passenger counts in Silver

**Finding**

Passenger-count profiling found missing and zero values in the Silver table.

| Quality category | Rows |
|---|---:|
| Missing passenger count | 2,784,602 |
| Zero passenger count | 38,714 |
| Positive passenger count | 7,883,182 |
| **Total Silver rows** | **10,706,498** |

No negative passenger counts were found. The maximum passenger count was 8.

**Decision**

Missing and zero passenger counts were retained because these records may still be useful for analyses that do not depend on passenger count.

**Action taken**

Added the `passenger_count_quality_flag` column to `workspace.taxi.silver_yellow_trips`.

Records were assigned one of these values:

- `MISSING_PASSENGER_COUNT`
- `ZERO_PASSENGER_COUNT`
- `OK`

No rows were removed and no passenger-count values were changed.

**Rule**

This is a project-specific data-quality classification. Gold analyses involving passenger counts should decide whether to exclude missing or zero values based on the business question.

### 2026-11-27 — Missing store-and-forward flags in Silver

**Finding**

Profiling `store_and_fwd_flag` found:

| Value | Rows |
|---|---:|
| `N` | 7,913,220 |
| `Y` | 8,676 |
| Missing (`NULL`) | 2,784,602 |
| **Total Silver rows** | **10,706,498** |

The number of missing values matches the missing passenger-count total. This suggests the fields may be missing together in some records, but this has not yet been verified.

**Decision**

All records were retained because missing store-and-forward information does not necessarily make a trip unusable for fare, distance, or other analyses.

**Action taken**

Added the `store_and_fwd_quality_flag` column to `workspace.taxi.silver_yellow_trips`.

Records were assigned one of these values:

- `MISSING_STORE_AND_FWD_FLAG`
- `OK`

No rows were removed and no original values were changed.

**Rule**

This is a project-specific data-quality classification. Analyses that require store-and-forward information should account for missing values.

### 2026-11-27 — Passenger count and store-and-forward missing values overlap

**Finding**

A cross-check confirmed that missing values in `passenger_count` and `store_and_fwd_flag` occur on exactly the same Silver records.

| Category | Rows |
|---|---:|
| Both fields missing | 2,784,602 |
| Only passenger count missing | 0 |
| Only store-and-forward flag missing | 0 |
| Neither field missing | 7,921,896 |
| **Total Silver rows** | **10,706,498** |

**Interpretation**

The two fields appear to be missing together in a common subset of records. The reason for this pattern has not been established.

**Action taken**

No additional transformation was applied. Both fields remain unchanged, and their existing quality flags are retained.

**Rule**

This relationship is documented as a data-quality observation. It should not be treated as proof of the cause of the missing values.

### 2026-11-27 — Payment type 0 in Silver

**Finding**

Payment-type profiling found the following values:

| Payment type | Rows |
|---:|---:|
| 0 | 2,784,602 |
| 1 | 6,855,075 |
| 2 | 917,394 |
| 3 | 32,637 |
| 4 | 116,790 |
| **Total** | **10,706,498** |

A cross-check confirmed that all payment type 0 records have both `passenger_count` and `store_and_fwd_flag` missing.

No records with payment types 1–4 have either of those fields missing.

**Decision**

Payment type 0 records were retained because they may still be useful for analyses that do not depend on a known payment method.

**Action taken**

Added the `payment_type_quality_flag` column to `workspace.taxi.silver_yellow_trips`.

Records were assigned one of these values:

- `UNKNOWN_PAYMENT_TYPE`
- `OK`

No rows were removed and no original payment-type values were changed.

**Rule**

This is a project-specific quality classification. Gold analyses that require a known payment method should exclude or separately report payment type 0.
