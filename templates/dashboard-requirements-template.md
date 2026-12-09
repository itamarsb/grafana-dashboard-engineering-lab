# Dashboard Requirements Template

**Language:** **English (US)** | [Português (Brasil)](dashboard-requirements-template.pt-BR.md)

<!-- Template instructions: Copy this file to labs/NN-laboratory-name/dashboard-requirements.md and the Portuguese
counterpart to dashboard-requirements.pt-BR.md. Replace bracketed placeholders, remove these instructions, and update
language navigation to the actual filenames. Adjust repository-relative links from ../ to ../../ when copied into a
laboratory directory directly under labs/. When copied, point the dashboard review template reference to
../../templates/dashboard-review-template.md. When copied, point the laboratory README template reference to
../../templates/lab-readme-template.md. Keep requirement identifiers, formulas, approved targets, and acceptance
conditions equivalent in both languages. -->

## 1. Document identification

| Field | Value |
|---|---|
| Laboratory / dashboard | [LAB NN / proposed dashboard title] |
| Requirements owner | [Responsible role or person] |
| Revision / date | [Revision identifier / YYYY-MM-DD] |
| Approval | [Not approved / approved by and date] |
| Related roadmap entry | [Laboratory number and objective] |

This template defines requirements before implementation. It is not a completed requirements specification, approval
record, or validation report. Record unknown decisions as pending rather than treating placeholders as agreed
requirements.

## 2. Problem, objectives, and scope

**Problem:** [Describe the operational or business problem and current information gap.]

**Objective:** [Describe the measurable outcome the dashboard is intended to support.]

**Decision supported:** [Identify the action or decision, its frequency, and the information needed.]

**In scope:** [Services, environments, users, periods, and deliverables.]

**Out of scope:** [Excluded services, functions, environments, or interpretations.]

**Constraints and assumptions:** [Available sources, budget, permissions, dependencies, versions, and assumptions
requiring verification.]

Do not equate the dashboard's delivery with achievement of the business objective. Define the relationship between the
displayed indicators and the intended outcome.

## 3. Stakeholders and audience

| Stakeholder / role | Information need | Decision or responsibility | Access scope |
|---|---|---|---|
| [Dashboard user] | [Question to answer] | [Decision or action] | [Permitted data] |
| [Data owner] | [Data quality / coverage] | [Source and definition ownership] | [Authorized scope] |
| [Reviewer / approver] | [Acceptance evidence] | [Review / approval responsibility] | [Authorized scope] |

Identify the primary audience and distinguish operational, technical management, executive, and customer-facing needs.
Add rows only for roles relevant to the laboratory; one person may fulfill several roles in a small exercise.

## 4. Functional requirements

Write each requirement as a verifiable behavior. Use stable identifiers with the `FR-` prefix; assign a new number
rather than reusing a retired identifier. Record the rationale, priority, and measurable acceptance condition.

| Requirement ID | Required behavior | Rationale / stakeholder | Priority | Acceptance criterion |
|---|---|---|---|---|
| FR-01 | [What the dashboard must display or do] | [Decision supported] | [Priority] | [Observable expected behavior] |
| FR-02 | [Required filtering, navigation, or interaction] | [User need] | [Priority] | [Input and expected result] |

Consider required panels and metrics, time-range behavior, variable selections, links, reporting scope, state mappings,
and applicable export or provisioning capabilities. Include only behaviors justified by the defined scope.

## 5. Data sources and data quality

| Source ID | Source / owner | Data and dimensions | Access / environment | Freshness and quality criteria |
|---|---|---|---|---|
| DS-01 | [Authoritative source and owner] | [Metrics, labels, fields, granularity] | [Authorized reference and scope] | [Collection interval, coverage, freshness] |

Document the schema, collection interval, retention when relevant, expected coverage, time zone, and permitted access
method. Identify data transformations, joins, and aggregation rules. Use representative test inputs and distinguish
synthetic inputs from measured observations.

Define the expected handling of zero, missing series, stale data, query errors, and incomplete coverage. Do not
substitute zero for unavailable data without a documented semantic justification. Do not store credentials in this
specification.

## 6. Metric and KPI definitions

Repeat the definition record below for each required indicator. Use `KPI-01` as an example identifier for a KPI; use
`MET-01` for an ordinary metric when the distinction is useful. Not every metric is a KPI.

| Definition field | Specification |
|---|---|
| Indicator ID and name | [Stable identifier and descriptive name] |
| Objective / decision | [Purpose and accountable owner] |
| Source and query | [Source ID and query ID, e.g., DS-01 and Q-01] |
| Population and dimensions | [Services, hosts, labels, exclusions] |
| Calculation | [Formula, numerator, denominator, aggregation] |
| Unit and scale | [Unit, ratio or percentage, conversion] |
| Time context | [Window, time zone, reporting period, baseline] |
| Target and risk direction | [Approved target or not defined; higher / lower is preferable] |
| Freshness and limitations | [Coverage, update frequency, uncertainty, undefined cases] |
| Verification method | [Independent source query or known test input] |

Follow the [executive dashboard principles](../docs/executive-dashboard-principles.md) when defining strategic KPIs,
SLI, SLO, SLA, and business-impact indicators. Document thresholds and their rationale; distinguish illustrative
targets, approved objectives, contractual commitments, and alert rules. Never imply end-user availability solely from
exporter reachability.

## 7. Non-functional requirements

Use stable identifiers with the `NFR-` prefix. Define verifiable criteria and document the conditions under which they
apply. The categories below are prompts, not universally mandated targets.

