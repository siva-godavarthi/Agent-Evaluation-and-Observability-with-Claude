# Perturbation Log

This log documents one deliberate failure or variation scenario for each of the three systems. Each scenario describes the change introduced, the command used to execute it, the expected behavior, the actual outcome, and how the result differs from a normal run.

## System 1 — Insurance Policy Extraction Pipeline

### Change / Perturbation

Executed the missing-source test scenario `test_ac_01_04_missing_source_halts_immediately`.

In this scenario, the recorded model response returns `endorsements: None`, indicating that the model could not locate the required Schedule A source. The retry configuration permits a maximum of three retries.

This scenario uses a deliberate test input rather than manually modifying the original policy document.

### Command

```bash
.venv/bin/pytest tests/test_us01_retry.py -v
```

Output saved as: `04-perturbations/policy-retry-test.txt`

### Expected Behavior

The extractor should identify that the required `endorsements` field has no supporting source evidence. Instead of making unnecessary retry attempts, it should stop immediately and raise a `RetryFutileEscalation`.

The expected outcome is exactly one API call before escalation.

### Observed Result

The test completed successfully:

```text
test_ac_01_04_missing_source_halts_immediately PASSED
14 passed in 3.59s
```

The test assertions confirmed that:

- The result was a `RetryFutileEscalation`.
- The affected field was `endorsements`.
- The detected failure pattern was `endorsements_absent`.
- The model client was called exactly once.

### Comparison with the Normal Run

The normal live policy pipeline completed successfully, with HTTP 200 OK responses. Its routing results included:

- 8 `human_review` decisions
- 1 `spot_check` decision
- 0 `auto_approve` decisions

The perturbed scenario followed a different execution path. When the required source evidence was unavailable, the extractor avoided unnecessary retries and escalated the affected field. This demonstrates that the system can distinguish between recoverable extraction failures and situations where another retry is unlikely to help.

---

## System 2 — Mortgage Document Extraction System

### Change / Perturbation

Used the supplied test fixture:

`fixtures/documents/income_sum_mismatch.txt`

The fixture contains individual monthly income components alongside a stated monthly income total of 10,892.17.

The extracted income components are:

- Base salary: 5,416.67
- Commission: 2,140.00
- Performance bonus: 1,250.00
- Overtime: 385.50
- Auto allowance: 450.00

The combined value of these components is 9,642.17, resulting in a difference of 1,250.00 compared with the stated total.

This test uses the supplied mismatch fixture and does not involve manually modifying the original source document.

### Command

```bash
.venv/bin/mortgage-extract fixtures/documents/income_sum_mismatch.txt --mode replay
```

Output saved as: `02-mortgage-extraction/income_mismatch.txt`

### Expected Behavior

The extraction system should successfully identify and extract the individual income fields. However, the mathematical consistency validator should detect that the sum of the extracted components does not match the stated monthly income total.

The result should be marked as inconsistent, with the discrepancy reported against the `total_monthly_income` field.

### Observed Result

The system produced the following validation output:

```text
calculated: 9642.17
stated: 10892.17
delta: -1250.0
consistent: false
```

The validator identified a discrepancy in `total_monthly_income` and correctly marked the result as inconsistent.

### Comparison with the Normal Run

In the normal replay using `income_missing_bonus.txt`, unavailable bonus and other income fields were represented as `null`. The system returned `consistent: true` with no discrepancies.

The perturbed scenario produced a different outcome because the fixture contained an explicit total that did not match the sum of the extracted income components.

Rather than accepting the stated total without verification, the validator identified and reported the numerical difference. This demonstrates the system's ability to detect inconsistencies in extracted financial information.

---

## System 3 — Supply Chain Risk Investigation

### Change / Perturbation

Introduced a simulated timeout in the logistics data source using the `--simulate-timeout` command-line option.

This perturbation tests how the investigation coordinator behaves when one of its information sources becomes unavailable during execution.

### Command

```bash
.venv/bin/supply-chain-investigate meridian --offline --simulate-timeout
```

Output saved as: `03-supply-chain/meridian-timeout.txt`

### Expected Behavior

The investigation coordinator should continue processing the investigation using the remaining available sources.

It should identify and report the logistics timeout, mark logistics-dependent metrics as incomplete, and avoid terminating the entire investigation because of a single unavailable source.

Metrics without supporting evidence should also be identified rather than being treated as confirmed values.

### Observed Result

The generated briefing reported the unavailable logistics source:

```text
Sources unavailable: logistics unavailable (timeout)

late_shipment_count
[missing source: timeout reading logistics]

production_capacity_utilization
[missing source: no source reported this metric]
```

The high-impact `production_capacity_utilization` metric was escalated for further review.

Despite the logistics timeout, the investigation continued and produced a briefing using the available information.

### Comparison with the Normal Run

During the normal offline execution, logistics information was available and contributed the following metrics:

- Late shipment count: 11
- On-time delivery rate: 78.0%

The supplier audit independently reported an on-time delivery rate of 95.0%, resulting in conflicting information between the two sources.

Under the simulated timeout scenario, the logistics source became unavailable. Consequently, the late shipment count could not be confirmed, and the logistics on-time delivery figure was no longer available for comparison.

The coordinator continued the investigation using the remaining source data and explicitly reported the missing evidence instead of treating unavailable information as valid.

---

## Overall Observation

The three perturbation experiments demonstrate different resilience and failure-handling capabilities across the systems:

1. **Insurance Policy Extraction Pipeline:** Recognizes when a required source is missing, prevents unnecessary retry attempts, and escalates the affected field.
2. **Mortgage Document Extraction System:** Identifies numerical inconsistencies between extracted income components and the stated total, ensuring that incorrect financial information is not silently accepted.
3. **Supply Chain Risk Investigation:** Handles source timeouts without terminating the investigation, continues processing available information, and identifies incomplete or unsupported metrics.

Overall, these experiments demonstrate the importance of explicit validation, controlled retry mechanisms, and graceful handling of partial source failures. Together, these capabilities improve the reliability, transparency, and resilience of AI-powered systems when they encounter incomplete, inconsistent, or unavailable information.