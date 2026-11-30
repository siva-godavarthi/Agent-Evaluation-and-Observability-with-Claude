# Evidence Pack --- Submission Structure

Prepare your submission as a single folder or ZIP archive. Use the
structure below and complete `reflection-brief.md` as you work. Capture
evidence immediately after running each system rather than relying on
memory later.

## 1. Locate the reference systems

All three reference systems are included in the course repository:

`cd15552 Claude AI Engineer Evaluation and Observability`

Each system is in its own top-level project folder. Run it from the
`solution/` directory of that project's **final exercise**. The
`starter/` directories contain incomplete exercises; the capstone uses
the completed `solution/`.

From each `solution/` directory, install the project and its development
dependencies:

``` bash
pip install -e ".[dev]"
```

This installs the project's console command so it can be run from your
environment.

  -----------------------------------------------------------------------------------------------------------------------------------------------------------------
  Evidence folder             Course project --- final-exercise `solution/` directory                                                  Console command
  --------------------------- -------------------------------------------------------------------------------------------------------- ----------------------------
  `01-policy-pipeline/`       `Build a Validated, Routed Insurance Policy Extraction Pipeline/04-hitl-routing/solution/`               `policy-extractor`

  `02-mortgage-extraction/`   `Build a Resilient Mortgage Document Extraction System/04-validate-mathematical-consistency/solution/`   `mortgage-extract`

  `03-supply-chain/`          `Investigate Supply Chain Risk with Multi-Source Synthesis/03-resilient-coordinator/solution/`           `supply-chain-investigate`
  -----------------------------------------------------------------------------------------------------------------------------------------------------------------

## 2. Required submission layout

Create a folder named `capstone-submission/` and organize your evidence
as follows:

``` text
capstone-submission/
├── reflection-brief.md             # Completed reflection brief (provided; fill it in)
├── environment.txt                 # Python version, OS, and virtual-environment setup
├── perturbation-log.md              # Completed experiment log (provided; fill it in)
│
├── 01-policy-pipeline/
│   ├── tests.txt                    # Full `pytest -v` output, including the passing count
│   ├── static-checks.txt             # `mypy` and `ruff` output
│   ├── pipeline-run.txt              # Output from `policy-extractor pipeline data/policies/`
│   ├── routing_decisions.json        # Generated routing output (`--routing-out` default)
│   ├── calibration-report.txt        # Output from the provided, sliced `calibration_report.py`
│   └── screenshots/                 # At least one screenshot showing a run
│
├── 02-mortgage-extraction/
│   ├── tests.txt                    # Full test output
│   ├── static-checks.txt             # `mypy` and `ruff` output
│   ├── extract-run.txt              # Output from `mortgage-extract <document>`
│   ├── discrepancy-run.txt          # Run in which the validator reports a discrepancy
│   └── screenshots/                 # Screenshots showing relevant runs
│
└── 03-supply-chain/
    ├── tests.txt                    # Full test output
    ├── static-checks.txt             # `mypy` and `ruff` output
    ├── investigation-run.txt         # Output from `supply-chain-investigate meridian --offline`
    ├── briefing.*                   # Generated briefing containing all three sections
    ├── timeout-run.txt              # Output from `--simulate-timeout`, showing graceful degradation
    └── screenshots/                 # Screenshots showing relevant runs
```

Plain-text captures (`.txt`) and screenshots are both acceptable forms
of evidence. The essential requirement is traceability: a reviewer must
be able to open every artifact cited in your reflection brief and locate
the exact value or result you quoted.

## 3. Perturbation experiments

A starter `perturbation-log.md` is provided with one section for each
system. Complete all three experiments.

For **each system**:

1.  Make one deliberate change to an input or configuration.
2.  Write down what you expect to happen before running the system.
3.  Run the system with the change in place.
4.  Record what actually happened and compare it with your prediction.
5.  Save the relevant output as evidence in the corresponding system
    folder.

### Suggested perturbations

You may use the examples below or design your own experiment. Original,
well-explained perturbations can help demonstrate deeper understanding.

#### 3.1 Policy pipeline

-   Remove or blank out a required field in one input document so that
    the information is genuinely absent.
-   Run the pipeline and inspect its routing decision.
-   Confirm that the case is escalated for human review with a single
    API call and that the system does not invent a value for the missing
    information.
-   Save the run output and generated routing decisions.

#### 3.2 Mortgage extraction

-   Change a stated document total so that it no longer matches the sum
    of its line items.
-   Run the extraction and validation workflow.
-   Confirm that the mathematical-consistency validator identifies and
    reports the discrepancy.
-   Save the output showing the discrepancy.

#### 3.3 Supply-chain investigation

-   Run the investigation with the `--simulate-timeout` option.
-   Inspect how the system handles the source that times out.
-   Confirm that the failed source is annotated as `Incomplete` and that
    the overall investigation still completes.
-   Save the command output as `timeout-run.txt`.

## 4. Final submission checklist

Before submitting, verify that:

-   [ ] The folder structure matches the layout above.
-   [ ] `reflection-brief.md` is complete and every cited result can be
    verified in the evidence.
-   [ ] `environment.txt` records the Python version, operating system,
    and virtual-environment setup.
-   [ ] `perturbation-log.md` contains one completed experiment for each
    system, including the prediction and observed result.
-   [ ] Each system folder contains its test output and static-check
    output.
-   [ ] The required normal-run and perturbation-run outputs are saved.
-   [ ] The policy pipeline folder includes `routing_decisions.json` and
    the calibration report.
-   [ ] The supply-chain folder includes the generated three-section
    briefing.
-   [ ] Each system folder contains at least one useful screenshot.
-   [ ] All filenames are clear, and all evidence files open correctly.

When everything is ready, submit the `capstone-submission/` folder or
package it as a single `.zip` archive.