| Requirement ID | Quality attribute | Required condition | Verification method |
|---|---|---|---|
| NFR-01 | Performance | [Response-time or query-cost target under defined workload] | [Representative measurement] |
| NFR-02 | Usability and accessibility | [Readable layout, units, labels, non-color status cues] | [Visual review at intended screen size] |
| NFR-03 | Security and confidentiality | [Authorized roles, least privilege, sensitive-data exclusions] | [Allowed and denied access tests] |
| NFR-04 | Reliability and data quality | [Freshness, missing-data behavior, error visibility] | [Controlled normal and failure cases] |
| NFR-05 | Reproducibility and maintainability | [Recorded versions, JSON model, configuration, version control] | [Documented import or provisioning test] |

For performance requirements, specify the workload, time range, data volume or cardinality, refresh interval,
environment, measurement method, and acceptance limit. Do not assume a universal loading-time target. Mark a target as
undecided if the applicable limit has not been established.

For access control, specify the actual authorization boundary and permitted data for each role. Dashboard variables are
not security controls. Prefer read-only privileges for visualization queries where supported.

## 8. Proposed dashboard design

| Panel / indicator | Requirement ID | Query ID | Proposed visualization | Purpose / unit |
|---|---|---|---|---|
| [Panel title] | FR-01 | Q-01 | [Grafana panel type] | [Question and unit] |

[Describe the proposed information hierarchy, default time range, variables, navigation, refresh behavior, dashboard
audience, folder, and identifier. Label design choices as proposed until reviewed.]

Use the [dashboard design guidelines](../docs/dashboard-design-guidelines.md),
[visualization selection guide](../docs/visualization-selection-guide.md), and
[naming conventions](../docs/naming-conventions.md). Prefer the simplest visualization that answers the question.
Document justified units, reductions, thresholds, and state mappings rather than choosing them only for appearance.

## 9. Priority, dependencies, and open decisions

Use the following proposed priority vocabulary consistently in both languages:

| Priority | Meaning |
|---|---|
| `MUST` | Required for acceptance of the agreed scope. |
| `SHOULD` | Important; any deferral requires an explicit rationale and agreement. |
| `COULD` | Optional enhancement for the declared scope. |

| Decision / risk ID | Dependency, assumption, or open question | Owner | Resolution / impact |
|---|---|---|---|
| DEC-01 | [Unresolved decision or dependency] | [Responsible role] | [Pending / agreed resolution and impact] |

Use the `DEC-` prefix for open decisions to avoid collisions with QA check identifiers. Do not silently discard a
required item; record changes to scope and obtain the applicable agreement before implementation or acceptance.

## 10. Acceptance criteria and traceability

Use the [dashboard review template](dashboard-review-template.md) to consolidate review outcomes and evidence where
applicable.

Map each applicable requirement to one or more laboratory-specific tests and relevant checks from the
[dashboard review checklist](../docs/dashboard-review-checklist.md). A test can cover several requirements; record every
applicable association. The rows below are unexecuted examples and do not prescribe a specific dashboard's criteria.

| Requirement ID | Test ID | QA check ID | Input / condition | Expected result | Evidence ID | Outcome |
|---|---|---|---|---|---|---|
| FR-01 | T-01 | B-03 | [Known reference data and selected time range] | [Agreed value or tolerance] | EV-01 | `PENDING` |
| NFR-03 | T-02 | F-01 | [Authorized viewer role and access scope] | [Only permitted data accessible] | EV-02 | `PENDING` |

Use `PASS`, `FAIL`, `PENDING`, and `N/A` with the checklist meanings. Justify each `N/A`; do not use it to bypass an
agreed mandatory requirement. Define the test environment, expected output, method, tolerance where applicable, and
evidence to collect before execution. Record actual results and evidence in the laboratory README or review record after
testing.

All agreed mandatory requirements and applicable QA checks must be satisfied for the declared scope to be accepted as
fully validated. An unresolved `FAIL` or `PENDING` in that scope prevents full validation. Approval of requirements is
not evidence of implementation or operational acceptance.

## 11. Review, approval, and change control

- [ ] Scope, stakeholders, and intended decisions have been reviewed.
- [ ] Required data sources and indicator definitions are documented.
- [ ] Functional and non-functional requirements are verifiable and prioritized.
- [ ] Acceptance conditions and traceability are defined; unresolved decisions are recorded.
- [ ] The applicable owner or reviewer has agreed to the scope and requirements revision.

| Revision | Date | Change / affected IDs | Reason | Review or approval reference |
|---|---|---|---|---|
| [Revision] | [YYYY-MM-DD] | [Changed requirements] | [Rationale] | [Pending or recorded decision] |

Keep the two language versions synchronized. Review changes to requirements, targets, source definitions, and test
conditions together with their downstream queries, panels, tests, and evidence. Record the approved revision in Git.
Preserve historical validation records and re-execute affected checks when requirements change.

## 12. Related documentation

- [Laboratory README template](lab-readme-template.md)
- [Repository architecture](../docs/repository-architecture.md)
- [Dashboard design guidelines](../docs/dashboard-design-guidelines.md)
- [Dashboard review checklist](../docs/dashboard-review-checklist.md)
- [Visualization selection guide](../docs/visualization-selection-guide.md)
- [Naming conventions](../docs/naming-conventions.md)
- [Executive dashboard principles](../docs/executive-dashboard-principles.md)
- [Project roadmap](../roadmap.md)
