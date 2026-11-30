# Reflection Brief — Evaluation and Observability Capstone

**Name:** Siva Krishna Sathvik 
**Date:** 30 November 2026

---

## 0. Environment

| Field | Value |
|---|---|
| OS & version | Linux |
| Python version | Python 3.13.0 |
| Date run | 30 November 2026 |
| Ran any system live? (which) | Yes — System 1, Insurance Policy Extraction Pipeline. Anthropic API returned `200 OK`. |

---

## 1. Validated, Routed Pipeline

| Evidence | Value |
|---|---|
| Passing test count | [Copy total from `01-policy-pipeline/tests.txt`] |
| Routing output file | `01-policy-pipeline/routing_decisions.json` |
| auto_approve / human_review / spot_check counts | 0 / 8 / 1 |

### 1a. Retry Boundary

The perturbation test was executed using `tests/test_us01_retry.py`.

The test `test_ac_01_04_missing_source_halts_immediately` passed successfully. The complete test file reported **14 passed**.

The missing-source scenario resulted in exactly one API call before escalation. When the system detects that a required field has no supporting source evidence, it stops immediately instead of repeatedly invoking the extraction model.

Retrying is ineffective in this situation because the required information is absent from the source document. Additional model calls cannot recover information that does not exist. They would only increase API costs and processing time.

Escalating the issue allows a human reviewer to investigate the missing information.

**Escalation evidence:** `test_ac_01_04_missing_source_halts_immediately PASSED`.

### 1b. Reading the Router

One example is policy `POL-2025-006`.

Its routing decision was `human_review`, despite having high confidence scores across all extracted fields:

- coverage_limit: 1.0
- deductible: 1.0
- endorsements: 0.95
- exclusions: 0.95
- policy_type: 1.0
- premium_amount: 1.0

The decision was triggered by `reviewer_disagreement=['deductible']`.

The reviewer disagreement signal directed this policy to human review. If the router had relied exclusively on model confidence, it might have automatically approved the extraction despite the disagreement about the deductible.

This demonstrates why reviewer feedback is an important input to automated routing decisions.

### 1c. Where the Aggregate Lies

The calibration report produced the following results:

| Policy Type | Field | Samples | Confidence | Accuracy | Brier Score |
|---|---|---:|---:|---:|---:|
| auto | premium_amount | 3 | 0.95 | 1.00 | 0.003 |
| home | deductible | 1 | 0.90 | 1.00 | 0.010 |
| umbrella | exclusions | 2 | 0.93 | 0.00 | 0.865 |

**Overall Brier score: 0.291**

The most significant finding concerns `umbrella × exclusions`. The model predicted 93% confidence, but the observed accuracy was 0%.

Analyzing results by `policy_type × field` helps identify weaknesses that may be hidden by an overall aggregate score.

It reveals specific combinations where the model is highly confident but produces incorrect results. These findings can be used to introduce stricter validation, additional human review, or more conservative routing rules.

---

## 2. Schema-Enforced Two-Pass Extraction

| Evidence | Value |
|---|---|
| Passing test count | [Copy total from `02-mortgage-extraction/tests.txt`] |
| Document runs | `appraisal_informal_sqft.txt`, `income_missing_bonus.txt`, `income_sum_mismatch.txt` |
| Classified type | [Copy classified type from replay output] |

### 2a. Two Guarantees

The `income_sum_mismatch.txt` replay was used to evaluate mathematical consistency validation.

The output reported:

- `consistent`: false
- `field`: `total_monthly_income`
- `calculated`: `9642.17`
- `stated`: `10892.17`
- `delta`: `-1250.0`

The validator successfully identified the discrepancy, even though the extracted information was available as valid structured JSON.

Schema or tool enforcement ensures that the model produces information in the required structured format, including valid JSON with the expected fields and data types.

Independent validation checks whether the extracted values satisfy business rules, such as mathematical consistency between income components and the stated total.

These mechanisms provide different guarantees. Valid JSON does not necessarily contain correct information. Schema enforcement checks the structure of the output, while mathematical validation checks whether the extracted values satisfy the required calculations.

Similarly, mathematical validation cannot guarantee that the model interpreted the original document correctly.

### 2b. Refusing to Fabricate

The `income_missing_bonus.txt` replay returned:

`"bonus_monthly": null`

The system returned `null` rather than generating an estimated bonus amount because the source document did not contain that information.

The schema supports this behavior through a nullable field, allowing the system to preserve the distinction between available information and missing information.

This prevents unsupported values from being introduced into the extraction results.

### 2c. Normalization

