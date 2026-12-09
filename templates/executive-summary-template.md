# Executive Summary — LAB NN

**Language:** **English (US)** | [Português (Brasil)](executive-summary-template.pt-BR.md)

<!-- Template instructions: Copy to labs/NN-laboratory-name/executive-summary.md and the Portuguese counterpart to
executive-summary.pt-BR.md. Replace bracketed fields, remove these instructions, and update language links to the actual
filenames. Adjust repository links beginning ../docs/ or ../roadmap.md to ../../docs/ or ../../roadmap.md. Point sibling
template links to ../../templates/ followed by the original template filename. Keep indicator definitions, values,
units, decisions, and evidence references equivalent in both languages. Remove irrelevant sections only when their
exclusion is justified. -->

## 1. Reporting context

| Field | Value |
|---|---|
| Laboratory / dashboard | [LAB NN / title and identifier] |
| Intended audience | [Management, CIO, board, or customer] |
| Reporting period / time zone | [Start, end, and time zone] |
| Comparison baseline | [Comparable previous period or approved baseline] |
| Data cutoff / last valid update | [Timestamp and coverage] |
| Report owner / reviewer | [Responsible roles] |
| Requirements revision / Git revision | [Approved baseline and commit SHA] |
| Data and validation status | [Measured or synthetic; reviewed scope and limitations] |

This template is an unfilled decision-support document, not an operational report, financial statement, or acceptance
record. Use the [executive dashboard principles](../docs/executive-dashboard-principles.md) as the design reference.
Identify synthetic data, estimates, unverified claims, and unavailable measurements explicitly.

## 2. Executive overview

Write a concise summary in plain language, answering the following questions:

- **Current situation:** [What is the overall service or business situation within the measured scope?]
- **Comparison:** [How does it differ from the agreed target or comparable baseline?]
- **Material exception:** [Which risk, deviation, or impact requires attention?]
- **Decision requested:** [What action or decision is recommended, and by whom?]

Lead with material exceptions and the decision required. Do not classify the overall situation as healthy when critical
evidence is absent. If a composite health index is used, reference its documented components, weights, normalization,
and missing-data treatment.

## 3. Strategic KPI scorecard

Use indicators defined in the requirements record, following the
[dashboard requirements template](dashboard-requirements-template.md). Include only KPIs that support the intended
decision; keep critical exceptions visible.

| KPI ID / name | Current | Target / direction | Baseline | Change | Assessment | Evidence / source |
|---|---|---|---|---|---|---|
| KPI-01 / [Indicator] | [Not measured] | [Approved target or not defined] | [Not available] | [Not calculated] | `NOT_ASSESSED` | [Definition and evidence reference] |

Use the following proposed assessment vocabulary for this report. It describes KPI performance, not the QA outcomes or
the laboratory development status.

| Assessment | Meaning |
|---|---|
| `ON_TARGET` | A valid observation satisfies the documented target. |
| `AT_RISK` | A documented early-warning condition is met. |
| `OFF_TARGET` | A valid observation does not satisfy the documented target. |
| `NOT_ASSESSED` | No valid observation, agreed target, or sufficient context for assessment. |

When assigning a single assessment, use `NOT_ASSESSED` if required data or the agreed target is unavailable; otherwise
use `OFF_TARGET` before `AT_RISK`, and `AT_RISK` before `ON_TARGET`. Record trend direction independently of target
assessment. An indicator can meet its target while deteriorating. Specify the unit and whether the change is absolute,
relative, or in percentage points. Apply warning criteria only when documented; do not invent targets or thresholds.
Mark unavailable values explicitly rather than replacing them with zero. Avoid averaging service percentages or
percentiles without a valid aggregation method.

## 4. Reliability and service-level performance

| Service / SLI | Measurement basis and period | Observed value | SLO or contractual target | Error budget / exception | Evidence |
|---|---|---|---|---|---|
| [Service and SLI] | [Population, eligibility, denominator, window] | [Not measured] | [Target type and definition] | [Not assessed] | [Source or evidence ID] |

Summarize availability, latency, error rate, significant incidents, and error-budget consumption where applicable.
Distinguish SLI, SLO, and SLA. A successful exporter scrape is not proof of end-user availability. Use consistent
eligibility rules and measurement windows; an undefined denominator or missing required coverage must be reported as
unavailable. For contractual conclusions, use the actual agreement and its exclusions, not illustrative laboratory
thresholds.

[Explain material deviations, measured user impact, and any limitations on service-level interpretation.]

## 5. Capacity, costs, and energy

| Dimension / indicator | Observed value and period | Limit / budget | Trend or variance | Interpretation / limitations |
|---|---|---|---|---|
| Capacity | [Utilization and headroom] | [Documented limit] | [Comparable change] | [Observed risk; forecast assumptions if used] |
| Cost | [Actual or estimated cost and currency] | [Approved budget, if any] | [Comparable variance] | [Allocation and accounting basis] |
| Energy | [Consumption in kWh or demand in kW] | [Applicable objective] | [Comparable change] | [Measurement or estimation basis] |

Separate actual measurements from projections. A forecast must state its horizon, model, assumptions, and uncertainty.
Compare costs only on a consistent currency, period, allocation, and accounting basis. Identify estimated electricity
costs and their tariff assumptions. Record unavailable or non-applicable dimensions with reasons; do not invent figures
to complete the table.

