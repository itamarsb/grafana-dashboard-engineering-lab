# Dashboard Review Checklist

**Language:** **English (US)** | [Português (Brasil)](dashboard-review-checklist.pt-BR.md)

## 1. Purpose and scope

Use this quality assurance (QA) checklist to review dashboards in the Grafana Dashboard Engineering Lab. It
operationalizes the [dashboard design guidelines](dashboard-design-guidelines.md) and supports the quality and
performance exercises in the [project roadmap](../roadmap.md), particularly LAB 34 and LAB 35. It is a reusable review
procedure, not a completed test report.

## 2. How to conduct a review

1. Identify the laboratory, dashboard, Git commit, reviewer, date, target audience, and scope.
2. Record the Grafana and data-source versions, environment, time range, time zone, variables, and test inputs or
   workload.
3. Review the exported JSON and documentation, then execute the applicable runtime checks in an authorized test
   environment. Do not generate disruptive traffic in production.
4. Record each check by its stable identifier, outcome, evidence, and any finding. Keep the checklist unchecked until
   the corresponding requirement has actually been verified.
5. Classify non-applicable checks explicitly, document corrective actions, and repeat affected checks after changes.

Use the same outcome identifiers in either language:

| Outcome | Meaning |
|---|---|
| `PASS` | Applicable requirement verified successfully with evidence. |
| `FAIL` | Applicable requirement was tested and did not meet its criterion. |
| `PENDING` | Applicable check not performed or insufficient evidence. |
| `N/A` | Requirement does not apply to the documented scope; record the reason. |

## 3. Review checklist

The checkboxes below are intentionally unmarked. Mark an item only for `PASS`; use the review record to distinguish
other outcomes.

### A. Audience, scope, and requirements

- [ ] **A-01** — The intended audience, decision, and dashboard scope are documented.
- [ ] **A-02** — Every panel answers a relevant question; redundant or decorative panels are excluded.
- [ ] **A-03** — The monitored service, host, environment, and reporting period are identifiable where relevant.
- [ ] **A-04** — Business impact, SLI, SLO, and SLA claims have documented definitions and supporting data; laboratory
      examples are clearly identified.

### B. Data sources, queries, and metric correctness

- [ ] **B-01** — Required data sources resolve to the intended instances and can be queried in the target environment.
- [ ] **B-02** — Metric names, labels, filters, SQL columns, or API fields match the actual source schema.
- [ ] **B-03** — Representative query results are compared with an independent source query or a known test input for
      the same time range and dimensions.
- [ ] **B-04** — Counter rates and increases use appropriate windows and account for resets; gauges are interpreted
      according to their actual semantics.
- [ ] **B-05** — Aggregations, grouping, denominators, and transformations are verified, including unmatched records or
      duplicate rows when data is combined.
- [ ] **B-06** — Percentile calculations use an appropriate distribution and observation window rather than an
      unjustified average of percentiles.
- [ ] **B-07** — Units and scaling are correct: ratio versus percentage, bytes versus bits, SI versus IEC, and seconds
      versus milliseconds.
- [ ] **B-08** — Legends and panel calculations identify the intended dimensions and reduction (for example, latest,
      mean, or maximum).

### C. Time, missing data, and thresholds

- [ ] **C-01** — Time range, time zone, query step, and aggregation window are appropriate and consistent where
      comparisons require them.
- [ ] **C-02** — A normal case and relevant boundary cases are exercised with known input or observed reference data.
- [ ] **C-03** — Zero values, missing series, stale data, and query errors are distinguishable; missing data is not
      silently converted to zero.
- [ ] **C-04** — Threshold values, units, risk direction, and rationale are documented; values immediately below, at,
      and above applicable boundaries are tested.
- [ ] **C-05** — Illustrative thresholds are not represented as production SLOs, SLAs, or alert rules.

### D. Visual quality and accessibility

- [ ] **D-01** — The layout progresses from context and health to trends and detailed analysis.
- [ ] **D-02** — Each visualization matches the question and data shape; axes, ranges, and scales do not mislead.
- [ ] **D-03** — Titles, units, legends, and labels are readable and unambiguous at the intended screen size.
- [ ] **D-04** — Comparable panels have consistent units, scales, and color semantics.
- [ ] **D-05** — Status is understandable without relying on color alone; text and background contrast are adequate.

