# Dashboard Review Record — LAB NN

**Language:** **English (US)** | [Português (Brasil)](dashboard-review-template.pt-BR.md)

<!-- Template instructions: Copy to labs/NN-laboratory-name/dashboard-review.md and copy the Portuguese counterpart to
dashboard-review.pt-BR.md. Replace bracketed fields, remove these instructions, and update language links to the actual
filenames. Adjust repository links beginning ../docs/ or ../roadmap.md to ../../docs/ or ../../roadmap.md. Point sibling
template links to ../../templates/ followed by the original template filename. Keep IDs, observed values, evidence
references, and outcomes equivalent in both languages. Preserve prior review records. -->

## 1. Review identification

| Field | Value |
|---|---|
| Review ID | [Unique review identifier] |
| Laboratory / dashboard | [LAB NN / title and identifier] |
| Reviewed Git revision | [Commit SHA] |
| Requirements baseline | [Approved revision or not yet approved] |
| Reviewer / owner | [Responsible roles] |
| Execution date / time zone | [YYYY-MM-DD / time zone] |
| Review type | [Static / runtime / combined] |
| Overall decision | [Not assessed] |

This is an unfilled review record, not a report of executed tests. It complements the
[dashboard review checklist](../docs/dashboard-review-checklist.md). Use the checklist for the authoritative criteria
and this record for actual outcomes.

## 2. Scope and acceptance baseline

**Intended audience and decision:** [Audience, question, and decision supported.]

**Reviewed scope:** [Dashboard, panels, queries, data sources, features, and requirements included.]

**Excluded scope and rationale:** [Exclusions agreed before testing.]

**Acceptance baseline:** [Approved requirements revision, targets, tolerances, and relevant QA criteria.]

**Limitations:** [Unresolved dependencies, missing inputs, and untested environments.]

Use the [dashboard requirements template](dashboard-requirements-template.md) when a requirements record is needed. Do
not silently redefine acceptance criteria after seeing test results. Record scope changes and obtain the applicable
agreement.

## 3. Test environment and conditions

| Context | Recorded value |
|---|---|
| OS / CPU architecture / resources | [Versions and resources] |
| Grafana / plugins / dashboard JSON model | [Actual versions and format] |
| Data sources / exporters | [Versions, names, identifiers, configuration references] |
| Dataset and provenance | [Measured or synthetic, coverage, known reference inputs] |
| Time range / time zone / query step | [Actual settings] |
| Variables / filters / viewer role | [Actual settings and authorized scope] |
| Workload / refresh interval | [Representative load and conditions] |
| Deployment / reproduction procedure | [Configuration or laboratory README reference] |

Record the exact conditions of each test if they differ from this baseline. Perform runtime and failure-case tests only
in an authorized environment. Do not include credentials, tokens, or sensitive raw data.

## 4. Outcome definitions and review procedure

| Outcome | Meaning |
|---|---|
| `PASS` | Applicable requirement verified successfully with evidence. |
| `FAIL` | Applicable requirement was tested and did not meet its criterion. |
| `PENDING` | Applicable check not performed or insufficient evidence. |
| `N/A` | Requirement does not apply to the documented scope; record the reason. |

1. Review the declared scope, requirements revision, and dashboard artifacts.
2. Define test procedures, expected results, and evidence before execution.
3. Perform applicable static and runtime checks, recording observed results separately from expectations.
4. Associate each check with tests, evidence or a documented rationale, and findings where needed.
5. Review corrective actions, retest affected checks, and record the acceptance decision.

These outcome identifiers have the same meaning as in the QA checklist. A static check can pass on static evidence when
appropriate; it cannot establish a runtime behavior that was not tested.

## 5. Requirements traceability and test results

Use the actual identifiers from the approved requirements and laboratory records. The rows below are unexecuted examples
aligned with the requirements and README templates; replace them with the actual associations. Include all relevant
requirements, not just these two examples.

| Requirement ID | Test ID | QA check ID | Input / procedure | Expected result | Observed result | Outcome | Evidence ID |
|---|---|---|---|---|---|---|---|
| FR-01 | T-01 | B-03 | [Known reference data and time range] | [Agreed value or tolerance] | [Not executed] | `PENDING` | EV-01 |
| NFR-03 | T-02 | F-01 | [Authorized viewer and access scope] | [Only permitted data accessible] | [Not executed] | `PENDING` | EV-02 |