## 6. Material exceptions, incidents, and business impact

| Reference | Exception / incident | Affected scope and period | Measured impact or estimate | Evidence / uncertainty |
|---|---|---|---|---|
| [Incident or FIND-01 reference] | [Observed deviation] | [Affected services and interval] | [Measured impact, estimate, or unknown] | [Supporting source and limitation] |

Distinguish technical symptoms, verified business impact, and hypotheses. Do not infer lost revenue, affected customers,
or root cause from CPU, latency, or error counts alone. Report estimates separately with their methodology and
assumptions. If business-impact data are unavailable, state that the impact has not been quantified.

[Highlight exceptions requiring management attention, including deterioration within target and critical gaps in
monitoring coverage.]

## 7. Risks and mitigation priorities

| Risk ID | Risk / affected objective | Likelihood and impact rationale | Mitigation / owner | Evidence and residual uncertainty |
|---|---|---|---|---|
| RISK-01 | [Potential adverse event and objective] | [Documented criteria or not assessed] | [Proposed mitigation and accountable role] | [Source, assumptions, remaining risk] |

Use the proposed `RISK-` identifier namespace for risks. A risk describes potential future harm; distinguish it from an
observed finding, incident, or confirmed failure. Prioritize according to documented likelihood and impact criteria. Do
not assign unsupported numeric probabilities or severity scores. Include security and confidentiality risks when
relevant, without disclosing sensitive details to unauthorized audiences.

## 8. Recommendations and decision requested

| Decision ID | Recommended action and alternatives | Rationale / supporting KPI or risk | Trade-offs / constraints | Decision owner / status |
|---|---|---|---|---|
| DEC-01 | [Proposed decision and alternatives] | [Indicator, finding, or risk reference] | [Cost, effort, uncertainty, or dependencies] | [Responsible role / pending] |

State the recommended decision, why it matters now, feasible alternatives (including deferral where appropriate), and
the expected benefit or risk reduction. Identify the evidence and assumptions behind each option. Do not describe
expected benefits as realized outcomes or a proposed decision as approved. For comparative dashboards, explain the
measurement differences and limitations before recommending one environment over another.

## 9. Action plan and follow-up

| Action ID | Related decision / risk / finding | Action and success criterion | Owner | Due date / next review | Status / evidence |
|---|---|---|---|---|---|
| ACT-01 | DEC-01 / RISK-01 | [Proposed action and verifiable outcome] | [Responsible role] | [Agreed date or pending] | `PENDING` / [Not collected] |

Use stable `ACT-` identifiers for executive follow-up actions. The initial `PENDING` value denotes an unconfirmed action
in this register, not a QA result. Record whether the action was agreed, started, completed, or verified; use an actual
outcome and evidence before declaring success. Link corrective work to the technical review record when applicable
rather than replacing its findings or retest history.

## 10. Data quality, technical review, and evidence

| Reference | Reviewed scope / data source | Evidence or limitation | Implication for decision |
|---|---|---|---|
| [Review ID / EV-01] | [Reviewed revision, indicator, or source] | [Actual evidence or not collected] | [Supported interpretation or restriction] |

Reference the completed technical review prepared using the [dashboard review template](dashboard-review-template.md)
and the actual laboratory record prepared using the [laboratory README template](lab-readme-template.md). Report the
reviewed Git revision, measurement conditions, data freshness, and unresolved findings. Preserve the distinction between
static review and runtime validation, and between the dashboard's QA status and the service's operational performance.

Use the [dashboard review checklist](../docs/dashboard-review-checklist.md) for technical acceptance. A favorable
executive summary does not convert `FAIL` or `PENDING` checks into `PASS`. Justify `N/A` entries in the technical
review. Identify any decision-critical indicator whose reliability remains unverified.

## 11. Publication and review control

- [ ] Reporting scope, period, audience, and comparison basis are documented.
- [ ] Indicators and changes are reconciled with their definitions and supporting sources.
- [ ] Actual observations, estimates, forecasts, and synthetic data are distinguishable.
- [ ] Material exceptions, data limitations, and decision-critical risks are visible.
- [ ] Recommendations and actions have accountable roles and verifiable criteria.
- [ ] Technical validation status and evidence are represented accurately.
- [ ] Confidentiality and authorized audience have been checked.

**Review / release decision:** [Not reviewed / recorded decision and date.]

Keep the English and Brazilian Portuguese versions synchronized. Record the report revision and preserve historical
reports when measurements, targets, or decisions change. Share only information appropriate for the authorized audience.
A report's approval does not establish that its recommendations were executed or that the underlying dashboard is fully
validated.

## 12. Related documentation

- [Executive dashboard principles](../docs/executive-dashboard-principles.md)
- [Dashboard requirements template](dashboard-requirements-template.md)
- [Dashboard review template](dashboard-review-template.md)
- [Laboratory README template](lab-readme-template.md)
- [Dashboard design guidelines](../docs/dashboard-design-guidelines.md)
- [Dashboard review checklist](../docs/dashboard-review-checklist.md)
- [Visualization selection guide](../docs/visualization-selection-guide.md)
- [Project roadmap](../roadmap.md)
