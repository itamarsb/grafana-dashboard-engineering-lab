# Pull Request

**Language:** **English (US)** |
[Português (Brasil)](https://github.com/itamarsb/grafana-dashboard-engineering-lab/blob/main/.github/pull_request_template.pt-BR.md)

<!-- Replace the placeholders with the actual change context. Select applicable change types. Mark review items only
after verification; explain pending and non-applicable items. For a Portuguese pull request description, copy the
complementary template linked above. Do not include secrets or sensitive data. -->

## 1. Summary and motivation

<!-- Describe what changed, why it is needed, and the intended outcome. Identify the affected laboratory or shared
component. -->

**Scope:** [Affected laboratory, dashboard, or component]

**Related issue / requirements:** [Issue reference, requirement IDs, or reason not applicable]

**Out of scope:** [Excluded changes or known limitations]

## 2. Change type

- [ ] Documentation, translation, or navigation
- [ ] New laboratory or feature
- [ ] Dashboard JSON, panel, or visualization
- [ ] Query, metric, data source, or data transformation
- [ ] Provisioning, infrastructure, or configuration
- [ ] Script, automation, or CI workflow
- [ ] Bug fix, refactoring, or maintenance
- [ ] Breaking change

## 3. Implementation and compatibility

<!-- Summarize the implementation, affected artifacts, and technical decisions. Record changes to identifiers, schemas,
dependencies, versions, queries, units, and configuration when applicable. -->

| Artifact / component | Change | Compatibility impact |
|---|---|---|
| [Path or identifier] | [Actual change] | [Impact or not assessed] |

**Migration / rollback:** [Required steps, data or volume impact, and safe reversal procedure; or justified not
applicable]

Preserve existing dashboard and data-source identifiers unless a deliberate migration is necessary. Document dependent
changes and verify compatibility in the target environment.

## 4. Tests and validation

**Reviewed revision / environment:** [Commit SHA, operating system, relevant versions, data sources, test inputs, time
range, and workload as applicable]

| Test / QA ID | Procedure or command | Expected result | Observed result | Outcome | Evidence |
|---|---|---|---|---|---|
| [Applicable test or check ID] | [Exact procedure] | [Acceptance criterion] | [Not executed] | `PENDING` | [Not collected] |

Use `PASS`, `FAIL`, `PENDING`, and `N/A` with the meanings defined in the dashboard review checklist. Record a reason
for each `N/A`. Do not claim that unexecuted checks passed.

Report applicable Markdown lint and JSON syntax checks, including actual CI run links when available. The existing
workflows have path filters; a workflow that did not run is not evidence of success. JSON syntax validation does not
establish correct queries, Grafana import compatibility, or runtime behavior.

## 5. Evidence and review records

<!-- Link actual evidence, reviewed requirements, QA results, findings, and retests. Include sanitized before-and-after
screenshots for visual changes where useful. Identify synthetic data and the revision associated with each result. -->

**Evidence / review reference:** [Repository path, commit permalink, or actual CI run]

**Open findings / retests:** [Finding IDs, affected checks, corrective actions, or not assessed]

For dashboard changes, use the linked QA checklist and review record to document all applicable criteria. Preserve
historical evidence; do not relabel previous results as proof of the current change.

## 6. Author review checklist

<!-- These are review prompts, not a replacement for the 40 dashboard QA criteria. Leave unverified items unchecked and
explain them in Section 7. -->

- [ ] The change is scoped and its motivation and affected requirements are documented.
- [ ] Technical identifiers, dependencies, and compatibility impacts were reviewed.
- [ ] Applicable queries, metric semantics, units, and missing-data behavior were checked.
- [ ] Applicable dashboard JSON, import or provisioning, and visual behavior were checked.
- [ ] Applicable access controls, least privilege, and sensitive-data exposure were reviewed.
- [ ] Applicable performance and query-cost effects were assessed under documented conditions.
- [ ] Actual test outcomes and evidence are recorded, with failures and pending checks identified.
- [ ] Setup, reproduction, migration, and rollback instructions are accurate where applicable.
- [ ] No credentials, tokens, or confidential raw data are included in changed files or evidence.
- [ ] English (US) and Brazilian Portuguese documentation are synchronized, with working navigation and consistent
      technical literals.
- [ ] Claims of implementation, validation, and roadmap status are supported by the available evidence.
- [ ] Applicable automated checks and their actual results are recorded.

## 7. Limitations and reviewer decision

**Pending / failed checks and justified exclusions:** [IDs, reasons, impact, and follow-up]

**Review requested:** [Documentation-only / static / runtime / combined; specify the actual scope]

**Reviewer decision:** [Not reviewed]

A merge decision is not the same as full operational validation. Full validation of the declared scope requires
satisfaction of agreed mandatory requirements and `PASS` for all applicable QA checks, with justified `N/A` entries.
Disclose any unresolved `FAIL` or `PENDING` checks; do not present partial validation as complete. Record deferred work
separately.

## 8. Reference documents

<!-- These links point to the repository's main branch and remain usable in a pull request description. Use commit
permalinks for evidence tied to a reviewed revision. -->

- [Dashboard review checklist](https://github.com/itamarsb/grafana-dashboard-engineering-lab/blob/main/docs/dashboard-review-checklist.md)
- [Dashboard review template](https://github.com/itamarsb/grafana-dashboard-engineering-lab/blob/main/templates/dashboard-review-template.md)
- [Dashboard requirements template](https://github.com/itamarsb/grafana-dashboard-engineering-lab/blob/main/templates/dashboard-requirements-template.md)
- [Laboratory README template](https://github.com/itamarsb/grafana-dashboard-engineering-lab/blob/main/templates/lab-readme-template.md)
- [Naming conventions](https://github.com/itamarsb/grafana-dashboard-engineering-lab/blob/main/docs/naming-conventions.md)
- [Project roadmap](https://github.com/itamarsb/grafana-dashboard-engineering-lab/blob/main/roadmap.md)