Record actual commands, UI actions, inputs, timestamps, and measured values in the test record or linked artifacts.
Include normal, boundary, missing-data, and access-denied cases where applicable. An assigned evidence ID is a planned
reference until the artifact has been collected and verified. A test may support multiple requirements or checks;
preserve each association without counting the same QA check more than once in the summary.

## 6. QA review matrix

The following matrix includes all 40 IDs from the [dashboard review checklist](../docs/dashboard-review-checklist.md).
Refer to that document for the full criterion text. Record one consolidated outcome per check. If several applicable
subtests support a check, mark it `PASS` only when all required subtests pass with evidence. Record `FAIL` for a
demonstrated unmet criterion and otherwise `PENDING` when verification remains incomplete. Use `N/A` only with a
documented scope rationale, not to conceal an unexecuted test.

### A. Audience, scope, and requirements

| QA check ID | Outcome | Test IDs | Evidence or rationale | Finding ID |
|---|---|---|---|---|
| A-01 | `PENDING` | — | Not assessed | — |
| A-02 | `PENDING` | — | Not assessed | — |
| A-03 | `PENDING` | — | Not assessed | — |
| A-04 | `PENDING` | — | Not assessed | — |

### B. Data sources, queries, and metric correctness

| QA check ID | Outcome | Test IDs | Evidence or rationale | Finding ID |
|---|---|---|---|---|
| B-01 | `PENDING` | — | Not assessed | — |
| B-02 | `PENDING` | — | Not assessed | — |
| B-03 | `PENDING` | — | Not assessed | — |
| B-04 | `PENDING` | — | Not assessed | — |
| B-05 | `PENDING` | — | Not assessed | — |
| B-06 | `PENDING` | — | Not assessed | — |
| B-07 | `PENDING` | — | Not assessed | — |
| B-08 | `PENDING` | — | Not assessed | — |

### C. Time, missing data, and thresholds

| QA check ID | Outcome | Test IDs | Evidence or rationale | Finding ID |
|---|---|---|---|---|
| C-01 | `PENDING` | — | Not assessed | — |
| C-02 | `PENDING` | — | Not assessed | — |
| C-03 | `PENDING` | — | Not assessed | — |
| C-04 | `PENDING` | — | Not assessed | — |
| C-05 | `PENDING` | — | Not assessed | — |

### D. Visual quality and accessibility

| QA check ID | Outcome | Test IDs | Evidence or rationale | Finding ID |
|---|---|---|---|---|
| D-01 | `PENDING` | — | Not assessed | — |
| D-02 | `PENDING` | — | Not assessed | — |
| D-03 | `PENDING` | — | Not assessed | — |
| D-04 | `PENDING` | — | Not assessed | — |
| D-05 | `PENDING` | — | Not assessed | — |

### E. Variables, navigation, and interaction

| QA check ID | Outcome | Test IDs | Evidence or rationale | Finding ID |
|---|---|---|---|---|
| E-01 | `PENDING` | — | Not assessed | — |
| E-02 | `PENDING` | — | Not assessed | — |
| E-03 | `PENDING` | — | Not assessed | — |
| E-04 | `PENDING` | — | Not assessed | — |

### F. Security and access control

| QA check ID | Outcome | Test IDs | Evidence or rationale | Finding ID |
|---|---|---|---|---|
| F-01 | `PENDING` | — | Not assessed | — |
| F-02 | `PENDING` | — | Not assessed | — |
| F-03 | `PENDING` | — | Not assessed | — |
| F-04 | `PENDING` | — | Not assessed | — |

### G. Performance and query cost

| QA check ID | Outcome | Test IDs | Evidence or rationale | Finding ID |
|---|---|---|---|---|
| G-01 | `PENDING` | — | Not assessed | — |
| G-02 | `PENDING` | — | Not assessed | — |
| G-03 | `PENDING` | — | Not assessed | — |
| G-04 | `PENDING` | — | Not assessed | — |

### H. Version control, reproducibility, and evidence

| QA check ID | Outcome | Test IDs | Evidence or rationale | Finding ID |
|---|---|---|---|---|
| H-01 | `PENDING` | — | Not assessed | — |
| H-02 | `PENDING` | — | Not assessed | — |
| H-03 | `PENDING` | — | Not assessed | — |
| H-04 | `PENDING` | — | Not assessed | — |
| H-05 | `PENDING` | — | Not assessed | — |
| H-06 | `PENDING` | — | Not assessed | — |