The appraisal replay demonstrated how the system normalizes extracted information.

- Source text: `about 2,400 sq ft`
- Extracted value: `2400`

Converting descriptive text into a consistent machine-readable value simplifies downstream processing.

The normalized value can be directly compared, calculated, validated, and stored without requiring other components to interpret different text formats repeatedly.

---

## 3. Multi-Source Synthesis

| Evidence | Value |
|---|---|
| Passing test count | [Copy total from `03-supply-chain/tests.txt`] |
| Briefing file | `meridian-normal.txt` |
| Section the conflict landed in | Contested |

### 3a. Annotate, Don't Arbitrate

The normal Meridian investigation briefing reported two conflicting on-time delivery rates:

- **95.0 percent** — `supplier_audit`, dated `2026-04-10`.
- **78.0 percent** — `logistics`, dated `2026-04-05`.

The disagreement was recorded under the **Contested** section and marked for escalation because it involved a high-impact metric.

Preserving both claims allows a human reviewer to investigate the difference instead of silently selecting one value.

This approach avoids introducing false certainty and makes it easier to identify possible reporting differences, changes over time, or operational risks.

### 3b. Source Goes Dark

The timeout experiment was executed using:

`--offline --simulate-timeout`

The generated briefing explicitly reported:

`Sources unavailable: logistics unavailable (timeout)`

It also identified the following incomplete metrics:

- `late_shipment_count` — missing source because of a timeout while reading logistics data.
- `production_capacity_utilization` — no source reported this metric, so it was marked incomplete and escalated.

An unreachable source is different from a source that successfully returns no relevant information. A timeout represents an access failure, whereas an empty result represents a successful response without relevant data.

The coordinator records the timeout as an evidence gap and continues processing the remaining available sources.

As a result, the investigation completes without concealing the unavailable source or treating missing information as confirmed data.

### 3c. Dates as a Guardrail

The two reported claims about Meridian's on-time delivery rate were:

- `95.0 percent` — supplier audit, dated `2026-04-10`.
- `78.0 percent` — logistics, dated `2026-04-05`.

The reporting dates indicate that the values come from different points in time.

Without timestamps, a reviewer might interpret the difference as a direct contradiction without considering changes in performance or differences in reporting periods.

Including dates provides important temporal context and makes comparisons between multiple sources more meaningful.

---

## 4. Synthesis

### 4a. One Principle

System 1, the validated insurance policy extraction pipeline, demonstrated the importance of evaluating extracted information rather than blindly trusting model responses.

The perturbation test `test_ac_01_04_missing_source_halts_immediately` passed and verified that a required field without supporting source evidence is escalated immediately instead of being repeatedly submitted to the model.

The calibration report provided another important finding: the umbrella exclusions field had 93% predicted confidence but only 0% observed accuracy.

This demonstrates why model confidence alone cannot be treated as proof of correctness.

### 4b. Confidence ≠ Correctness

System 1 demonstrated this principle most clearly.

The calibration report showed that the umbrella exclusions field had a predicted confidence of 0.93 but an observed accuracy of 0.00.

A system relying only on confidence scores could have automatically approved incorrect information.

Therefore, calibration, independent validation, and reviewer feedback are necessary to reduce the risk of incorrect automated decisions.

### 4c. Apply It

A practical application of these principles is an invoice-processing workflow in which an LLM extracts supplier names, invoice dates, tax amounts, line items, and totals from scanned invoices.

I would implement validated extraction with a human escalation mechanism.

The system would enforce a structured schema, validate required fields and mathematical consistency, and send unsupported or inconsistent records for human review rather than inventing missing information.

I would monitor the following metrics:

- **Schema-validation failure rate:** Measures how frequently the extracted output fails to satisfy the required structure.
- **Missing-field and unsupported-value rate:** Identifies how often required information is unavailable or lacks supporting evidence.
- **Arithmetic discrepancy rate:** Tracks inconsistencies between extracted line items, taxes, and invoice totals.
- **Retry count and API calls per document:** Measures extraction efficiency and identifies unnecessary model retries.
- **Human-escalation rate:** Tracks how frequently documents require manual review.
- **Extraction accuracy:** Measures correctness using sampled human-reviewed records.
- **Confidence calibration over time:** Evaluates whether model confidence scores accurately reflect actual extraction performance.

Monitoring these measurements would help identify declining extraction quality, unsupported model-generated values, and failures in validation or escalation mechanisms.

Ultimately, combining structured extraction, independent validation, observability, and human review would make the invoice-processing workflow more reliable, transparent, and resilient.