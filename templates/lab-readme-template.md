# LAB NN — Laboratory title

**Language:** **English (US)** | [Português (Brasil)](lab-readme-template.pt-BR.md)

<!-- Template instructions: Copy this file to labs/NN-laboratory-name/README.md and the Portuguese counterpart to
README.pt-BR.md. Replace bracketed placeholders, remove these instructions, and change the language navigation to the
actual README filenames. Adjust repository-relative links from ../ to ../../ for a laboratory directory directly under
labs/. When copied, point the dashboard review template reference to ../../templates/dashboard-review-template.md. When
copied, point the dashboard requirements template reference to ../../templates/dashboard-requirements-template.md. Keep
links to shared technical artifacts identical across languages. Do not publish empty placeholders as results. -->

## 1. Overview and scope

[Describe the problem, intended audience, purpose, and what the laboratory will build. State what is outside scope and
identify the relevant roadmap entry. Distinguish planned capabilities from existing artifacts.]

## 2. Learning objectives and deliverables

Use the [dashboard requirements template](dashboard-requirements-template.md) to define the agreed scope and acceptance
criteria where applicable. Reference the completed requirements record and its revision when available.

- [Learning objective: measurable skill or concept.]
- [Expected deliverable: dashboard, query, configuration, or other artifact.]
- [Acceptance condition for the deliverable.]

[Extend this list according to the laboratory scope. Expected deliverables are not completed results.]

## 3. Status and implementation stages

| Stage | Scope | Status | Evidence or limitation |
|---|---|---|---|
| 01 | [Stage description] | `PLANNED` | [Not executed] |

Use the following proposed lifecycle vocabulary for new laboratory records. Keep it separate from the QA outcomes
defined in Section 11.

| Status | Meaning |
|---|---|
| `PLANNED` | Work is defined but implementation has not started. |
| `IN_PROGRESS` | Implementation or investigation is ongoing. |
| `IMPLEMENTED` | The declared artifact or capability exists; applicable validation may still be pending. |
| `VALIDATED` | All applicable acceptance checks for the declared scope passed with documented evidence. |

[State the current stage, completed scope, next step, and unresolved dependencies. Update statuses only when justified
by evidence.]

## 4. Architecture and data flow

[Describe the monitored target, source, collection and processing components, Grafana data source, and dashboard. Insert
a diagram of the actual or proposed architecture and identify which it represents. Document relevant endpoints,
protocols, ports, and trust boundaries.]

| Component | Responsibility | Version or configuration reference |
|---|---|---|
| [Component] | [Role in the data flow] | [Recorded version or path] |

## 5. Prerequisites and test environment

| Requirement | Required or tested value |
|---|---|
| Operating system and architecture | [OS, release, CPU architecture] |
| Grafana and plugins | [Versions and required plugins] |
| Data sources and exporters | [Versions, access, and dependencies] |
| Execution tools | [Docker Compose, shell, package manager, or other tools as applicable] |
| Resources and connectivity | [CPU, memory, storage, ports, network access] |
| Permissions and credentials | [Required role and secure configuration method; no secrets] |

[Distinguish minimum requirements from the environment actually tested. Identify commands by operating system and shell
when they differ.]

## 6. Repository artifacts

List only artifacts that exist, or explicitly label them as planned. Add working relative links after files are created.
Use the following directory conventions where applicable:

| Path | Responsibility |
|---|---|
| `dashboards/` | Dashboard JSON definitions |
| `images/` | Sanitized screenshots and visual evidence |
| `provisioning/` | Grafana provisioning configuration |
| `queries/` | Query references and examples |
| `sample-data/` | Documented sample or synthetic inputs |
| `scripts/` | Supporting scripts and automation |
| `prometheus/` | Prometheus configuration when used |

[Record actual filenames, formats, and artifact status. Do not assume every laboratory requires every directory.]

## 7. Setup and implementation

Repeat the following subsection for each implementation step. Keep commands and configuration literals identical in both
languages.

### Step 01 — [Action or milestone]

**Purpose:** [Explain why the step is required.]

**Where to execute:** [Host or container, working directory, OS, shell, and required privilege.]

**Procedure:** [Provide the exact commands or UI actions in the correct order. Use fenced code blocks with the
appropriate language for executable commands. Explain parameters and required substitutions.]

**Expected result:** [Describe the output, state, or response that should be observed.]

**Checkpoint:** [Specify the verification command or UI location, acceptance condition, and evidence to collect. Do not
continue when a required prerequisite or checkpoint fails.]

**Observed result:** [Record the actual result after execution; otherwise state that it has not been tested.]

