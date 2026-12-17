# Software Project Management Foundations skills

67 Codex skills adapted from *Foundations for Software Project Management in Classic and Agile Environments* by Andreas Johannsen, Anne Kramer, and Daniela Stokar von Neuforn (Springer, 2026).

Use this pack to build a project plan, turn milestones into checks you can run, and recover when evidence shows the plan is slipping. Each skill cites the printed chapter and pages that informed its procedure. [Publisher and book details](https://link.springer.com/book/10.1007/978-3-032-16797-2) · [Extraction notes](notes/extraction.md) · [Worked planning and recovery example](notes/worked-example.md)

## Start here

- `$fspm-plan-project` turns a brief into a dependency-ordered plan with estimate assumptions, owners and milestone evidence.
- `$fspm-track-project-progress` checks observed results and revises forecasts from remaining work.
- `$fspm-recover-project` builds an evidence-based recovery decision when a commitment is at risk.

## Install for Codex

```bash
git clone https://github.com/jpoindexter/software-project-management-foundations-skills.git
cd software-project-management-foundations-skills
python3 install.py
```

The installer creates links in `$CODEX_HOME/skills`, which defaults to `~/.codex/skills`. Keep the checkout in place so Codex can resolve the links. Open a new Codex turn and type `$fspm-` to see the commands.

## Command index

### 1–4 · Set up the project

| Command | When to use it |
|---|---|
| [`$fspm-define-project-success`](skills/fspm-define-project-success/SKILL.md) | Define observable success for a software project beyond schedule and cost. Use when parties disagree about what a successful delivery means. |
| [`$fspm-choose-project-organization`](skills/fspm-choose-project-organization/SKILL.md) | Choose between line-led, staff, matrix, and autonomous project organization using size, interdisciplinarity, authority, and staff availability. |
| [`$fspm-design-project-governance`](skills/fspm-design-project-governance/SKILL.md) | Clarify roles, delegated decisions, committee authority, and escalation paths for a project that crosses teams or reporting lines. |
| [`$fspm-choose-delivery-framework`](skills/fspm-choose-delivery-framework/SKILL.md) | Choose and tailor sequential, agile, or hybrid delivery based on uncertainty, usable increments, customer feedback, and governance constraints. |
| [`$fspm-tailor-company-process`](skills/fspm-tailor-company-process/SKILL.md) | Adapt an existing organizational delivery process to a project without losing traceability, required checkpoints, or evidence. |
| [`$fspm-set-up-scrum`](skills/fspm-set-up-scrum/SKILL.md) | Set up Scrum accountabilities, iteration cadence, and empirical feedback for a product team starting or repairing Scrum. |
| [`$fspm-refine-product-backlog`](skills/fspm-refine-product-backlog/SKILL.md) | Refine product and sprint backlog items around value, dependencies, readiness, and inspectable increments. |
| [`$fspm-run-sprint-feedback`](skills/fspm-run-sprint-feedback/SKILL.md) | Use Scrum planning, daily coordination, review, and retrospective to expose progress and change the next sprint. |
| [`$fspm-coordinate-multiple-agile-teams`](skills/fspm-coordinate-multiple-agile-teams/SKILL.md) | Coordinate dependencies and integration for multiple agile teams sharing a product. Use when local sprint success hides a broken combined increment. |
| [`$fspm-assess-project-feasibility`](skills/fspm-assess-project-feasibility/SKILL.md) | Assess project feasibility and decide whether to start, reduce scope, or pause before committing software delivery resources. |
| [`$fspm-write-project-charter`](skills/fspm-write-project-charter/SKILL.md) | Prepare a project order or charter that records the objective, scope, authority, assumptions, and sponsor approval for a project or new phase. |
| [`$fspm-map-project-stakeholders`](skills/fspm-map-project-stakeholders/SKILL.md) | Map stakeholders by effect, influence, and decisions they can make so feedback and approvals arrive when the plan needs them. |
| [`$fspm-prepare-delivery-agreements`](skills/fspm-prepare-delivery-agreements/SKILL.md) | Prepare software delivery terms for authorized commercial or legal review, including scope, acceptance, reliance on client input, and change handling. |
| [`$fspm-validate-initial-requirements`](skills/fspm-validate-initial-requirements/SKILL.md) | Validate requirements enough to begin work with clear boundaries, testable behavior, and explicitly open questions. |
| [`$fspm-facilitate-project-decisions`](skills/fspm-facilitate-project-decisions/SKILL.md) | Facilitate a kickoff or decision workshop where stakeholders have competing interests or unclear commitments. |

### 5 · Build the plan

| Command | When to use it |
|---|---|
| [`$fspm-plan-project`](skills/fspm-plan-project/SKILL.md) | Turn an agreed software brief into one coherent project plan with milestone evidence, sequenced work, owners, estimates, and checkpoints. |
| [`$fspm-baseline-project-scope`](skills/fspm-baseline-project-scope/SKILL.md) | Reconcile the current project definition with stakeholder expectations before writing or revising the project plan. |
| [`$fspm-plan-milestones`](skills/fspm-plan-milestones/SKILL.md) | Plan project or release milestones with observable deliverables and traceable dependencies in sequential, agile, or hybrid execution. |
| [`$fspm-build-work-breakdown`](skills/fspm-build-work-breakdown/SKILL.md) | Decompose project scope into owned, verifiable work packages that can be estimated and linked to milestones. |
| [`$fspm-link-releases-to-milestones`](skills/fspm-link-releases-to-milestones/SKILL.md) | Link an agile backlog or story map to project-level delivery commitments without freezing future sprint tasks. |
| [`$fspm-choose-estimation-method`](skills/fspm-choose-estimation-method/SKILL.md) | Choose size-based, expert, analogy, or calibrated model estimates for software work according to the quality of available evidence. |
| [`$fspm-run-expert-estimation`](skills/fspm-run-expert-estimation/SKILL.md) | Run Delphi, planning poker, or a short expert estimating session that exposes disagreement without letting early estimates anchor the group. |
| [`$fspm-estimate-with-three-points`](skills/fspm-estimate-with-three-points/SKILL.md) | Estimate an unusually uncertain activity using optimistic, most likely, and pessimistic scenarios in the same effort units. |
| [`$fspm-estimate-from-comparable-work`](skills/fspm-estimate-from-comparable-work/SKILL.md) | Estimate effort from measured comparable work, including size multipliers and known effort proportions. |
| [`$fspm-schedule-activities`](skills/fspm-schedule-activities/SKILL.md) | Build a dependency-aware activity schedule or near-term task board for software work with named owners and observable completion. |
| [`$fspm-find-critical-path`](skills/fspm-find-critical-path/SKILL.md) | Find the activity chain driving a milestone date and test which schedule changes can actually shorten it. |
| [`$fspm-plan-team-capacity`](skills/fspm-plan-team-capacity/SKILL.md) | Match project activities to skills and actual team availability, taking account of shared staffing and support workloads. |
| [`$fspm-plan-project-costs`](skills/fspm-plan-project-costs/SKILL.md) | Convert estimated work and planned spend into a budget forecast by phase or iteration that can be compared with actuals. |

### 6–7 · Track, recover and close

| Command | When to use it |
|---|---|
| [`$fspm-track-project-progress`](skills/fspm-track-project-progress/SKILL.md) | Track progress using completed work, remaining effort, and milestone forecasts. Use when activity reports rely on subjective percentages or repeated claims of nearly done. |
| [`$fspm-report-project-status`](skills/fspm-report-project-status/SKILL.md) | Produce an audience-specific status report with evidence, forecast deviations, and explicit escalation or decisions. |
| [`$fspm-run-project-control-meeting`](skills/fspm-run-project-control-meeting/SKILL.md) | Run timeboxed project meetings with the people who can decide, clear preparation, and recorded follow-up. |
| [`$fspm-chart-milestone-trend`](skills/fspm-chart-milestone-trend/SKILL.md) | Build a milestone trend analysis using forecast dates recorded at successive reporting dates. |
| [`$fspm-analyze-earned-value`](skills/fspm-analyze-earned-value/SKILL.md) | Compare planned value, earned value, and actual cost at the same reporting date to spot cost and schedule deviations. |
| [`$fspm-forecast-release-burndown`](skills/fspm-forecast-release-burndown/SKILL.md) | Use a release burndown to compare completed work, remaining scope, and an agile team's release forecast. |
| [`$fspm-assess-project-change`](skills/fspm-assess-project-change/SKILL.md) | Assess a requested project change, route it to the correct decision owner, and update the affected baseline or backlog after approval. |
| [`$fspm-recover-project`](skills/fspm-recover-project/SKILL.md) | Replan a software project after missed milestones, repeated scope drift, or unreliable progress reports. |
| [`$fspm-plan-functional-acceptance`](skills/fspm-plan-functional-acceptance/SKILL.md) | Arrange functional acceptance with explicit criteria, realistic environments, designated approvers, and a deviation log. |
| [`$fspm-prepare-formal-acceptance`](skills/fspm-prepare-formal-acceptance/SKILL.md) | Prepare formal software acceptance when a contract, internal agreement, or governance gate specifies approval and defect handling. |
| [`$fspm-close-project`](skills/fspm-close-project/SKILL.md) | Close an accepted software project with operational handover, reconciliation, and lessons future projects can use. |
| [`$fspm-run-multisource-feedback`](skills/fspm-run-multisource-feedback/SKILL.md) | Collect project closeout feedback from several viewpoints and compare it with self-assessment to guide development. |

### 8–9 · Quality and risk

| Command | When to use it |
|---|---|
| [`$fspm-plan-quality-assurance`](skills/fspm-plan-quality-assurance/SKILL.md) | Write a QA plan specifying product and process criteria, evidence, methods, responsibilities, schedule, and budget. |
| [`$fspm-review-milestone-readiness`](skills/fspm-review-milestone-readiness/SKILL.md) | Review milestone or phase readiness with documented quality evidence and an explicit proceed, conditionally proceed, or hold decision. |
| [`$fspm-choose-quality-metrics`](skills/fspm-choose-quality-metrics/SKILL.md) | Choose actionable progress and quality metrics, with clear units and safeguards against perverse incentives. |
| [`$fspm-audit-project-process`](skills/fspm-audit-project-process/SKILL.md) | Conduct a bounded process audit comparing agreed practices with evidence from actual project work. |
| [`$fspm-validate-critical-process`](skills/fspm-validate-critical-process/SKILL.md) | Validate that a critical workflow repeatedly produces its intended outcome under representative conditions. |
| [`$fspm-plan-product-verification`](skills/fspm-plan-product-verification/SKILL.md) | Plan product verification across component, integration, and system boundaries for sequential or agile delivery. |
| [`$fspm-triage-quality-deviation`](skills/fspm-triage-quality-deviation/SKILL.md) | Triage a failed test or process deviation using evidence, impact, and corrective follow-up. |
| [`$fspm-identify-project-risks`](skills/fspm-identify-project-risks/SKILL.md) | Run structured risk identification across project phases, then capture triggers, causes, and effects in a risk register. |
| [`$fspm-analyze-fault-tree`](skills/fspm-analyze-fault-tree/SKILL.md) | Use top-down fault tree analysis to understand which individual or combined failures could cause a software project or system outcome to fail. |
| [`$fspm-run-failure-mode-analysis`](skills/fspm-run-failure-mode-analysis/SKILL.md) | Run FMEA for a scoped subsystem or process with failure modes, effects, ratings, controls, and reassessment. |
| [`$fspm-rank-project-risks`](skills/fspm-rank-project-risks/SKILL.md) | Prioritize software project risks using calibrated probability and impact categories, with visible uncertainty and escalation thresholds. |
| [`$fspm-plan-risk-responses`](skills/fspm-plan-risk-responses/SKILL.md) | Choose risk treatment, an observable trigger, contingency actions and an accountable owner for each material project risk. |
| [`$fspm-review-risk-register`](skills/fspm-review-risk-register/SKILL.md) | Run a recurring project risk review that detects new risks, validates responses, and updates the plan when exposure changes. |

### 10–12 · Support and improve the team

| Command | When to use it |
|---|---|
| [`$fspm-plan-project-staffing`](skills/fspm-plan-project-staffing/SKILL.md) | Turn delivery work into a staffing and continuity plan with HR or line managers when roles, skills, availability or staffing changes threaten commitments. |
| [`$fspm-support-team-through-project`](skills/fspm-support-team-through-project/SKILL.md) | Plan team support from onboarding and collaboration through skill development and project transition. |
| [`$fspm-repair-team-communication`](skills/fspm-repair-team-communication/SKILL.md) | Repair a project communication breakdown where people are interpreting the same message differently or withholding bad news. |
| [`$fspm-give-constructive-feedback`](skills/fspm-give-constructive-feedback/SKILL.md) | Prepare a specific, respectful feedback conversation about a behavior affecting project outcomes. |
| [`$fspm-address-team-motivation`](skills/fspm-address-team-motivation/SKILL.md) | Investigate a loss of project engagement and choose a support action grounded in the affected person's work conditions. |
| [`$fspm-adapt-project-leadership`](skills/fspm-adapt-project-leadership/SKILL.md) | Choose a level of direction, facilitation, or delegation that matches the team's readiness and the decision's risk. |
| [`$fspm-diagnose-team-stage`](skills/fspm-diagnose-team-stage/SKILL.md) | Use Tuckman's team-development stages as a working hypothesis for a team facing onboarding, conflict, instability or closure. |
| [`$fspm-balance-team-contributions`](skills/fspm-balance-team-contributions/SKILL.md) | Use team-role observations to spot missing or overrepresented contributions without treating the roles as fixed personality labels. |
| [`$fspm-assess-process-capability`](skills/fspm-assess-process-capability/SKILL.md) | Assess a particular software project process against capability criteria and distinguish local improvement findings from formal appraisal claims. |
| [`$fspm-map-agile-evidence-to-controls`](skills/fspm-map-agile-evidence-to-controls/SKILL.md) | Map existing agile evidence to process-model expectations for scope, estimates, interfaces, risk and progress. |
| [`$fspm-test-design-challenge`](skills/fspm-test-design-challenge/SKILL.md) | Frame an unclear software problem with user evidence and test competing approaches using a low-cost prototype. |

### Cross-chapter · Apply the checks

| Command | When to use it |
|---|---|
| [`$fspm-control-work-in-progress`](skills/fspm-control-work-in-progress/SKILL.md) | Limit work in progress when concurrent tasks, blocked reviews, or frequent switching hide project delays. |
| [`$fspm-plan-external-dependencies`](skills/fspm-plan-external-dependencies/SKILL.md) | Plan customer inputs, vendor deliverables and external reviews as dependencies with dates, acceptance checks and escalation. |
| [`$fspm-audit-plan-consistency`](skills/fspm-audit-plan-consistency/SKILL.md) | Find contradictions among work breakdown, milestones, estimates, capacity, budget, approvals, and acceptance criteria after a project plan changes. |