## 7. Evidence register

| Evidence ID | Test / QA IDs | Artifact or path | What it demonstrates | Collection context |
|---|---|---|---|---|
| EV-01 | T-01 / B-03 | [Not collected] | [Not assessed] | [Date, environment, Git revision] |
| EV-02 | T-02 / F-01 | [Not collected] | [Not assessed] | [Date, environment, Git revision] |

Link actual evidence only after collection. Use the laboratory's `dashboards/`, `queries/`, and `images/` directories
where applicable. Distinguish source query output, configuration inspection, screenshots, logs, and measurement records
by what each can prove. Do not treat a screenshot as proof of an unobserved calculation, a planned test, or a later
execution. Sanitize sensitive content before publication.

## 8. Findings and corrective actions

Assign a stable `FIND-` identifier to each finding, distinct from QA IDs such as F-01. Record the observed problem,
affected scope, supporting evidence, impact, owner, corrective action, and due date where applicable. Distinguish
confirmed defects from unverified concerns; do not claim a root cause without supporting evidence.

| Finding ID | Requirement / QA IDs | Observation and evidence | Impact / severity rationale | Action / owner / due date | Status |
|---|---|---|---|---|---|
| FIND-01 | [Affected IDs] | [Example placeholder; no finding recorded] | [Not assessed] | [Not assigned] | [Not assessed] |

Suggested severity vocabulary for actual findings:

| Severity | Interpretation |
|---|---|
| `CRITICAL` | Material exposure, unsafe behavior, or a failure that makes the declared use unacceptable. |
| `MAJOR` | Significant failure of a required capability or quality attribute. |
| `MINOR` | Limited defect with documented impact that does not invalidate the principal result by itself. |

Use severity to prioritize remediation, not to override acceptance criteria. Record the rationale in context; even a
minor defect prevents full validation if it leaves an applicable required check failed.

## 9. Retest and change history

| Retest ID | Finding / affected test IDs | Corrective revision | Observed result / new evidence | Outcome |
|---|---|---|---|---|
| RT-01 | [Applicable finding and test IDs] | [Commit SHA] | [Not executed / not collected] | `PENDING` |

After a correction, re-execute the affected checks and relevant regression tests in documented conditions. Record a new
revision and evidence identifiers where appropriate. Preserve the original failed result and evidence; do not rewrite
the historical record as if the first execution had passed. Update the consolidated QA matrix only with the justified
current outcome for the reviewed revision.

## 10. Summary and acceptance decision

Count each of the 40 QA IDs once from Section 6. The initial counts below describe the blank template, not a measured
result.

| Outcome | Count |
|---|---:|
| `PASS` | 0 |
| `FAIL` | 0 |
| `PENDING` | 40 |
| `N/A` | 0 |
| Total | 40 |

Reconcile the total before publishing the review. Do not use a pass percentage or the absence of recorded findings as
proof of acceptance. A zero-applicable-check scope does not establish operational validation.

**Decision:** [Not assessed / fully validated for declared scope / not fully validated.]

**Basis:** [Mandatory requirements, applicable QA outcomes, evidence, and justified exclusions.]

**Outstanding actions:** [Findings, unresolved checks, owners, and follow-up.]

**Reviewer / approval reference:** [Role, decision, date, reviewed Git revision.]

Full validation requires all agreed mandatory requirements to be satisfied and all applicable QA checks to be `PASS`,
with justified `N/A` entries. Any unresolved `FAIL` or `PENDING` within the declared scope prevents full validation. A
partial or static review must be identified as such. Record any scope or requirements change explicitly; severity or a
waived action alone does not convert a failed check into `PASS`.

## 11. Related documentation

- [Pull request template](../.github/pull_request_template.md)
- [Executive summary template](executive-summary-template.md)
- [Dashboard review checklist](../docs/dashboard-review-checklist.md)
- [Dashboard requirements template](dashboard-requirements-template.md)
- [Laboratory README template](lab-readme-template.md)
- [Dashboard design guidelines](../docs/dashboard-design-guidelines.md)
- [Visualization selection guide](../docs/visualization-selection-guide.md)
- [Naming conventions](../docs/naming-conventions.md)
- [Executive dashboard principles](../docs/executive-dashboard-principles.md)
- [Project roadmap](../roadmap.md)