[Include environment setup, component startup, data-source configuration, and dashboard construction in the order
required by the actual architecture.]

## 8. Queries and metric definitions

| Query ID | Question or metric | Data source | Unit and aggregation | Reference |
|---|---|---|---|---|
| Q-01 | [Question] | [Source and scope] | [Unit, window, dimensions] | [Actual query or path] |

For each query, document the expression, required variables, expected result, and how to verify it against the source.
Distinguish counters from gauges and missing data from zero. Specify the time zone and window when relevant. Keep
PromQL, SQL, LogQL, TraceQL, API paths, metric names, and labels unchanged across languages.

## 9. Dashboard design and configuration

| Panel title | Visualization | Query ID | Unit / reduction | Threshold or state mapping | Purpose |
|---|---|---|---|---|---|
| [Actual title] | [Grafana visualization] | Q-01 | [Unit / reduction] | [Justified value or N/A] | [Decision supported] |

[Describe the dashboard title, identifier, folder, tags, data-source references, time range, refresh interval,
variables, layout, and navigation where relevant. Document meaningful thresholds and distinguish them from alert rules
or service objectives. Record the JSON model and target Grafana version before exporting or provisioning.]

## 10. Reproduction and safe shutdown

[Describe how to reproduce the exercise from a clean authorized test environment using the documented versions and
configuration. Include exact startup, import or provisioning, and health-check procedures.]

[Document the safe shutdown procedure and its impact on running processes, containers, networks, stored data, and
volumes where applicable. Separate reversible shutdown from destructive cleanup. Do not present deletion commands as
routine shutdown.]

## 11. Validation and acceptance criteria

Use the [dashboard review template](dashboard-review-template.md) to consolidate review outcomes and evidence where
applicable.

Apply the relevant criteria from the [dashboard review checklist](../docs/dashboard-review-checklist.md). Define
laboratory-specific tests and map them to applicable QA check IDs. Record the reviewed Git revision, execution date,
environment, test data, time range, and reviewer.

| Test ID | QA check ID | Procedure / input | Expected result | Observed result | Outcome | Evidence |
|---|---|---|---|---|---|---|
| T-01 | [Applicable ID] | [Test procedure] | [Criterion] | [Not executed] | `PENDING` | [Not collected] |

Use `PASS`, `FAIL`, `PENDING`, and `N/A` with the meanings in the review checklist. Justify every `N/A`. All applicable
checks must be `PASS` before declaring the reviewed scope fully validated. Static JSON checks, screenshots, and expected
outputs do not substitute for runtime verification.

[Cover source connectivity, query correctness, normal and boundary inputs, missing data, visual quality, variables,
access controls, performance, and reproducibility as applicable.]

## 12. Evidence and observed results

| Evidence ID | Related test | Artifact or path | What it demonstrates | Collection context |
|---|---|---|---|---|
| EV-01 | T-01 | [Not collected] | [Not assessed] | [Date, environment, revision] |

[Specify exactly what to collect, where to collect it, and what it demonstrates. Add links to real evidence only after
collection. Record expected and observed results separately, including failures and limitations. Identify synthetic
inputs, omit credentials and sensitive information, and preserve historical evidence without relabeling it as a later
execution.]

## 13. Troubleshooting

| Symptom | Diagnostic action | Expected observation | Corrective action |
|---|---|---|---|
| [Observed or anticipated symptom] | [Command or UI check] | [What to inspect] | [Safe corrective action] |

[Distinguish observed issues from anticipated troubleshooting scenarios. Include component health, ports, data-source
errors, query results, and missing data as relevant. Verify the result after any corrective action.]

## 14. Conclusions, limitations, and next steps

[Summarize what was actually implemented and learned, the evidence-supported validation scope, unresolved issues, and
the next implementation stage. Avoid claiming completion of unexecuted work. Link to the next laboratory only when its
documentation exists.]

## 15. References and repository navigation

- [Repository README](../README.md)
- [Project roadmap](../roadmap.md)
- [Repository architecture](../docs/repository-architecture.md)
- [Dashboard design guidelines](../docs/dashboard-design-guidelines.md)
- [Naming conventions](../docs/naming-conventions.md)
- [Visualization selection guide](../docs/visualization-selection-guide.md)
- [Executive dashboard principles](../docs/executive-dashboard-principles.md)
- [Dashboard review checklist](../docs/dashboard-review-checklist.md)

[Add authoritative references for the exact tools, versions, and concepts used in the laboratory. Remove any reference
that is not relevant to the declared scope.]