### E. Variables, navigation, and interaction

- [ ] **E-01** — Variables have meaningful names, defaults, and valid options for the intended scope.
- [ ] **E-02** — Single-value, multi-value, All, chained, and empty selections are tested where applicable.
- [ ] **E-03** — Variable values affect the intended queries and panels without unintentionally including unrelated
      resources.
- [ ] **E-04** — Dashboard links, data links, and runbook destinations work and preserve intended time and filter
      context where supported.

### F. Security and access control

- [ ] **F-01** — Dashboard and data-source permissions are checked using the intended viewer role, not only an
      administrator account.
- [ ] **F-02** — Authorization is enforced by the relevant service or data-source boundary; variables are not treated as
      security controls.
- [ ] **F-03** — Data-source access uses the privileges required for the documented purpose; read-only access is
      preferred for visualization queries where supported.
- [ ] **F-04** — Exported JSON, provisioning files, links, screenshots, and recorded query results contain no
      credentials, tokens, or sensitive customer data.

### G. Performance and query cost

- [ ] **G-01** — Refresh rate and query resolution are appropriate to collection frequency and user needs.
- [ ] **G-02** — Time ranges, cardinality, returned series, repeated panels, variables, and transformations have been
      reviewed for unnecessary query load.
- [ ] **G-03** — Query and dashboard load times are measured under documented representative conditions and compared
      with the applicable project requirements, if any.
- [ ] **G-04** — Performance improvement claims are supported by comparable before-and-after measurements; no arbitrary
      universal limit is assumed.

### H. Version control, reproducibility, and evidence

- [ ] **H-01** — Dashboard JSON parses successfully; dashboard and panel identifiers and data-source references are
      checked for the intended environment.
- [ ] **H-02** — The reviewed dashboard can be imported or provisioned in the documented test environment using the
      recorded configuration and dependencies.
- [ ] **H-03** — The README describes the required setup, versions, data sources, and steps needed to reproduce the
      applicable exercise.
- [ ] **H-04** — Relevant dashboard definitions, queries, and sanitized evidence are stored in the corresponding
      laboratory directories, with references that resolve.
- [ ] **H-05** — Review records identify the reviewed revision, environment, test conditions, findings, and checks still
      pending.
- [ ] **H-06** — Operational validation is claimed only for checks actually performed; JSON syntax checks and
      screenshots alone do not establish metric correctness or full runtime validation.

## 4. Review record and acceptance

Use the [dashboard review template](../templates/dashboard-review-template.md) to formally record outcomes for all 40
criteria, tests, evidence, and corrective actions.

For each review, record the context from Section 2 and use a result table with one row per check. The following row is
an unexecuted example; expand the table as needed.

| Check ID | Outcome | Evidence or reason | Finding / corrective action |
|---|---|---|---|
| A-01 | `PENDING` | Not yet reviewed | Not assessed |

Acceptance for the declared review scope requires all applicable checks to be `PASS`, with justified `N/A` entries. A
`FAIL` or `PENDING` prevents declaring that scope fully validated. Record the overall outcome and any limitations;
partial or static reviews must not be presented as complete operational validation.

Keep sanitized evidence linked to the check IDs and the reviewed Git revision. Use the laboratory's `dashboards/`,
`queries/`, and `images/` directories as appropriate; do not commit raw sensitive data.

## 5. Related documentation

- [Pull request template](../.github/pull_request_template.md)
- [Executive dashboard principles](executive-dashboard-principles.md)
- [Visualization selection guide](visualization-selection-guide.md)
- [Naming conventions](naming-conventions.md)
- [Dashboard design guidelines](dashboard-design-guidelines.md)
- [Repository architecture](repository-architecture.md)
- [LAB 01 — Grafana Dashboard Design Fundamentals](../labs/01-grafana-dashboard-design-fundamentals/README.md)
- [LAB 02 — Linux Infrastructure Dashboard](../labs/02-linux-infrastructure-dashboard/README.md)
- [LAB 02 — PromQL reference](../labs/02-linux-infrastructure-dashboard/queries/promql.md)
- [Project roadmap](../roadmap.md)
