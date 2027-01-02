# agent-skills

A growing collection of production-ready, **vendor-neutral Agent Skills** — usable by any AI agent or product. Each skill lives in `skills/<skill-name>/` with a `SKILL.md` (YAML frontmatter + instructions) and runnable Python reference code.

Compatible with the [skills.sh](https://skills.sh) directory layout.

## Browse the playground

Live site: **[https://sisodiabhumca.github.io/agent-skills/](https://sisodiabhumca.github.io/agent-skills/)**

Search skills, copy Claude/ChatGPT/Gemini prompts, and grab `npx skills add` install commands from the browser.

Rebuild the static catalog after adding skills:

```bash
python scripts/build_docs_site.py
```

## Install (whole collection)

```bash
npx skills add sisodiabhumca/agent-skills
```

## Install one skill

```bash
npx skills add https://github.com/sisodiabhumca/agent-skills --skill product-analytics-investigator
```

## Skills

The table below is auto-generated from each skill's `SKILL.md` frontmatter. Run `python scripts/update_readme.py` after adding a skill to refresh it.

<!-- SKILLS-TABLE-START -->
| Skill | Description |
|---|---|
| [`ab-test-power-calculator`](./skills/ab-test-power-calculator) | Vendor-neutral skill to estimate experiment power, sample size, and runtime for product experiments. |
| [`access-review-coverage-auditor`](./skills/access-review-coverage-auditor) | Vendor-neutral skill to audit access review coverage and flag stale grants or missing attestations. |
| [`accessibility-alt-text-auditor`](./skills/accessibility-alt-text-auditor) | Vendor-neutral skill to audit image alt-text coverage and basic quality heuristics for accessibility. |
| [`account-expansion-signal-scorer`](./skills/account-expansion-signal-scorer) | Vendor-neutral skill to score expansion readiness from usage growth, seat utilization, and support health. |
| [`ai-eval-regression-tester`](./skills/ai-eval-regression-tester) | Use to run a regression eval suite over an LLM application — fixed test cases with deterministic graders (exact match, JSON schema, regex, embedding similarity, LLM-as-judge). |
| [`ai-guardrail-coverage-auditor`](./skills/ai-guardrail-coverage-auditor) | Vendor-neutral skill to audit AI feature guardrail coverage for prompt injection and unsafe output paths. |
| [`ai-prompt-regression-tracker`](./skills/ai-prompt-regression-tracker) | Vendor-neutral skill to track prompt regressions across model versions with tagged eval outcomes. |
| [`alert-fatigue-analyzer`](./skills/alert-fatigue-analyzer) | Vendor-neutral skill to analyze noisy alerts and recommend threshold and routing changes. |
| [`analytics-access-analyzer`](./skills/analytics-access-analyzer) | Vendor-neutral skill to analytics access analyzer and produce prioritized, actionable findings. |
| [`analytics-alert-auditor`](./skills/analytics-alert-auditor) | Vendor-neutral skill to analytics alert auditor and produce prioritized, actionable findings. |
| [`analytics-backlog-analyzer`](./skills/analytics-backlog-analyzer) | Vendor-neutral skill to analytics backlog analyzer and produce prioritized, actionable findings. |
| [`analytics-budget-analyzer`](./skills/analytics-budget-analyzer) | Vendor-neutral skill to analytics budget analyzer and produce prioritized, actionable findings. |
| [`analytics-consent-analyzer`](./skills/analytics-consent-analyzer) | Vendor-neutral skill to analytics consent analyzer and produce prioritized, actionable findings. |
| [`analytics-contract-auditor`](./skills/analytics-contract-auditor) | Vendor-neutral skill to analytics contract auditor and produce prioritized, actionable findings. |
| [`analytics-cost-auditor`](./skills/analytics-cost-auditor) | Vendor-neutral skill to analytics cost auditor and produce prioritized, actionable findings. |
| [`analytics-dashboard-analyzer`](./skills/analytics-dashboard-analyzer) | Vendor-neutral skill to analytics dashboard analyzer and produce prioritized, actionable findings. |
| [`analytics-entitlement-auditor`](./skills/analytics-entitlement-auditor) | Vendor-neutral skill to analytics entitlement auditor and produce prioritized, actionable findings. |
| [`analytics-experiment-analyzer`](./skills/analytics-experiment-analyzer) | Vendor-neutral skill to analytics experiment analyzer and produce prioritized, actionable findings. |
| [`analytics-forecast-analyzer`](./skills/analytics-forecast-analyzer) | Vendor-neutral skill to analytics forecast analyzer and produce prioritized, actionable findings. |
| [`analytics-funnel-auditor`](./skills/analytics-funnel-auditor) | Vendor-neutral skill to analytics funnel auditor and produce prioritized, actionable findings. |
| [`analytics-incident-auditor`](./skills/analytics-incident-auditor) | Vendor-neutral skill to analytics incident auditor and produce prioritized, actionable findings. |
| [`analytics-latency-auditor`](./skills/analytics-latency-auditor) | Vendor-neutral skill to analytics latency auditor and produce prioritized, actionable findings. |
| [`analytics-migration-analyzer`](./skills/analytics-migration-analyzer) | Vendor-neutral skill to analytics migration analyzer and produce prioritized, actionable findings. |
| [`analytics-policy-auditor`](./skills/analytics-policy-auditor) | Vendor-neutral skill to analytics policy auditor and produce prioritized, actionable findings. |
| [`analytics-quota-auditor`](./skills/analytics-quota-auditor) | Vendor-neutral skill to analytics quota auditor and produce prioritized, actionable findings. |
| [`analytics-schema-auditor`](./skills/analytics-schema-auditor) | Vendor-neutral skill to analytics schema auditor and produce prioritized, actionable findings. |
| [`analytics-ticket-auditor`](./skills/analytics-ticket-auditor) | Vendor-neutral skill to analytics ticket auditor and produce prioritized, actionable findings. |
| [`analytics-usage-analyzer`](./skills/analytics-usage-analyzer) | Vendor-neutral skill to analytics usage analyzer and produce prioritized, actionable findings. |
| [`analytics-webhook-analyzer`](./skills/analytics-webhook-analyzer) | Vendor-neutral skill to analytics webhook analyzer and produce prioritized, actionable findings. |
| [`api-access-analyzer`](./skills/api-access-analyzer) | Vendor-neutral skill to api access analyzer and produce prioritized, actionable findings. |
| [`api-alert-auditor`](./skills/api-alert-auditor) | Vendor-neutral skill to api alert auditor and produce prioritized, actionable findings. |
| [`api-backlog-analyzer`](./skills/api-backlog-analyzer) | Vendor-neutral skill to api backlog analyzer and produce prioritized, actionable findings. |
| [`api-budget-analyzer`](./skills/api-budget-analyzer) | Vendor-neutral skill to api budget analyzer and produce prioritized, actionable findings. |
| [`api-changelog-impact-analyzer`](./skills/api-changelog-impact-analyzer) | Vendor-neutral skill for analyzing an API changelog and identifying likely breaking changes and downstream impacts. |
| [`api-changelog-summarizer`](./skills/api-changelog-summarizer) | Vendor-neutral skill to convert an API diff (before/after schemas or endpoints) into a structured changelog with breaking changes and migration guidance. |
| [`api-cohort-auditor`](./skills/api-cohort-auditor) | Vendor-neutral skill to api cohort auditor and produce prioritized, actionable findings. |
| [`api-consent-analyzer`](./skills/api-consent-analyzer) | Vendor-neutral skill to api consent analyzer and produce prioritized, actionable findings. |
| [`api-contract-auditor`](./skills/api-contract-auditor) | Vendor-neutral skill to api contract auditor and produce prioritized, actionable findings. |
| [`api-contract-diff`](./skills/api-contract-diff) | Vendor-neutral skill to compare two OpenAPI 3 specifications and produce a structured contract change report with breaking-change detection. |
| [`api-cost-auditor`](./skills/api-cost-auditor) | Vendor-neutral skill to api cost auditor and produce prioritized, actionable findings. |
| [`api-dashboard-analyzer`](./skills/api-dashboard-analyzer) | Vendor-neutral skill to api dashboard analyzer and produce prioritized, actionable findings. |
| [`api-deprecation-impact-analyzer`](./skills/api-deprecation-impact-analyzer) | Vendor-neutral skill to analyze API deprecation impact on consumers and migration urgency. |
| [`api-entitlement-auditor`](./skills/api-entitlement-auditor) | Vendor-neutral skill to api entitlement auditor and produce prioritized, actionable findings. |
| [`api-error-budget-tracker`](./skills/api-error-budget-tracker) | Vendor-neutral skill to analyze API reliability metrics and summarize error budget burn with mitigation guidance. |
| [`api-experiment-analyzer`](./skills/api-experiment-analyzer) | Vendor-neutral skill to api experiment analyzer and produce prioritized, actionable findings. |
| [`api-forecast-analyzer`](./skills/api-forecast-analyzer) | Vendor-neutral skill to api forecast analyzer and produce prioritized, actionable findings. |
| [`api-funnel-auditor`](./skills/api-funnel-auditor) | Vendor-neutral skill to api funnel auditor and produce prioritized, actionable findings. |
| [`api-incident-auditor`](./skills/api-incident-auditor) | Vendor-neutral skill to api incident auditor and produce prioritized, actionable findings. |
| [`api-latency-auditor`](./skills/api-latency-auditor) | Vendor-neutral skill to api latency auditor and produce prioritized, actionable findings. |
| [`api-latency-budget-tracker`](./skills/api-latency-budget-tracker) | Vendor-neutral skill to track API latency budgets and surface endpoints burning remaining budget. |
| [`api-migration-analyzer`](./skills/api-migration-analyzer) | Vendor-neutral skill to api migration analyzer and produce prioritized, actionable findings. |
| [`api-policy-auditor`](./skills/api-policy-auditor) | Vendor-neutral skill to api policy auditor and produce prioritized, actionable findings. |
| [`api-quota-auditor`](./skills/api-quota-auditor) | Vendor-neutral skill to api quota auditor and produce prioritized, actionable findings. |
| [`api-rate-limit-impact-analyzer`](./skills/api-rate-limit-impact-analyzer) | Vendor-neutral skill to analyze rate-limit events and estimate customer-facing impact. |
| [`api-schema-auditor`](./skills/api-schema-auditor) | Vendor-neutral skill to api schema auditor and produce prioritized, actionable findings. |
| [`api-ticket-auditor`](./skills/api-ticket-auditor) | Vendor-neutral skill to api ticket auditor and produce prioritized, actionable findings. |
| [`api-usage-analyzer`](./skills/api-usage-analyzer) | Vendor-neutral skill to api usage analyzer and produce prioritized, actionable findings. |
| [`api-webhook-analyzer`](./skills/api-webhook-analyzer) | Vendor-neutral skill to api webhook analyzer and produce prioritized, actionable findings. |
| [`architecture-map-builder`](./skills/architecture-map-builder) | Use to build a service / component map from a GitHub or GitLab monorepo or set of repos. |
| [`audience-cohort-overlap-checker`](./skills/audience-cohort-overlap-checker) | Vendor-neutral skill to detect overlapping marketing cohorts and estimate double-count risk. |
| [`backlog-prioritization-assistant`](./skills/backlog-prioritization-assistant) | Vendor-neutral skill to prioritize a backlog using configurable scoring (RICE/WSJF-style) and produce a ranked list with rationale. |
| [`backup-restore-readiness-auditor`](./skills/backup-restore-readiness-auditor) | Vendor-neutral skill to audit backup coverage and restore-test freshness for critical systems. |
| [`billing-access-analyzer`](./skills/billing-access-analyzer) | Vendor-neutral skill to billing access analyzer and produce prioritized, actionable findings. |
| [`billing-alert-auditor`](./skills/billing-alert-auditor) | Vendor-neutral skill to billing alert auditor and produce prioritized, actionable findings. |
| [`billing-backlog-analyzer`](./skills/billing-backlog-analyzer) | Vendor-neutral skill to billing backlog analyzer and produce prioritized, actionable findings. |
| [`billing-budget-analyzer`](./skills/billing-budget-analyzer) | Vendor-neutral skill to billing budget analyzer and produce prioritized, actionable findings. |
| [`billing-cohort-auditor`](./skills/billing-cohort-auditor) | Vendor-neutral skill to billing cohort auditor and produce prioritized, actionable findings. |
| [`billing-consent-analyzer`](./skills/billing-consent-analyzer) | Vendor-neutral skill to billing consent analyzer and produce prioritized, actionable findings. |
| [`billing-contract-auditor`](./skills/billing-contract-auditor) | Vendor-neutral skill to billing contract auditor and produce prioritized, actionable findings. |
| [`billing-cost-auditor`](./skills/billing-cost-auditor) | Vendor-neutral skill to billing cost auditor and produce prioritized, actionable findings. |
| [`billing-dashboard-analyzer`](./skills/billing-dashboard-analyzer) | Vendor-neutral skill to billing dashboard analyzer and produce prioritized, actionable findings. |
| [`billing-dispute-triage-assistant`](./skills/billing-dispute-triage-assistant) | Vendor-neutral skill to triage billing disputes and recommend resolution paths with evidence checks. |
| [`billing-entitlement-auditor`](./skills/billing-entitlement-auditor) | Vendor-neutral skill to billing entitlement auditor and produce prioritized, actionable findings. |
| [`billing-experiment-analyzer`](./skills/billing-experiment-analyzer) | Vendor-neutral skill to billing experiment analyzer and produce prioritized, actionable findings. |
| [`billing-forecast-analyzer`](./skills/billing-forecast-analyzer) | Vendor-neutral skill to billing forecast analyzer and produce prioritized, actionable findings. |
| [`billing-funnel-auditor`](./skills/billing-funnel-auditor) | Vendor-neutral skill to billing funnel auditor and produce prioritized, actionable findings. |
| [`billing-incident-auditor`](./skills/billing-incident-auditor) | Vendor-neutral skill to billing incident auditor and produce prioritized, actionable findings. |
| [`billing-latency-auditor`](./skills/billing-latency-auditor) | Vendor-neutral skill to billing latency auditor and produce prioritized, actionable findings. |
| [`billing-migration-analyzer`](./skills/billing-migration-analyzer) | Vendor-neutral skill to billing migration analyzer and produce prioritized, actionable findings. |
| [`billing-policy-auditor`](./skills/billing-policy-auditor) | Vendor-neutral skill to billing policy auditor and produce prioritized, actionable findings. |
| [`billing-quota-auditor`](./skills/billing-quota-auditor) | Vendor-neutral skill to billing quota auditor and produce prioritized, actionable findings. |
| [`billing-schema-auditor`](./skills/billing-schema-auditor) | Vendor-neutral skill to billing schema auditor and produce prioritized, actionable findings. |
| [`billing-ticket-auditor`](./skills/billing-ticket-auditor) | Vendor-neutral skill to billing ticket auditor and produce prioritized, actionable findings. |
| [`billing-usage-analyzer`](./skills/billing-usage-analyzer) | Vendor-neutral skill to billing usage analyzer and produce prioritized, actionable findings. |
| [`billing-webhook-analyzer`](./skills/billing-webhook-analyzer) | Vendor-neutral skill to billing webhook analyzer and produce prioritized, actionable findings. |
| [`board-metric-narrative-builder`](./skills/board-metric-narrative-builder) | Vendor-neutral skill to build concise board narratives from KPI deltas and risk callouts. |
| [`brand-mention-sentiment-tracker`](./skills/brand-mention-sentiment-tracker) | Vendor-neutral skill to summarize brand mention sentiment and escalate material reputation risks. |
| [`budget-variance-explainer`](./skills/budget-variance-explainer) | Vendor-neutral skill to explain budget variance by owner, category, and timing drivers. |
| [`cache-invalidation-planner`](./skills/cache-invalidation-planner) | Vendor-neutral skill to plan cache invalidation strategies for high-risk data updates. |
| [`canary-release-decision-helper`](./skills/canary-release-decision-helper) | Vendor-neutral skill to recommend canary continue/abort decisions from guardrail metrics. |
| [`capacity-planning-signal-analyzer`](./skills/capacity-planning-signal-analyzer) | Vendor-neutral skill to synthesize utilization trends and forecast capacity risks for platform teams. |
| [`capacity-reservation-optimizer`](./skills/capacity-reservation-optimizer) | Vendor-neutral skill to optimize capacity reservations from forecast demand and utilization history. |
| [`catalog-access-analyzer`](./skills/catalog-access-analyzer) | Vendor-neutral skill to catalog access analyzer and produce prioritized, actionable findings. |
| [`catalog-alert-auditor`](./skills/catalog-alert-auditor) | Vendor-neutral skill to catalog alert auditor and produce prioritized, actionable findings. |
| [`catalog-backlog-analyzer`](./skills/catalog-backlog-analyzer) | Vendor-neutral skill to catalog backlog analyzer and produce prioritized, actionable findings. |
| [`catalog-budget-analyzer`](./skills/catalog-budget-analyzer) | Vendor-neutral skill to catalog budget analyzer and produce prioritized, actionable findings. |
| [`catalog-cohort-auditor`](./skills/catalog-cohort-auditor) | Vendor-neutral skill to catalog cohort auditor and produce prioritized, actionable findings. |
| [`catalog-consent-analyzer`](./skills/catalog-consent-analyzer) | Vendor-neutral skill to catalog consent analyzer and produce prioritized, actionable findings. |
| [`catalog-contract-auditor`](./skills/catalog-contract-auditor) | Vendor-neutral skill to catalog contract auditor and produce prioritized, actionable findings. |
| [`catalog-cost-auditor`](./skills/catalog-cost-auditor) | Vendor-neutral skill to catalog cost auditor and produce prioritized, actionable findings. |
| [`catalog-dashboard-analyzer`](./skills/catalog-dashboard-analyzer) | Vendor-neutral skill to catalog dashboard analyzer and produce prioritized, actionable findings. |
| [`catalog-entitlement-auditor`](./skills/catalog-entitlement-auditor) | Vendor-neutral skill to catalog entitlement auditor and produce prioritized, actionable findings. |
| [`catalog-experiment-analyzer`](./skills/catalog-experiment-analyzer) | Vendor-neutral skill to catalog experiment analyzer and produce prioritized, actionable findings. |
| [`catalog-forecast-analyzer`](./skills/catalog-forecast-analyzer) | Vendor-neutral skill to catalog forecast analyzer and produce prioritized, actionable findings. |
| [`catalog-funnel-auditor`](./skills/catalog-funnel-auditor) | Vendor-neutral skill to catalog funnel auditor and produce prioritized, actionable findings. |
| [`catalog-incident-auditor`](./skills/catalog-incident-auditor) | Vendor-neutral skill to catalog incident auditor and produce prioritized, actionable findings. |
| [`catalog-latency-auditor`](./skills/catalog-latency-auditor) | Vendor-neutral skill to catalog latency auditor and produce prioritized, actionable findings. |
| [`catalog-migration-analyzer`](./skills/catalog-migration-analyzer) | Vendor-neutral skill to catalog migration analyzer and produce prioritized, actionable findings. |
| [`catalog-policy-auditor`](./skills/catalog-policy-auditor) | Vendor-neutral skill to catalog policy auditor and produce prioritized, actionable findings. |
| [`catalog-quota-auditor`](./skills/catalog-quota-auditor) | Vendor-neutral skill to catalog quota auditor and produce prioritized, actionable findings. |
| [`catalog-schema-auditor`](./skills/catalog-schema-auditor) | Vendor-neutral skill to catalog schema auditor and produce prioritized, actionable findings. |
| [`catalog-ticket-auditor`](./skills/catalog-ticket-auditor) | Vendor-neutral skill to catalog ticket auditor and produce prioritized, actionable findings. |
| [`catalog-usage-analyzer`](./skills/catalog-usage-analyzer) | Vendor-neutral skill to catalog usage analyzer and produce prioritized, actionable findings. |
| [`catalog-webhook-analyzer`](./skills/catalog-webhook-analyzer) | Vendor-neutral skill to catalog webhook analyzer and produce prioritized, actionable findings. |
| [`change-request-risk-scorer`](./skills/change-request-risk-scorer) | Vendor-neutral skill to score change requests using blast radius, rollback readiness, and dependency impact. |
| [`churn-winback-offer-ranker`](./skills/churn-winback-offer-ranker) | Vendor-neutral skill to rank winback offers by expected save rate and margin impact. |
| [`cloud-access-analyzer`](./skills/cloud-access-analyzer) | Vendor-neutral skill to cloud access analyzer and produce prioritized, actionable findings. |
| [`cloud-alert-auditor`](./skills/cloud-alert-auditor) | Vendor-neutral skill to cloud alert auditor and produce prioritized, actionable findings. |
| [`cloud-backlog-analyzer`](./skills/cloud-backlog-analyzer) | Vendor-neutral skill to cloud backlog analyzer and produce prioritized, actionable findings. |
| [`cloud-budget-analyzer`](./skills/cloud-budget-analyzer) | Vendor-neutral skill to cloud budget analyzer and produce prioritized, actionable findings. |
| [`cloud-consent-analyzer`](./skills/cloud-consent-analyzer) | Vendor-neutral skill to cloud consent analyzer and produce prioritized, actionable findings. |
| [`cloud-contract-auditor`](./skills/cloud-contract-auditor) | Vendor-neutral skill to cloud contract auditor and produce prioritized, actionable findings. |
| [`cloud-cost-auditor`](./skills/cloud-cost-auditor) | Vendor-neutral skill to cloud cost auditor and produce prioritized, actionable findings. |
| [`cloud-cost-tag-coverage-auditor`](./skills/cloud-cost-tag-coverage-auditor) | Audit cloud resource export data for missing or invalid cost allocation tags and output a vendor-neutral remediation plan. |
| [`cloud-dashboard-analyzer`](./skills/cloud-dashboard-analyzer) | Vendor-neutral skill to cloud dashboard analyzer and produce prioritized, actionable findings. |
| [`cloud-dependency-analyzer`](./skills/cloud-dependency-analyzer) | Vendor-neutral skill to cloud dependency analyzer and produce prioritized, actionable findings. |
| [`cloud-entitlement-auditor`](./skills/cloud-entitlement-auditor) | Vendor-neutral skill to cloud entitlement auditor and produce prioritized, actionable findings. |
| [`cloud-experiment-analyzer`](./skills/cloud-experiment-analyzer) | Vendor-neutral skill to cloud experiment analyzer and produce prioritized, actionable findings. |
| [`cloud-forecast-analyzer`](./skills/cloud-forecast-analyzer) | Vendor-neutral skill to cloud forecast analyzer and produce prioritized, actionable findings. |
| [`cloud-funnel-auditor`](./skills/cloud-funnel-auditor) | Vendor-neutral skill to cloud funnel auditor and produce prioritized, actionable findings. |
| [`cloud-incident-auditor`](./skills/cloud-incident-auditor) | Vendor-neutral skill to cloud incident auditor and produce prioritized, actionable findings. |
| [`cloud-latency-auditor`](./skills/cloud-latency-auditor) | Vendor-neutral skill to cloud latency auditor and produce prioritized, actionable findings. |
| [`cloud-migration-analyzer`](./skills/cloud-migration-analyzer) | Vendor-neutral skill to cloud migration analyzer and produce prioritized, actionable findings. |
| [`cloud-policy-auditor`](./skills/cloud-policy-auditor) | Vendor-neutral skill to cloud policy auditor and produce prioritized, actionable findings. |
| [`cloud-quota-auditor`](./skills/cloud-quota-auditor) | Vendor-neutral skill to cloud quota auditor and produce prioritized, actionable findings. |
| [`cloud-schema-auditor`](./skills/cloud-schema-auditor) | Vendor-neutral skill to cloud schema auditor and produce prioritized, actionable findings. |
| [`cloud-ticket-auditor`](./skills/cloud-ticket-auditor) | Vendor-neutral skill to cloud ticket auditor and produce prioritized, actionable findings. |
| [`cloud-usage-analyzer`](./skills/cloud-usage-analyzer) | Vendor-neutral skill to cloud usage analyzer and produce prioritized, actionable findings. |
| [`cloud-webhook-analyzer`](./skills/cloud-webhook-analyzer) | Vendor-neutral skill to cloud webhook analyzer and produce prioritized, actionable findings. |
| [`competitive-win-loss-analyzer`](./skills/competitive-win-loss-analyzer) | Vendor-neutral skill to analyze win-loss notes and extract recurring competitive themes. |
| [`compliance-evidence-collector`](./skills/compliance-evidence-collector) | Vendor-neutral skill to map controls to evidence artifacts and flag audit readiness gaps. |
| [`config-drift-detector`](./skills/config-drift-detector) | Vendor-neutral skill to detect configuration drift across environments and suggest normalization actions. |
| [`content-freshness-auditor`](./skills/content-freshness-auditor) | Vendor-neutral skill to flag stale knowledge-base content based on traffic and last update age. |
| [`contract-clause-risk-scanner`](./skills/contract-clause-risk-scanner) | Vendor-neutral skill to scan contract clauses for high-risk indemnity, liability, and termination terms. |
| [`conversion-funnel-anomaly-detector`](./skills/conversion-funnel-anomaly-detector) | Vendor-neutral skill to detect funnel conversion anomalies and attribute likely stage-level causes. |
| [`cost-anomaly-explainer`](./skills/cost-anomaly-explainer) | Vendor-neutral skill to explain cloud cost anomalies by service, tag, and recent infrastructure changes. |
| [`crm-opportunity-summarizer`](./skills/crm-opportunity-summarizer) | Use when a sales rep or RevOps lead needs a concise opportunity summary from Salesforce or HubSpot — pulling stage, amount, contacts, recent activity, and risks, then producing a deal brief and recommended next-best-action. |
| [`csv-pii-redactor`](./skills/csv-pii-redactor) | Vendor-neutral skill to detect and redact common PII in CSV files and produce a redaction report. |
| [`csv-pii-scanner`](./skills/csv-pii-scanner) | Vendor-neutral skill to scan CSV exports for likely PII columns and risky values, producing a remediation-focused report. |
| [`customer-churn-risk-ranker`](./skills/customer-churn-risk-ranker) | Vendor-neutral skill to score customer churn risk from account signals and produce prioritized retention actions. |
| [`customer-effort-score-analyzer`](./skills/customer-effort-score-analyzer) | Vendor-neutral skill to analyze CES survey text and identify high-effort workflow friction. |
| [`customer-health-score-explainer`](./skills/customer-health-score-explainer) | Vendor-neutral skill to explain customer health score movement with leading indicator breakdowns. |
| [`customer-interview-analyzer`](./skills/customer-interview-analyzer) | Use when a PM or UX researcher has interview transcripts (text/Notion/Drive) and needs themes, pain points, JTBD, and verbatim quotes synthesized into a research report. |
| [`customer-journey-gap-analyzer`](./skills/customer-journey-gap-analyzer) | Analyze a CSV of funnel stages and drop-offs to identify the biggest customer journey gaps and suggest prioritized experiments (vendor-neutral). |
| [`customer-reference-request-triager`](./skills/customer-reference-request-triager) | Vendor-neutral skill to triage reference requests by account fit, risk, and sales urgency. |
| [`customer-success-playbook-matcher`](./skills/customer-success-playbook-matcher) | Vendor-neutral skill to match accounts to success playbooks using health and lifecycle signals. |
| [`data-access-analyzer`](./skills/data-access-analyzer) | Vendor-neutral skill to data access analyzer and produce prioritized, actionable findings. |
| [`data-alert-auditor`](./skills/data-alert-auditor) | Vendor-neutral skill to data alert auditor and produce prioritized, actionable findings. |
| [`data-backlog-analyzer`](./skills/data-backlog-analyzer) | Vendor-neutral skill to data backlog analyzer and produce prioritized, actionable findings. |
| [`data-budget-analyzer`](./skills/data-budget-analyzer) | Vendor-neutral skill to data budget analyzer and produce prioritized, actionable findings. |
| [`data-catalog-coverage-auditor`](./skills/data-catalog-coverage-auditor) | Vendor-neutral skill to audit data catalog coverage for critical tables and ownership gaps. |
| [`data-consent-analyzer`](./skills/data-consent-analyzer) | Vendor-neutral skill to data consent analyzer and produce prioritized, actionable findings. |
| [`data-contract-auditor`](./skills/data-contract-auditor) | Vendor-neutral skill to data contract auditor and produce prioritized, actionable findings. |
| [`data-contract-enforcer`](./skills/data-contract-enforcer) | Use to validate dbt models or warehouse tables against a data contract YAML. |
| [`data-contract-validator`](./skills/data-contract-validator) | Vendor-neutral skill to validate JSON records against a lightweight data contract (schema + rules) and produce a validation report. |
| [`data-cost-auditor`](./skills/data-cost-auditor) | Vendor-neutral skill to data cost auditor and produce prioritized, actionable findings. |
| [`data-dashboard-analyzer`](./skills/data-dashboard-analyzer) | Vendor-neutral skill to data dashboard analyzer and produce prioritized, actionable findings. |
| [`data-entitlement-auditor`](./skills/data-entitlement-auditor) | Vendor-neutral skill to data entitlement auditor and produce prioritized, actionable findings. |
| [`data-experiment-analyzer`](./skills/data-experiment-analyzer) | Vendor-neutral skill to data experiment analyzer and produce prioritized, actionable findings. |
| [`data-forecast-analyzer`](./skills/data-forecast-analyzer) | Vendor-neutral skill to data forecast analyzer and produce prioritized, actionable findings. |
| [`data-funnel-auditor`](./skills/data-funnel-auditor) | Vendor-neutral skill to data funnel auditor and produce prioritized, actionable findings. |
| [`data-incident-auditor`](./skills/data-incident-auditor) | Vendor-neutral skill to data incident auditor and produce prioritized, actionable findings. |
| [`data-latency-auditor`](./skills/data-latency-auditor) | Vendor-neutral skill to data latency auditor and produce prioritized, actionable findings. |
| [`data-lineage-breakage-detector`](./skills/data-lineage-breakage-detector) | Vendor-neutral skill to detect lineage breakages after schema or pipeline changes. |
| [`data-migration-analyzer`](./skills/data-migration-analyzer) | Vendor-neutral skill to data migration analyzer and produce prioritized, actionable findings. |
| [`data-pipeline-freshness-auditor`](./skills/data-pipeline-freshness-auditor) | Vendor-neutral skill to audit warehouse table freshness and rank downstream impact of delays. |
| [`data-policy-auditor`](./skills/data-policy-auditor) | Vendor-neutral skill to data policy auditor and produce prioritized, actionable findings. |
| [`data-quality-sla-monitor`](./skills/data-quality-sla-monitor) | Vendor-neutral skill to monitor data quality SLAs and produce remediation priorities for analytics teams. |
| [`data-quota-auditor`](./skills/data-quota-auditor) | Vendor-neutral skill to data quota auditor and produce prioritized, actionable findings. |
| [`data-retention-enforcement-planner`](./skills/data-retention-enforcement-planner) | Vendor-neutral skill to plan retention enforcement jobs with legal hold and deletion safeguards. |
| [`data-retention-policy-checker`](./skills/data-retention-policy-checker) | Vendor-neutral skill to check a data retention schedule for completeness and risk (coverage, deletion handling, legal holds) and produce a structured findings report. |
| [`data-schema-auditor`](./skills/data-schema-auditor) | Vendor-neutral skill to data schema auditor and produce prioritized, actionable findings. |
| [`data-ticket-auditor`](./skills/data-ticket-auditor) | Vendor-neutral skill to data ticket auditor and produce prioritized, actionable findings. |
| [`data-usage-analyzer`](./skills/data-usage-analyzer) | Vendor-neutral skill to data usage analyzer and produce prioritized, actionable findings. |
| [`data-webhook-analyzer`](./skills/data-webhook-analyzer) | Vendor-neutral skill to data webhook analyzer and produce prioritized, actionable findings. |
| [`dead-letter-queue-triager`](./skills/dead-letter-queue-triager) | Vendor-neutral skill to triage dead-letter queue messages by failure pattern and replay safety. |
| [`dependency-upgrade-risk-ranker`](./skills/dependency-upgrade-risk-ranker) | Vendor-neutral skill to rank dependency upgrades by breakage likelihood and security urgency. |
| [`dependency-vuln-triager`](./skills/dependency-vuln-triager) | Use to triage dependency vulnerability scanner output (npm audit, pip-audit, OSV, GitHub advisories) and produce a ranked, deduplicated action list. |
| [`deployment-freeze-advisor`](./skills/deployment-freeze-advisor) | Vendor-neutral skill to recommend deployment freeze windows from incident load and release risk signals. |
| [`devops-dora-metric-explainer`](./skills/devops-dora-metric-explainer) | Vendor-neutral skill to explain DORA metric movement with release and incident context. |
| [`discount-margin-impact-simulator`](./skills/discount-margin-impact-simulator) | Vendor-neutral skill to simulate discount scenarios and estimate margin and close-rate tradeoffs. |
| [`docs-freshness-linter`](./skills/docs-freshness-linter) | Vendor-neutral skill to flag outdated documentation based on code churn and broken references. |
| [`docx-style-auditor`](./skills/docx-style-auditor) | Audits .docx documents for vendor-neutral style consistency issues (headings, spacing) and outputs an actionable report. |
| [`email-deliverability-health-checker`](./skills/email-deliverability-health-checker) | Vendor-neutral skill to check deliverability health from bounce, spam, and engagement signals. |
| [`entitlement-drift-detector`](./skills/entitlement-drift-detector) | Vendor-neutral skill to detect entitlement mismatches between billing, product, and access systems. |
| [`error-budget-policy-linter`](./skills/error-budget-policy-linter) | Vendor-neutral skill to lint SLO and error budget policies for ambiguity and enforcement gaps. |
| [`etl-lineage-explainer`](./skills/etl-lineage-explainer) | Vendor-neutral skill for extracting and summarizing table-level lineage from SQL-based ETL jobs. |
| [`etl-retry-backoff-simulator`](./skills/etl-retry-backoff-simulator) | Simulate retry and exponential backoff strategies against a failure-rate model to estimate expected runtime and cost (vendor-neutral). |
| [`experiment-guardrail-linter`](./skills/experiment-guardrail-linter) | Vendor-neutral skill to lint experiment designs for missing guardrails and underpowered metrics. |
| [`experiment-metric-audit`](./skills/experiment-metric-audit) | Vendor-neutral skill for auditing experiment metrics definitions for common analytics pitfalls and inconsistencies. |
| [`experiment-sample-ratio-mismatch-checker`](./skills/experiment-sample-ratio-mismatch-checker) | Vendor-neutral skill to check A/B tests for sample ratio mismatch and assign validity risk. |
| [`feature-adoption-funnel-builder`](./skills/feature-adoption-funnel-builder) | Builds vendor-neutral feature adoption funnels from event logs to quantify conversion, drop-off, and time-to-adopt. |
| [`feature-flag-cleanup-planner`](./skills/feature-flag-cleanup-planner) | Vendor-neutral skill to prioritize feature flags for cleanup using simple heuristics and produce a deprecation plan. |
| [`feature-flag-risk-assessor`](./skills/feature-flag-risk-assessor) | Vendor-neutral skill to assess risk in feature-flag configurations (stale flags, kill-switch coverage, conflicting rules) and produce actionable recommendations. |
| [`feature-flag-rollout-planner`](./skills/feature-flag-rollout-planner) | Vendor-neutral skill to generate a staged feature-flag rollout plan (phases, metrics, guardrails, rollback criteria) from feature context and risk inputs. |
| [`feature-request-deduplicator`](./skills/feature-request-deduplicator) | Vendor-neutral skill to cluster duplicate feature requests and summarize merged customer demand. |
| [`feature-usage-adoption-scorer`](./skills/feature-usage-adoption-scorer) | Vendor-neutral skill to score feature adoption depth across cohorts and recommend enablement actions. |
| [`finance-access-analyzer`](./skills/finance-access-analyzer) | Vendor-neutral skill to finance access analyzer and produce prioritized, actionable findings. |
| [`finance-alert-auditor`](./skills/finance-alert-auditor) | Vendor-neutral skill to finance alert auditor and produce prioritized, actionable findings. |
| [`finance-backlog-analyzer`](./skills/finance-backlog-analyzer) | Vendor-neutral skill to finance backlog analyzer and produce prioritized, actionable findings. |
| [`finance-budget-analyzer`](./skills/finance-budget-analyzer) | Vendor-neutral skill to finance budget analyzer and produce prioritized, actionable findings. |
| [`finance-cohort-auditor`](./skills/finance-cohort-auditor) | Vendor-neutral skill to finance cohort auditor and produce prioritized, actionable findings. |
| [`finance-consent-analyzer`](./skills/finance-consent-analyzer) | Vendor-neutral skill to finance consent analyzer and produce prioritized, actionable findings. |
| [`finance-contract-auditor`](./skills/finance-contract-auditor) | Vendor-neutral skill to finance contract auditor and produce prioritized, actionable findings. |
| [`finance-cost-auditor`](./skills/finance-cost-auditor) | Vendor-neutral skill to finance cost auditor and produce prioritized, actionable findings. |
| [`finance-dashboard-analyzer`](./skills/finance-dashboard-analyzer) | Vendor-neutral skill to finance dashboard analyzer and produce prioritized, actionable findings. |
| [`finance-entitlement-auditor`](./skills/finance-entitlement-auditor) | Vendor-neutral skill to finance entitlement auditor and produce prioritized, actionable findings. |
| [`finance-experiment-analyzer`](./skills/finance-experiment-analyzer) | Vendor-neutral skill to finance experiment analyzer and produce prioritized, actionable findings. |
| [`finance-forecast-analyzer`](./skills/finance-forecast-analyzer) | Vendor-neutral skill to finance forecast analyzer and produce prioritized, actionable findings. |
| [`finance-funnel-auditor`](./skills/finance-funnel-auditor) | Vendor-neutral skill to finance funnel auditor and produce prioritized, actionable findings. |
| [`finance-incident-auditor`](./skills/finance-incident-auditor) | Vendor-neutral skill to finance incident auditor and produce prioritized, actionable findings. |
| [`finance-latency-auditor`](./skills/finance-latency-auditor) | Vendor-neutral skill to finance latency auditor and produce prioritized, actionable findings. |
| [`finance-migration-analyzer`](./skills/finance-migration-analyzer) | Vendor-neutral skill to finance migration analyzer and produce prioritized, actionable findings. |
| [`finance-policy-auditor`](./skills/finance-policy-auditor) | Vendor-neutral skill to finance policy auditor and produce prioritized, actionable findings. |
| [`finance-quota-auditor`](./skills/finance-quota-auditor) | Vendor-neutral skill to finance quota auditor and produce prioritized, actionable findings. |
| [`finance-schema-auditor`](./skills/finance-schema-auditor) | Vendor-neutral skill to finance schema auditor and produce prioritized, actionable findings. |
| [`finance-ticket-auditor`](./skills/finance-ticket-auditor) | Vendor-neutral skill to finance ticket auditor and produce prioritized, actionable findings. |
| [`finance-usage-analyzer`](./skills/finance-usage-analyzer) | Vendor-neutral skill to finance usage analyzer and produce prioritized, actionable findings. |
| [`finance-webhook-analyzer`](./skills/finance-webhook-analyzer) | Vendor-neutral skill to finance webhook analyzer and produce prioritized, actionable findings. |
| [`finops-chargeback-reporter`](./skills/finops-chargeback-reporter) | Vendor-neutral skill to produce chargeback reports with tag coverage and allocation confidence notes. |
| [`forecast-assumption-drift-checker`](./skills/forecast-assumption-drift-checker) | Vendor-neutral skill to compare forecast assumptions over time and flag high-impact drift. |
| [`fraud-signal-prioritizer`](./skills/fraud-signal-prioritizer) | Vendor-neutral skill to prioritize fraud signals by confidence, exposure, and investigation cost. |
| [`governance-policy-gap-finder`](./skills/governance-policy-gap-finder) | Vendor-neutral skill to find governance policy gaps against current system ownership and controls. |
| [`growth-access-analyzer`](./skills/growth-access-analyzer) | Vendor-neutral skill to growth access analyzer and produce prioritized, actionable findings. |
| [`growth-alert-auditor`](./skills/growth-alert-auditor) | Vendor-neutral skill to growth alert auditor and produce prioritized, actionable findings. |
| [`growth-backlog-analyzer`](./skills/growth-backlog-analyzer) | Vendor-neutral skill to growth backlog analyzer and produce prioritized, actionable findings. |
| [`growth-budget-analyzer`](./skills/growth-budget-analyzer) | Vendor-neutral skill to growth budget analyzer and produce prioritized, actionable findings. |
| [`growth-consent-analyzer`](./skills/growth-consent-analyzer) | Vendor-neutral skill to growth consent analyzer and produce prioritized, actionable findings. |
| [`growth-contract-auditor`](./skills/growth-contract-auditor) | Vendor-neutral skill to growth contract auditor and produce prioritized, actionable findings. |
| [`growth-cost-auditor`](./skills/growth-cost-auditor) | Vendor-neutral skill to growth cost auditor and produce prioritized, actionable findings. |
| [`growth-dashboard-analyzer`](./skills/growth-dashboard-analyzer) | Vendor-neutral skill to growth dashboard analyzer and produce prioritized, actionable findings. |
| [`growth-entitlement-auditor`](./skills/growth-entitlement-auditor) | Vendor-neutral skill to growth entitlement auditor and produce prioritized, actionable findings. |
| [`growth-experiment-analyzer`](./skills/growth-experiment-analyzer) | Vendor-neutral skill to growth experiment analyzer and produce prioritized, actionable findings. |
| [`growth-experiment-planner`](./skills/growth-experiment-planner) | Use when planning A/B tests in LaunchDarkly, Optimizely, or similar platforms. |
| [`growth-forecast-analyzer`](./skills/growth-forecast-analyzer) | Vendor-neutral skill to growth forecast analyzer and produce prioritized, actionable findings. |
| [`growth-funnel-auditor`](./skills/growth-funnel-auditor) | Vendor-neutral skill to growth funnel auditor and produce prioritized, actionable findings. |
| [`growth-incident-auditor`](./skills/growth-incident-auditor) | Vendor-neutral skill to growth incident auditor and produce prioritized, actionable findings. |
| [`growth-latency-auditor`](./skills/growth-latency-auditor) | Vendor-neutral skill to growth latency auditor and produce prioritized, actionable findings. |
| [`growth-migration-analyzer`](./skills/growth-migration-analyzer) | Vendor-neutral skill to growth migration analyzer and produce prioritized, actionable findings. |
| [`growth-policy-auditor`](./skills/growth-policy-auditor) | Vendor-neutral skill to growth policy auditor and produce prioritized, actionable findings. |
| [`growth-quota-auditor`](./skills/growth-quota-auditor) | Vendor-neutral skill to growth quota auditor and produce prioritized, actionable findings. |
| [`growth-schema-auditor`](./skills/growth-schema-auditor) | Vendor-neutral skill to growth schema auditor and produce prioritized, actionable findings. |
| [`growth-ticket-auditor`](./skills/growth-ticket-auditor) | Vendor-neutral skill to growth ticket auditor and produce prioritized, actionable findings. |
| [`growth-usage-analyzer`](./skills/growth-usage-analyzer) | Vendor-neutral skill to growth usage analyzer and produce prioritized, actionable findings. |
| [`growth-webhook-analyzer`](./skills/growth-webhook-analyzer) | Vendor-neutral skill to growth webhook analyzer and produce prioritized, actionable findings. |
| [`http-api-smoke-tester`](./skills/http-api-smoke-tester) | Run a vendor-neutral HTTP API smoke test plan (requests + assertions) and emit a compact pass/fail report. |
| [`identity-access-analyzer`](./skills/identity-access-analyzer) | Vendor-neutral skill to identity access analyzer and produce prioritized, actionable findings. |
| [`identity-alert-auditor`](./skills/identity-alert-auditor) | Vendor-neutral skill to identity alert auditor and produce prioritized, actionable findings. |
| [`identity-backlog-analyzer`](./skills/identity-backlog-analyzer) | Vendor-neutral skill to identity backlog analyzer and produce prioritized, actionable findings. |
| [`identity-budget-analyzer`](./skills/identity-budget-analyzer) | Vendor-neutral skill to identity budget analyzer and produce prioritized, actionable findings. |
| [`identity-consent-analyzer`](./skills/identity-consent-analyzer) | Vendor-neutral skill to identity consent analyzer and produce prioritized, actionable findings. |
| [`identity-contract-auditor`](./skills/identity-contract-auditor) | Vendor-neutral skill to identity contract auditor and produce prioritized, actionable findings. |
| [`identity-cost-auditor`](./skills/identity-cost-auditor) | Vendor-neutral skill to identity cost auditor and produce prioritized, actionable findings. |
| [`identity-dashboard-analyzer`](./skills/identity-dashboard-analyzer) | Vendor-neutral skill to identity dashboard analyzer and produce prioritized, actionable findings. |
| [`identity-entitlement-auditor`](./skills/identity-entitlement-auditor) | Vendor-neutral skill to identity entitlement auditor and produce prioritized, actionable findings. |
| [`identity-experiment-analyzer`](./skills/identity-experiment-analyzer) | Vendor-neutral skill to identity experiment analyzer and produce prioritized, actionable findings. |
| [`identity-forecast-analyzer`](./skills/identity-forecast-analyzer) | Vendor-neutral skill to identity forecast analyzer and produce prioritized, actionable findings. |
| [`identity-funnel-auditor`](./skills/identity-funnel-auditor) | Vendor-neutral skill to identity funnel auditor and produce prioritized, actionable findings. |
| [`identity-incident-auditor`](./skills/identity-incident-auditor) | Vendor-neutral skill to identity incident auditor and produce prioritized, actionable findings. |
| [`identity-latency-auditor`](./skills/identity-latency-auditor) | Vendor-neutral skill to identity latency auditor and produce prioritized, actionable findings. |
| [`identity-migration-analyzer`](./skills/identity-migration-analyzer) | Vendor-neutral skill to identity migration analyzer and produce prioritized, actionable findings. |
| [`identity-policy-auditor`](./skills/identity-policy-auditor) | Vendor-neutral skill to identity policy auditor and produce prioritized, actionable findings. |
| [`identity-provisioning-auditor`](./skills/identity-provisioning-auditor) | Vendor-neutral skill to audit identity provisioning workflows for timing, scope, and policy violations. |
| [`identity-quota-auditor`](./skills/identity-quota-auditor) | Vendor-neutral skill to identity quota auditor and produce prioritized, actionable findings. |
| [`identity-schema-auditor`](./skills/identity-schema-auditor) | Vendor-neutral skill to identity schema auditor and produce prioritized, actionable findings. |
| [`identity-ticket-auditor`](./skills/identity-ticket-auditor) | Vendor-neutral skill to identity ticket auditor and produce prioritized, actionable findings. |
| [`identity-usage-analyzer`](./skills/identity-usage-analyzer) | Vendor-neutral skill to identity usage analyzer and produce prioritized, actionable findings. |
| [`identity-webhook-analyzer`](./skills/identity-webhook-analyzer) | Vendor-neutral skill to identity webhook analyzer and produce prioritized, actionable findings. |
| [`incident-action-item-tracker`](./skills/incident-action-item-tracker) | Vendor-neutral skill to track post-incident action items and flag overdue remediations. |
| [`incident-comms-clarity-linter`](./skills/incident-comms-clarity-linter) | Vendor-neutral skill to lint incident communications for clarity, completeness, and stakeholder alignment. |
| [`incident-postmortem-builder`](./skills/incident-postmortem-builder) | Use after a production incident to build a blameless postmortem. |
| [`incident-postmortem-drafter`](./skills/incident-postmortem-drafter) | Vendor-neutral skill to draft a blameless incident postmortem from structured incident inputs (timeline, impact, contributing factors) and produce an actionable report. |
| [`incident-postmortem-qa-checklist`](./skills/incident-postmortem-qa-checklist) | Vendor-neutral skill to turn an incident timeline into a postmortem QA checklist and identify missing or weak evidence. |
| [`incident-severity-calibrator`](./skills/incident-severity-calibrator) | Vendor-neutral skill to calibrate incident severity from impact scope, duration, and customer tier. |
| [`incident-timeline-builder`](./skills/incident-timeline-builder) | Vendor-neutral skill to turn semi-structured incident logs into a normalized chronological timeline with clusters and gaps. |
| [`incident-timeline-normalizer`](./skills/incident-timeline-normalizer) | Vendor-neutral skill to normalize incident event logs into an ordered timeline and compute phase durations. |
| [`infra-access-analyzer`](./skills/infra-access-analyzer) | Vendor-neutral skill to infra access analyzer and produce prioritized, actionable findings. |
| [`infra-alert-auditor`](./skills/infra-alert-auditor) | Vendor-neutral skill to infra alert auditor and produce prioritized, actionable findings. |
| [`infra-backlog-analyzer`](./skills/infra-backlog-analyzer) | Vendor-neutral skill to infra backlog analyzer and produce prioritized, actionable findings. |
| [`infra-budget-analyzer`](./skills/infra-budget-analyzer) | Vendor-neutral skill to infra budget analyzer and produce prioritized, actionable findings. |
| [`infra-cohort-auditor`](./skills/infra-cohort-auditor) | Vendor-neutral skill to infra cohort auditor and produce prioritized, actionable findings. |
| [`infra-consent-analyzer`](./skills/infra-consent-analyzer) | Vendor-neutral skill to infra consent analyzer and produce prioritized, actionable findings. |
| [`infra-contract-auditor`](./skills/infra-contract-auditor) | Vendor-neutral skill to infra contract auditor and produce prioritized, actionable findings. |
| [`infra-cost-auditor`](./skills/infra-cost-auditor) | Vendor-neutral skill to infra cost auditor and produce prioritized, actionable findings. |
| [`infra-cost-tag-policy-enforcer`](./skills/infra-cost-tag-policy-enforcer) | Vendor-neutral skill to enforce cost-tag policies and list noncompliant resources by owner. |
| [`infra-dashboard-analyzer`](./skills/infra-dashboard-analyzer) | Vendor-neutral skill to infra dashboard analyzer and produce prioritized, actionable findings. |
| [`infra-entitlement-auditor`](./skills/infra-entitlement-auditor) | Vendor-neutral skill to infra entitlement auditor and produce prioritized, actionable findings. |
| [`infra-experiment-analyzer`](./skills/infra-experiment-analyzer) | Vendor-neutral skill to infra experiment analyzer and produce prioritized, actionable findings. |
| [`infra-forecast-analyzer`](./skills/infra-forecast-analyzer) | Vendor-neutral skill to infra forecast analyzer and produce prioritized, actionable findings. |
| [`infra-funnel-auditor`](./skills/infra-funnel-auditor) | Vendor-neutral skill to infra funnel auditor and produce prioritized, actionable findings. |
| [`infra-incident-auditor`](./skills/infra-incident-auditor) | Vendor-neutral skill to infra incident auditor and produce prioritized, actionable findings. |
| [`infra-latency-auditor`](./skills/infra-latency-auditor) | Vendor-neutral skill to infra latency auditor and produce prioritized, actionable findings. |
| [`infra-migration-analyzer`](./skills/infra-migration-analyzer) | Vendor-neutral skill to infra migration analyzer and produce prioritized, actionable findings. |
| [`infra-policy-auditor`](./skills/infra-policy-auditor) | Vendor-neutral skill to infra policy auditor and produce prioritized, actionable findings. |
| [`infra-quota-auditor`](./skills/infra-quota-auditor) | Vendor-neutral skill to infra quota auditor and produce prioritized, actionable findings. |
| [`infra-schema-auditor`](./skills/infra-schema-auditor) | Vendor-neutral skill to infra schema auditor and produce prioritized, actionable findings. |
| [`infra-ticket-auditor`](./skills/infra-ticket-auditor) | Vendor-neutral skill to infra ticket auditor and produce prioritized, actionable findings. |
| [`infra-usage-analyzer`](./skills/infra-usage-analyzer) | Vendor-neutral skill to infra usage analyzer and produce prioritized, actionable findings. |
| [`infra-webhook-analyzer`](./skills/infra-webhook-analyzer) | Vendor-neutral skill to infra webhook analyzer and produce prioritized, actionable findings. |
| [`integration-test-gap-analyzer`](./skills/integration-test-gap-analyzer) | Vendor-neutral skill to find integration paths lacking automated tests after recent service changes. |
| [`inventory-staleness-auditor`](./skills/inventory-staleness-auditor) | Vendor-neutral skill to detect stale service inventory records and recommend ownership updates. |
| [`invoice-anomaly-detector`](./skills/invoice-anomaly-detector) | Vendor-neutral skill to flag billing anomalies in vendor invoices and produce reconciliation actions. |
| [`json-schema-drift-detector`](./skills/json-schema-drift-detector) | Detects vendor-neutral JSON Schema drift between two versions and produces an actionable change report. |
| [`knowledge-base-gap-mapper`](./skills/knowledge-base-gap-mapper) | Vendor-neutral skill to map support themes to missing knowledge-base articles. |
| [`kpi-anomaly-triage`](./skills/kpi-anomaly-triage) | Vendor-neutral skill to analyze KPI time-series data, detect anomalies, and generate a triage summary with likely drivers. |
| [`kpi-definition-consistency-checker`](./skills/kpi-definition-consistency-checker) | Vendor-neutral skill to check a KPI dictionary for conflicting definitions, grain mismatches, and missing ownership. |
| [`lead-scoring-drift-detector`](./skills/lead-scoring-drift-detector) | Vendor-neutral skill to detect lead-scoring drift and recommend recalibration windows. |
| [`license-usage-optimizer`](./skills/license-usage-optimizer) | Vendor-neutral skill to find underused software licenses and recommend seat right-sizing actions. |
| [`log-redaction-auditor`](./skills/log-redaction-auditor) | Vendor-neutral skill to audit application logs for potential sensitive-data leakage and redaction coverage. |
| [`log-volume-cost-optimizer`](./skills/log-volume-cost-optimizer) | Vendor-neutral skill to identify high-cost log sources and recommend retention or sampling changes. |
| [`marketing-attribution-sanity-checker`](./skills/marketing-attribution-sanity-checker) | Vendor-neutral skill to audit marketing attribution models for double counting and channel bias. |
| [`marketplace-listing-quality-auditor`](./skills/marketplace-listing-quality-auditor) | Vendor-neutral skill to audit marketplace listing quality for completeness and conversion blockers. |
| [`meeting-action-item-extractor`](./skills/meeting-action-item-extractor) | Vendor-neutral skill to extract action items (task, owner, due date) from a meeting transcript into structured JSON. |
| [`meeting-action-items-extractor`](./skills/meeting-action-items-extractor) | Vendor-neutral skill to extract decisions, action items, and owners from meeting transcripts and output an actionable task list. |
| [`meeting-decision-log-extractor`](./skills/meeting-decision-log-extractor) | Vendor-neutral skill to extract decisions and action items from a meeting transcript and produce a decision log plus an action register. |
| [`meeting-notes-distiller`](./skills/meeting-notes-distiller) | Use when given a meeting transcript or raw notes to produce a structured summary — decisions made, action items (with owner + due date), risks/blockers, open questions, and a follow-up email draft. |
| [`mobile-access-analyzer`](./skills/mobile-access-analyzer) | Vendor-neutral skill to mobile access analyzer and produce prioritized, actionable findings. |
| [`mobile-alert-auditor`](./skills/mobile-alert-auditor) | Vendor-neutral skill to mobile alert auditor and produce prioritized, actionable findings. |
| [`mobile-backlog-analyzer`](./skills/mobile-backlog-analyzer) | Vendor-neutral skill to mobile backlog analyzer and produce prioritized, actionable findings. |
| [`mobile-budget-analyzer`](./skills/mobile-budget-analyzer) | Vendor-neutral skill to mobile budget analyzer and produce prioritized, actionable findings. |
| [`mobile-consent-analyzer`](./skills/mobile-consent-analyzer) | Vendor-neutral skill to mobile consent analyzer and produce prioritized, actionable findings. |
| [`mobile-contract-auditor`](./skills/mobile-contract-auditor) | Vendor-neutral skill to mobile contract auditor and produce prioritized, actionable findings. |
| [`mobile-cost-auditor`](./skills/mobile-cost-auditor) | Vendor-neutral skill to mobile cost auditor and produce prioritized, actionable findings. |
| [`mobile-crash-triage-assistant`](./skills/mobile-crash-triage-assistant) | Vendor-neutral skill to triage mobile crash clusters by release, device, and customer impact. |
| [`mobile-dashboard-analyzer`](./skills/mobile-dashboard-analyzer) | Vendor-neutral skill to mobile dashboard analyzer and produce prioritized, actionable findings. |
| [`mobile-dependency-analyzer`](./skills/mobile-dependency-analyzer) | Vendor-neutral skill to mobile dependency analyzer and produce prioritized, actionable findings. |
| [`mobile-entitlement-auditor`](./skills/mobile-entitlement-auditor) | Vendor-neutral skill to mobile entitlement auditor and produce prioritized, actionable findings. |
| [`mobile-experiment-analyzer`](./skills/mobile-experiment-analyzer) | Vendor-neutral skill to mobile experiment analyzer and produce prioritized, actionable findings. |
| [`mobile-forecast-analyzer`](./skills/mobile-forecast-analyzer) | Vendor-neutral skill to mobile forecast analyzer and produce prioritized, actionable findings. |
| [`mobile-funnel-auditor`](./skills/mobile-funnel-auditor) | Vendor-neutral skill to mobile funnel auditor and produce prioritized, actionable findings. |
| [`mobile-incident-auditor`](./skills/mobile-incident-auditor) | Vendor-neutral skill to mobile incident auditor and produce prioritized, actionable findings. |
| [`mobile-latency-auditor`](./skills/mobile-latency-auditor) | Vendor-neutral skill to mobile latency auditor and produce prioritized, actionable findings. |
| [`mobile-migration-analyzer`](./skills/mobile-migration-analyzer) | Vendor-neutral skill to mobile migration analyzer and produce prioritized, actionable findings. |
| [`mobile-policy-auditor`](./skills/mobile-policy-auditor) | Vendor-neutral skill to mobile policy auditor and produce prioritized, actionable findings. |
| [`mobile-quota-auditor`](./skills/mobile-quota-auditor) | Vendor-neutral skill to mobile quota auditor and produce prioritized, actionable findings. |
| [`mobile-schema-auditor`](./skills/mobile-schema-auditor) | Vendor-neutral skill to mobile schema auditor and produce prioritized, actionable findings. |
| [`mobile-ticket-auditor`](./skills/mobile-ticket-auditor) | Vendor-neutral skill to mobile ticket auditor and produce prioritized, actionable findings. |
| [`mobile-usage-analyzer`](./skills/mobile-usage-analyzer) | Vendor-neutral skill to mobile usage analyzer and produce prioritized, actionable findings. |
| [`mobile-webhook-analyzer`](./skills/mobile-webhook-analyzer) | Vendor-neutral skill to mobile webhook analyzer and produce prioritized, actionable findings. |
| [`model-eval-suite-coverage-checker`](./skills/model-eval-suite-coverage-checker) | Vendor-neutral skill to check LLM eval suite coverage for critical prompts and failure modes. |
| [`multi-tenant-noise-isolator`](./skills/multi-tenant-noise-isolator) | Vendor-neutral skill to isolate noisy-neighbor incidents across tenants using usage and latency signals. |
| [`nps-verbatim-theme-extractor`](./skills/nps-verbatim-theme-extractor) | Vendor-neutral skill to extract themes and sentiment drivers from NPS verbatim responses. |
| [`observability-slo-mapping-auditor`](./skills/observability-slo-mapping-auditor) | Vendor-neutral skill to audit whether critical services map to clear SLOs and alert routes. |
| [`onboarding-checklist-optimizer`](./skills/onboarding-checklist-optimizer) | Vendor-neutral skill to optimize onboarding checklists based on drop-off and time-to-value data. |
| [`onboarding-dropoff-explainer`](./skills/onboarding-dropoff-explainer) | Vendor-neutral skill to analyze onboarding funnel dropoff and propose prioritized interventions. |
| [`oncall-handoff-summarizer`](./skills/oncall-handoff-summarizer) | Vendor-neutral skill to summarize on-call handoffs with open incidents, risks, and follow-up tasks. |
| [`oncall-runbook-executor`](./skills/oncall-runbook-executor) | Use during an incident or routine on-call task to execute a YAML-defined runbook step by step. |
| [`ops-access-analyzer`](./skills/ops-access-analyzer) | Vendor-neutral skill to ops access analyzer and produce prioritized, actionable findings. |
| [`ops-alert-auditor`](./skills/ops-alert-auditor) | Vendor-neutral skill to ops alert auditor and produce prioritized, actionable findings. |
| [`ops-backlog-analyzer`](./skills/ops-backlog-analyzer) | Vendor-neutral skill to ops backlog analyzer and produce prioritized, actionable findings. |
| [`ops-budget-analyzer`](./skills/ops-budget-analyzer) | Vendor-neutral skill to ops budget analyzer and produce prioritized, actionable findings. |
| [`ops-consent-analyzer`](./skills/ops-consent-analyzer) | Vendor-neutral skill to ops consent analyzer and produce prioritized, actionable findings. |
| [`ops-contract-auditor`](./skills/ops-contract-auditor) | Vendor-neutral skill to ops contract auditor and produce prioritized, actionable findings. |
| [`ops-cost-auditor`](./skills/ops-cost-auditor) | Vendor-neutral skill to ops cost auditor and produce prioritized, actionable findings. |
| [`ops-dashboard-analyzer`](./skills/ops-dashboard-analyzer) | Vendor-neutral skill to ops dashboard analyzer and produce prioritized, actionable findings. |
| [`ops-entitlement-auditor`](./skills/ops-entitlement-auditor) | Vendor-neutral skill to ops entitlement auditor and produce prioritized, actionable findings. |
| [`ops-experiment-analyzer`](./skills/ops-experiment-analyzer) | Vendor-neutral skill to ops experiment analyzer and produce prioritized, actionable findings. |
| [`ops-forecast-analyzer`](./skills/ops-forecast-analyzer) | Vendor-neutral skill to ops forecast analyzer and produce prioritized, actionable findings. |
| [`ops-funnel-auditor`](./skills/ops-funnel-auditor) | Vendor-neutral skill to ops funnel auditor and produce prioritized, actionable findings. |
| [`ops-incident-auditor`](./skills/ops-incident-auditor) | Vendor-neutral skill to ops incident auditor and produce prioritized, actionable findings. |
| [`ops-latency-auditor`](./skills/ops-latency-auditor) | Vendor-neutral skill to ops latency auditor and produce prioritized, actionable findings. |
| [`ops-migration-analyzer`](./skills/ops-migration-analyzer) | Vendor-neutral skill to ops migration analyzer and produce prioritized, actionable findings. |
| [`ops-policy-auditor`](./skills/ops-policy-auditor) | Vendor-neutral skill to ops policy auditor and produce prioritized, actionable findings. |
| [`ops-quota-auditor`](./skills/ops-quota-auditor) | Vendor-neutral skill to ops quota auditor and produce prioritized, actionable findings. |
| [`ops-rca-hypothesis-generator`](./skills/ops-rca-hypothesis-generator) | Generates vendor-neutral root-cause-analysis (RCA) hypotheses from incident symptoms and recent changes, producing a prioritized investigation plan. |
| [`ops-schema-auditor`](./skills/ops-schema-auditor) | Vendor-neutral skill to ops schema auditor and produce prioritized, actionable findings. |
| [`ops-ticket-auditor`](./skills/ops-ticket-auditor) | Vendor-neutral skill to ops ticket auditor and produce prioritized, actionable findings. |
| [`ops-usage-analyzer`](./skills/ops-usage-analyzer) | Vendor-neutral skill to ops usage analyzer and produce prioritized, actionable findings. |
| [`ops-webhook-analyzer`](./skills/ops-webhook-analyzer) | Vendor-neutral skill to ops webhook analyzer and produce prioritized, actionable findings. |
| [`pager-noise-reduction-advisor`](./skills/pager-noise-reduction-advisor) | Vendor-neutral skill to identify noisy alerts and propose paging policy improvements. |
| [`partner-access-analyzer`](./skills/partner-access-analyzer) | Vendor-neutral skill to partner access analyzer and produce prioritized, actionable findings. |
| [`partner-alert-auditor`](./skills/partner-alert-auditor) | Vendor-neutral skill to partner alert auditor and produce prioritized, actionable findings. |
| [`partner-api-health-monitor`](./skills/partner-api-health-monitor) | Vendor-neutral skill to monitor partner API health metrics and surface integration degradation risks. |
| [`partner-backlog-analyzer`](./skills/partner-backlog-analyzer) | Vendor-neutral skill to partner backlog analyzer and produce prioritized, actionable findings. |
| [`partner-budget-analyzer`](./skills/partner-budget-analyzer) | Vendor-neutral skill to partner budget analyzer and produce prioritized, actionable findings. |
| [`partner-consent-analyzer`](./skills/partner-consent-analyzer) | Vendor-neutral skill to partner consent analyzer and produce prioritized, actionable findings. |
| [`partner-contract-auditor`](./skills/partner-contract-auditor) | Vendor-neutral skill to partner contract auditor and produce prioritized, actionable findings. |
| [`partner-cost-auditor`](./skills/partner-cost-auditor) | Vendor-neutral skill to partner cost auditor and produce prioritized, actionable findings. |
| [`partner-dashboard-analyzer`](./skills/partner-dashboard-analyzer) | Vendor-neutral skill to partner dashboard analyzer and produce prioritized, actionable findings. |
| [`partner-dependency-analyzer`](./skills/partner-dependency-analyzer) | Vendor-neutral skill to partner dependency analyzer and produce prioritized, actionable findings. |
| [`partner-entitlement-auditor`](./skills/partner-entitlement-auditor) | Vendor-neutral skill to partner entitlement auditor and produce prioritized, actionable findings. |
| [`partner-experiment-analyzer`](./skills/partner-experiment-analyzer) | Vendor-neutral skill to partner experiment analyzer and produce prioritized, actionable findings. |
| [`partner-forecast-analyzer`](./skills/partner-forecast-analyzer) | Vendor-neutral skill to partner forecast analyzer and produce prioritized, actionable findings. |
| [`partner-funnel-auditor`](./skills/partner-funnel-auditor) | Vendor-neutral skill to partner funnel auditor and produce prioritized, actionable findings. |
| [`partner-incident-auditor`](./skills/partner-incident-auditor) | Vendor-neutral skill to partner incident auditor and produce prioritized, actionable findings. |
| [`partner-latency-auditor`](./skills/partner-latency-auditor) | Vendor-neutral skill to partner latency auditor and produce prioritized, actionable findings. |
| [`partner-migration-analyzer`](./skills/partner-migration-analyzer) | Vendor-neutral skill to partner migration analyzer and produce prioritized, actionable findings. |
| [`partner-policy-auditor`](./skills/partner-policy-auditor) | Vendor-neutral skill to partner policy auditor and produce prioritized, actionable findings. |
| [`partner-quota-auditor`](./skills/partner-quota-auditor) | Vendor-neutral skill to partner quota auditor and produce prioritized, actionable findings. |
| [`partner-schema-auditor`](./skills/partner-schema-auditor) | Vendor-neutral skill to partner schema auditor and produce prioritized, actionable findings. |
| [`partner-ticket-auditor`](./skills/partner-ticket-auditor) | Vendor-neutral skill to partner ticket auditor and produce prioritized, actionable findings. |
| [`partner-usage-analyzer`](./skills/partner-usage-analyzer) | Vendor-neutral skill to partner usage analyzer and produce prioritized, actionable findings. |
| [`partner-webhook-analyzer`](./skills/partner-webhook-analyzer) | Vendor-neutral skill to partner webhook analyzer and produce prioritized, actionable findings. |
| [`payment-failure-recovery-advisor`](./skills/payment-failure-recovery-advisor) | Vendor-neutral skill to recommend payment failure recovery actions by decline code and customer tier. |
| [`permission-creep-detector`](./skills/permission-creep-detector) | Vendor-neutral skill to detect permission creep from unused grants and role expansion patterns. |
| [`pipeline-access-analyzer`](./skills/pipeline-access-analyzer) | Vendor-neutral skill to pipeline access analyzer and produce prioritized, actionable findings. |
| [`pipeline-alert-auditor`](./skills/pipeline-alert-auditor) | Vendor-neutral skill to pipeline alert auditor and produce prioritized, actionable findings. |
| [`pipeline-backlog-analyzer`](./skills/pipeline-backlog-analyzer) | Vendor-neutral skill to pipeline backlog analyzer and produce prioritized, actionable findings. |
| [`pipeline-budget-analyzer`](./skills/pipeline-budget-analyzer) | Vendor-neutral skill to pipeline budget analyzer and produce prioritized, actionable findings. |
| [`pipeline-cohort-auditor`](./skills/pipeline-cohort-auditor) | Vendor-neutral skill to pipeline cohort auditor and produce prioritized, actionable findings. |
| [`pipeline-consent-analyzer`](./skills/pipeline-consent-analyzer) | Vendor-neutral skill to pipeline consent analyzer and produce prioritized, actionable findings. |
| [`pipeline-contract-auditor`](./skills/pipeline-contract-auditor) | Vendor-neutral skill to pipeline contract auditor and produce prioritized, actionable findings. |
| [`pipeline-cost-auditor`](./skills/pipeline-cost-auditor) | Vendor-neutral skill to pipeline cost auditor and produce prioritized, actionable findings. |
| [`pipeline-dashboard-analyzer`](./skills/pipeline-dashboard-analyzer) | Vendor-neutral skill to pipeline dashboard analyzer and produce prioritized, actionable findings. |
| [`pipeline-entitlement-auditor`](./skills/pipeline-entitlement-auditor) | Vendor-neutral skill to pipeline entitlement auditor and produce prioritized, actionable findings. |
| [`pipeline-experiment-analyzer`](./skills/pipeline-experiment-analyzer) | Vendor-neutral skill to pipeline experiment analyzer and produce prioritized, actionable findings. |
| [`pipeline-flake-detector`](./skills/pipeline-flake-detector) | Vendor-neutral skill to detect flaky CI jobs from historical run data and suggest stabilization actions. |
| [`pipeline-forecast-analyzer`](./skills/pipeline-forecast-analyzer) | Vendor-neutral skill to pipeline forecast analyzer and produce prioritized, actionable findings. |
| [`pipeline-funnel-auditor`](./skills/pipeline-funnel-auditor) | Vendor-neutral skill to pipeline funnel auditor and produce prioritized, actionable findings. |
| [`pipeline-incident-auditor`](./skills/pipeline-incident-auditor) | Vendor-neutral skill to pipeline incident auditor and produce prioritized, actionable findings. |
| [`pipeline-latency-auditor`](./skills/pipeline-latency-auditor) | Vendor-neutral skill to pipeline latency auditor and produce prioritized, actionable findings. |
| [`pipeline-migration-analyzer`](./skills/pipeline-migration-analyzer) | Vendor-neutral skill to pipeline migration analyzer and produce prioritized, actionable findings. |
| [`pipeline-policy-auditor`](./skills/pipeline-policy-auditor) | Vendor-neutral skill to pipeline policy auditor and produce prioritized, actionable findings. |
| [`pipeline-quota-auditor`](./skills/pipeline-quota-auditor) | Vendor-neutral skill to pipeline quota auditor and produce prioritized, actionable findings. |
| [`pipeline-schema-auditor`](./skills/pipeline-schema-auditor) | Vendor-neutral skill to pipeline schema auditor and produce prioritized, actionable findings. |
| [`pipeline-stage-velocity-analyzer`](./skills/pipeline-stage-velocity-analyzer) | Vendor-neutral skill to analyze sales pipeline stage velocity and identify bottleneck stages. |
| [`pipeline-ticket-auditor`](./skills/pipeline-ticket-auditor) | Vendor-neutral skill to pipeline ticket auditor and produce prioritized, actionable findings. |
| [`pipeline-usage-analyzer`](./skills/pipeline-usage-analyzer) | Vendor-neutral skill to pipeline usage analyzer and produce prioritized, actionable findings. |
| [`pipeline-webhook-analyzer`](./skills/pipeline-webhook-analyzer) | Vendor-neutral skill to pipeline webhook analyzer and produce prioritized, actionable findings. |
| [`policy-as-code-linter`](./skills/policy-as-code-linter) | Vendor-neutral skill for linting simple policy-as-code rules (YAML) for style, safety, and completeness. |
| [`pr-review-summarizer`](./skills/pr-review-summarizer) | Use when reviewing a code pull request or merge request. |
| [`pricing-experiment-readout-builder`](./skills/pricing-experiment-readout-builder) | Vendor-neutral skill to summarize pricing experiment outcomes with guardrails and rollout recommendations. |
| [`privacy-access-analyzer`](./skills/privacy-access-analyzer) | Vendor-neutral skill to privacy access analyzer and produce prioritized, actionable findings. |
| [`privacy-alert-auditor`](./skills/privacy-alert-auditor) | Vendor-neutral skill to privacy alert auditor and produce prioritized, actionable findings. |
| [`privacy-backlog-analyzer`](./skills/privacy-backlog-analyzer) | Vendor-neutral skill to privacy backlog analyzer and produce prioritized, actionable findings. |
| [`privacy-budget-analyzer`](./skills/privacy-budget-analyzer) | Vendor-neutral skill to privacy budget analyzer and produce prioritized, actionable findings. |
| [`privacy-cohort-auditor`](./skills/privacy-cohort-auditor) | Vendor-neutral skill to privacy cohort auditor and produce prioritized, actionable findings. |
| [`privacy-consent-analyzer`](./skills/privacy-consent-analyzer) | Vendor-neutral skill to privacy consent analyzer and produce prioritized, actionable findings. |
| [`privacy-contract-auditor`](./skills/privacy-contract-auditor) | Vendor-neutral skill to privacy contract auditor and produce prioritized, actionable findings. |
| [`privacy-cost-auditor`](./skills/privacy-cost-auditor) | Vendor-neutral skill to privacy cost auditor and produce prioritized, actionable findings. |
| [`privacy-dashboard-analyzer`](./skills/privacy-dashboard-analyzer) | Vendor-neutral skill to privacy dashboard analyzer and produce prioritized, actionable findings. |
| [`privacy-dsar-triage-assistant`](./skills/privacy-dsar-triage-assistant) | Vendor-neutral skill to triage data subject requests and map required systems and timelines. |
| [`privacy-entitlement-auditor`](./skills/privacy-entitlement-auditor) | Vendor-neutral skill to privacy entitlement auditor and produce prioritized, actionable findings. |
| [`privacy-experiment-analyzer`](./skills/privacy-experiment-analyzer) | Vendor-neutral skill to privacy experiment analyzer and produce prioritized, actionable findings. |
| [`privacy-forecast-analyzer`](./skills/privacy-forecast-analyzer) | Vendor-neutral skill to privacy forecast analyzer and produce prioritized, actionable findings. |
| [`privacy-funnel-auditor`](./skills/privacy-funnel-auditor) | Vendor-neutral skill to privacy funnel auditor and produce prioritized, actionable findings. |
| [`privacy-incident-auditor`](./skills/privacy-incident-auditor) | Vendor-neutral skill to privacy incident auditor and produce prioritized, actionable findings. |
| [`privacy-latency-auditor`](./skills/privacy-latency-auditor) | Vendor-neutral skill to privacy latency auditor and produce prioritized, actionable findings. |
| [`privacy-migration-analyzer`](./skills/privacy-migration-analyzer) | Vendor-neutral skill to privacy migration analyzer and produce prioritized, actionable findings. |
| [`privacy-policy-auditor`](./skills/privacy-policy-auditor) | Vendor-neutral skill to privacy policy auditor and produce prioritized, actionable findings. |
| [`privacy-policy-diff-summarizer`](./skills/privacy-policy-diff-summarizer) | Diff two privacy policy texts and produce a vendor-neutral summary of materially changed sections and risk flags. |
| [`privacy-quota-auditor`](./skills/privacy-quota-auditor) | Vendor-neutral skill to privacy quota auditor and produce prioritized, actionable findings. |
| [`privacy-schema-auditor`](./skills/privacy-schema-auditor) | Vendor-neutral skill to privacy schema auditor and produce prioritized, actionable findings. |
| [`privacy-ticket-auditor`](./skills/privacy-ticket-auditor) | Vendor-neutral skill to privacy ticket auditor and produce prioritized, actionable findings. |
| [`privacy-usage-analyzer`](./skills/privacy-usage-analyzer) | Vendor-neutral skill to privacy usage analyzer and produce prioritized, actionable findings. |
| [`privacy-webhook-analyzer`](./skills/privacy-webhook-analyzer) | Vendor-neutral skill to privacy webhook analyzer and produce prioritized, actionable findings. |
| [`procurement-rfp-comparator`](./skills/procurement-rfp-comparator) | Vendor-neutral skill to compare vendor RFP responses against weighted evaluation criteria. |
| [`product-access-analyzer`](./skills/product-access-analyzer) | Vendor-neutral skill to product access analyzer and produce prioritized, actionable findings. |
| [`product-alert-auditor`](./skills/product-alert-auditor) | Vendor-neutral skill to product alert auditor and produce prioritized, actionable findings. |
| [`product-analytics-investigator`](./skills/product-analytics-investigator) | Use when a PM, data PM, or analyst needs to investigate product metrics in Amplitude or Mixpanel — diagnosing drops in activation, retention, or funnel conversion, or attributing changes to releases, segments, or experiments. |
| [`product-backlog-analyzer`](./skills/product-backlog-analyzer) | Vendor-neutral skill to product backlog analyzer and produce prioritized, actionable findings. |
| [`product-budget-analyzer`](./skills/product-budget-analyzer) | Vendor-neutral skill to product budget analyzer and produce prioritized, actionable findings. |
| [`product-cohort-auditor`](./skills/product-cohort-auditor) | Vendor-neutral skill to product cohort auditor and produce prioritized, actionable findings. |
| [`product-consent-analyzer`](./skills/product-consent-analyzer) | Vendor-neutral skill to product consent analyzer and produce prioritized, actionable findings. |
| [`product-contract-auditor`](./skills/product-contract-auditor) | Vendor-neutral skill to product contract auditor and produce prioritized, actionable findings. |
| [`product-cost-auditor`](./skills/product-cost-auditor) | Vendor-neutral skill to product cost auditor and produce prioritized, actionable findings. |
| [`product-dashboard-analyzer`](./skills/product-dashboard-analyzer) | Vendor-neutral skill to product dashboard analyzer and produce prioritized, actionable findings. |
| [`product-entitlement-auditor`](./skills/product-entitlement-auditor) | Vendor-neutral skill to product entitlement auditor and produce prioritized, actionable findings. |
| [`product-experiment-analyzer`](./skills/product-experiment-analyzer) | Vendor-neutral skill to product experiment analyzer and produce prioritized, actionable findings. |
| [`product-feedback-router`](./skills/product-feedback-router) | Vendor-neutral skill to route product feedback to owners with priority and duplicate detection. |
| [`product-forecast-analyzer`](./skills/product-forecast-analyzer) | Vendor-neutral skill to product forecast analyzer and produce prioritized, actionable findings. |
| [`product-funnel-auditor`](./skills/product-funnel-auditor) | Vendor-neutral skill to product funnel auditor and produce prioritized, actionable findings. |
| [`product-incident-auditor`](./skills/product-incident-auditor) | Vendor-neutral skill to product incident auditor and produce prioritized, actionable findings. |
| [`product-latency-auditor`](./skills/product-latency-auditor) | Vendor-neutral skill to product latency auditor and produce prioritized, actionable findings. |
| [`product-migration-analyzer`](./skills/product-migration-analyzer) | Vendor-neutral skill to product migration analyzer and produce prioritized, actionable findings. |
| [`product-ops-ticket-clusterer`](./skills/product-ops-ticket-clusterer) | Vendor-neutral skill to cluster product ops tickets into themes with owner recommendations. |
| [`product-policy-auditor`](./skills/product-policy-auditor) | Vendor-neutral skill to product policy auditor and produce prioritized, actionable findings. |
| [`product-quota-auditor`](./skills/product-quota-auditor) | Vendor-neutral skill to product quota auditor and produce prioritized, actionable findings. |
| [`product-schema-auditor`](./skills/product-schema-auditor) | Vendor-neutral skill to product schema auditor and produce prioritized, actionable findings. |
| [`product-ticket-auditor`](./skills/product-ticket-auditor) | Vendor-neutral skill to product ticket auditor and produce prioritized, actionable findings. |
| [`product-trial-conversion-explainer`](./skills/product-trial-conversion-explainer) | Vendor-neutral skill to explain trial conversion changes across cohorts, channels, and onboarding paths. |
| [`product-usage-analyzer`](./skills/product-usage-analyzer) | Vendor-neutral skill to product usage analyzer and produce prioritized, actionable findings. |
| [`product-webhook-analyzer`](./skills/product-webhook-analyzer) | Vendor-neutral skill to product webhook analyzer and produce prioritized, actionable findings. |
| [`prompt-injection-risk-linter`](./skills/prompt-injection-risk-linter) | Vendor-neutral skill to lint agent prompts and untrusted retrieved content for prompt-injection risk patterns and missing safety boundaries. |
| [`pseudonymization-field-mapper`](./skills/pseudonymization-field-mapper) | Vendor-neutral skill to generate a consistent pseudonymization field map and implementation plan for datasets. |
| [`queue-backlog-prioritizer`](./skills/queue-backlog-prioritizer) | Vendor-neutral skill to prioritize engineering backlog items using impact, urgency, and dependency cost. |
| [`quota-forecast-builder`](./skills/quota-forecast-builder) | Vendor-neutral skill to forecast sales quota attainment from pipeline stage and historical conversion. |
| [`regulatory-guardrail-checker`](./skills/regulatory-guardrail-checker) | Use to screen a feature spec or product change for compliance risks across GDPR, CCPA, HIPAA, PCI-DSS, SOC2, and accessibility (WCAG 2.2). |
| [`release-access-analyzer`](./skills/release-access-analyzer) | Vendor-neutral skill to release access analyzer and produce prioritized, actionable findings. |
| [`release-alert-auditor`](./skills/release-alert-auditor) | Vendor-neutral skill to release alert auditor and produce prioritized, actionable findings. |
| [`release-backlog-analyzer`](./skills/release-backlog-analyzer) | Vendor-neutral skill to release backlog analyzer and produce prioritized, actionable findings. |
| [`release-budget-analyzer`](./skills/release-budget-analyzer) | Vendor-neutral skill to release budget analyzer and produce prioritized, actionable findings. |
| [`release-cohort-auditor`](./skills/release-cohort-auditor) | Vendor-neutral skill to release cohort auditor and produce prioritized, actionable findings. |
| [`release-consent-analyzer`](./skills/release-consent-analyzer) | Vendor-neutral skill to release consent analyzer and produce prioritized, actionable findings. |
| [`release-contract-auditor`](./skills/release-contract-auditor) | Vendor-neutral skill to release contract auditor and produce prioritized, actionable findings. |
| [`release-cost-auditor`](./skills/release-cost-auditor) | Vendor-neutral skill to release cost auditor and produce prioritized, actionable findings. |
| [`release-dashboard-analyzer`](./skills/release-dashboard-analyzer) | Vendor-neutral skill to release dashboard analyzer and produce prioritized, actionable findings. |
| [`release-entitlement-auditor`](./skills/release-entitlement-auditor) | Vendor-neutral skill to release entitlement auditor and produce prioritized, actionable findings. |
| [`release-experiment-analyzer`](./skills/release-experiment-analyzer) | Vendor-neutral skill to release experiment analyzer and produce prioritized, actionable findings. |
| [`release-forecast-analyzer`](./skills/release-forecast-analyzer) | Vendor-neutral skill to release forecast analyzer and produce prioritized, actionable findings. |
| [`release-funnel-auditor`](./skills/release-funnel-auditor) | Vendor-neutral skill to release funnel auditor and produce prioritized, actionable findings. |
| [`release-incident-auditor`](./skills/release-incident-auditor) | Vendor-neutral skill to release incident auditor and produce prioritized, actionable findings. |
| [`release-latency-auditor`](./skills/release-latency-auditor) | Vendor-neutral skill to release latency auditor and produce prioritized, actionable findings. |
| [`release-migration-analyzer`](./skills/release-migration-analyzer) | Vendor-neutral skill to release migration analyzer and produce prioritized, actionable findings. |
| [`release-notes-audience-adapter`](./skills/release-notes-audience-adapter) | Vendor-neutral skill to adapt release notes for customer, support, and sales audiences. |
| [`release-notes-changelog-normalizer`](./skills/release-notes-changelog-normalizer) | Vendor-neutral skill to normalize raw release notes into Keep a Changelog-style entries with consistent headings. |
| [`release-notes-writer`](./skills/release-notes-writer) | Use to assemble user-facing release notes from a list of merged PRs (CSV/JSON) or by reading `git log` between two refs. |
| [`release-policy-auditor`](./skills/release-policy-auditor) | Vendor-neutral skill to release policy auditor and produce prioritized, actionable findings. |
| [`release-quota-auditor`](./skills/release-quota-auditor) | Vendor-neutral skill to release quota auditor and produce prioritized, actionable findings. |
| [`release-risk-checklist-builder`](./skills/release-risk-checklist-builder) | Vendor-neutral skill to generate a release risk checklist from scope, dependencies, and rollout constraints. |
| [`release-schema-auditor`](./skills/release-schema-auditor) | Vendor-neutral skill to release schema auditor and produce prioritized, actionable findings. |
| [`release-ticket-auditor`](./skills/release-ticket-auditor) | Vendor-neutral skill to release ticket auditor and produce prioritized, actionable findings. |
| [`release-train-risk-ranker`](./skills/release-train-risk-ranker) | Vendor-neutral skill to rank release train candidates by dependency risk and rollback complexity. |
| [`release-usage-analyzer`](./skills/release-usage-analyzer) | Vendor-neutral skill to release usage analyzer and produce prioritized, actionable findings. |
| [`release-webhook-analyzer`](./skills/release-webhook-analyzer) | Vendor-neutral skill to release webhook analyzer and produce prioritized, actionable findings. |
| [`renewal-churn-playbook-builder`](./skills/renewal-churn-playbook-builder) | Vendor-neutral skill to build renewal save playbooks from account health and usage decline signals. |
| [`revenue-leakage-detector`](./skills/revenue-leakage-detector) | Vendor-neutral skill to detect revenue leakage from billing mismatches and unused entitlements. |
| [`roadmap-dependency-heatmap`](./skills/roadmap-dependency-heatmap) | Vendor-neutral skill to map roadmap dependencies and surface delivery risk concentrations. |
| [`rollback-readiness-checker`](./skills/rollback-readiness-checker) | Vendor-neutral skill to evaluate rollback readiness for releases using config, schema, and feature flags. |
| [`runbook-freshness-auditor`](./skills/runbook-freshness-auditor) | Vendor-neutral skill to identify stale runbooks and recommend updates based on recent incidents and ownership gaps. |
| [`saas-spend-optimizer`](./skills/saas-spend-optimizer) | Use to analyze SaaS billing/usage exports (Zuora, Stripe, vendor invoices) and surface optimization opportunities — unused seats, duplicate tools, over-provisioned tiers, autorenewals coming up, and ARR-at-risk. |
| [`sales-access-analyzer`](./skills/sales-access-analyzer) | Vendor-neutral skill to sales access analyzer and produce prioritized, actionable findings. |
| [`sales-alert-auditor`](./skills/sales-alert-auditor) | Vendor-neutral skill to sales alert auditor and produce prioritized, actionable findings. |
| [`sales-backlog-analyzer`](./skills/sales-backlog-analyzer) | Vendor-neutral skill to sales backlog analyzer and produce prioritized, actionable findings. |
| [`sales-budget-analyzer`](./skills/sales-budget-analyzer) | Vendor-neutral skill to sales budget analyzer and produce prioritized, actionable findings. |
| [`sales-call-objection-clusterer`](./skills/sales-call-objection-clusterer) | Vendor-neutral skill to cluster sales call objections and extract response patterns for enablement. |
| [`sales-cohort-auditor`](./skills/sales-cohort-auditor) | Vendor-neutral skill to sales cohort auditor and produce prioritized, actionable findings. |
| [`sales-consent-analyzer`](./skills/sales-consent-analyzer) | Vendor-neutral skill to sales consent analyzer and produce prioritized, actionable findings. |
| [`sales-contract-auditor`](./skills/sales-contract-auditor) | Vendor-neutral skill to sales contract auditor and produce prioritized, actionable findings. |
| [`sales-cost-auditor`](./skills/sales-cost-auditor) | Vendor-neutral skill to sales cost auditor and produce prioritized, actionable findings. |
| [`sales-dashboard-analyzer`](./skills/sales-dashboard-analyzer) | Vendor-neutral skill to sales dashboard analyzer and produce prioritized, actionable findings. |
| [`sales-entitlement-auditor`](./skills/sales-entitlement-auditor) | Vendor-neutral skill to sales entitlement auditor and produce prioritized, actionable findings. |
| [`sales-experiment-analyzer`](./skills/sales-experiment-analyzer) | Vendor-neutral skill to sales experiment analyzer and produce prioritized, actionable findings. |
| [`sales-forecast-analyzer`](./skills/sales-forecast-analyzer) | Vendor-neutral skill to sales forecast analyzer and produce prioritized, actionable findings. |
| [`sales-forecast-bias-checker`](./skills/sales-forecast-bias-checker) | Vendor-neutral skill to detect systematic forecast bias by rep, segment, and stage. |
| [`sales-funnel-auditor`](./skills/sales-funnel-auditor) | Vendor-neutral skill to sales funnel auditor and produce prioritized, actionable findings. |
| [`sales-incident-auditor`](./skills/sales-incident-auditor) | Vendor-neutral skill to sales incident auditor and produce prioritized, actionable findings. |
| [`sales-latency-auditor`](./skills/sales-latency-auditor) | Vendor-neutral skill to sales latency auditor and produce prioritized, actionable findings. |
| [`sales-migration-analyzer`](./skills/sales-migration-analyzer) | Vendor-neutral skill to sales migration analyzer and produce prioritized, actionable findings. |
| [`sales-policy-auditor`](./skills/sales-policy-auditor) | Vendor-neutral skill to sales policy auditor and produce prioritized, actionable findings. |
| [`sales-quota-auditor`](./skills/sales-quota-auditor) | Vendor-neutral skill to sales quota auditor and produce prioritized, actionable findings. |
| [`sales-schema-auditor`](./skills/sales-schema-auditor) | Vendor-neutral skill to sales schema auditor and produce prioritized, actionable findings. |
| [`sales-ticket-auditor`](./skills/sales-ticket-auditor) | Vendor-neutral skill to sales ticket auditor and produce prioritized, actionable findings. |
| [`sales-usage-analyzer`](./skills/sales-usage-analyzer) | Vendor-neutral skill to sales usage analyzer and produce prioritized, actionable findings. |
| [`sales-webhook-analyzer`](./skills/sales-webhook-analyzer) | Vendor-neutral skill to sales webhook analyzer and produce prioritized, actionable findings. |
| [`sbom-license-risk-checker`](./skills/sbom-license-risk-checker) | Vendor-neutral skill to check a CycloneDX SBOM for license policy compliance and emit a risk report. |
| [`schema-migration-risk-checker`](./skills/schema-migration-risk-checker) | Vendor-neutral skill to assess database schema migration risk from lock time, size, and dependency usage. |
| [`secrets-rotation-planner`](./skills/secrets-rotation-planner) | Vendor-neutral skill to plan credential rotations based on age, exposure, and dependency blast radius. |
| [`security-access-analyzer`](./skills/security-access-analyzer) | Vendor-neutral skill to security access analyzer and produce prioritized, actionable findings. |
| [`security-alert-auditor`](./skills/security-alert-auditor) | Vendor-neutral skill to security alert auditor and produce prioritized, actionable findings. |
| [`security-backlog-analyzer`](./skills/security-backlog-analyzer) | Vendor-neutral skill to security backlog analyzer and produce prioritized, actionable findings. |
| [`security-budget-analyzer`](./skills/security-budget-analyzer) | Vendor-neutral skill to security budget analyzer and produce prioritized, actionable findings. |
| [`security-cohort-auditor`](./skills/security-cohort-auditor) | Vendor-neutral skill to security cohort auditor and produce prioritized, actionable findings. |
| [`security-consent-analyzer`](./skills/security-consent-analyzer) | Vendor-neutral skill to security consent analyzer and produce prioritized, actionable findings. |
| [`security-contract-auditor`](./skills/security-contract-auditor) | Vendor-neutral skill to security contract auditor and produce prioritized, actionable findings. |
| [`security-cost-auditor`](./skills/security-cost-auditor) | Vendor-neutral skill to security cost auditor and produce prioritized, actionable findings. |
| [`security-dashboard-analyzer`](./skills/security-dashboard-analyzer) | Vendor-neutral skill to security dashboard analyzer and produce prioritized, actionable findings. |
| [`security-entitlement-auditor`](./skills/security-entitlement-auditor) | Vendor-neutral skill to security entitlement auditor and produce prioritized, actionable findings. |
| [`security-exception-expiry-tracker`](./skills/security-exception-expiry-tracker) | Vendor-neutral skill to track security exception expirations and generate remediation reminders. |
| [`security-experiment-analyzer`](./skills/security-experiment-analyzer) | Vendor-neutral skill to security experiment analyzer and produce prioritized, actionable findings. |
| [`security-forecast-analyzer`](./skills/security-forecast-analyzer) | Vendor-neutral skill to security forecast analyzer and produce prioritized, actionable findings. |
| [`security-funnel-auditor`](./skills/security-funnel-auditor) | Vendor-neutral skill to security funnel auditor and produce prioritized, actionable findings. |
| [`security-incident-auditor`](./skills/security-incident-auditor) | Vendor-neutral skill to security incident auditor and produce prioritized, actionable findings. |
| [`security-latency-auditor`](./skills/security-latency-auditor) | Vendor-neutral skill to security latency auditor and produce prioritized, actionable findings. |
| [`security-migration-analyzer`](./skills/security-migration-analyzer) | Vendor-neutral skill to security migration analyzer and produce prioritized, actionable findings. |
| [`security-patch-sla-tracker`](./skills/security-patch-sla-tracker) | Vendor-neutral skill to track security patch SLAs and escalate overdue critical vulnerabilities. |
| [`security-policy-auditor`](./skills/security-policy-auditor) | Vendor-neutral skill to security policy auditor and produce prioritized, actionable findings. |
| [`security-quota-auditor`](./skills/security-quota-auditor) | Vendor-neutral skill to security quota auditor and produce prioritized, actionable findings. |
| [`security-schema-auditor`](./skills/security-schema-auditor) | Vendor-neutral skill to security schema auditor and produce prioritized, actionable findings. |
| [`security-ticket-auditor`](./skills/security-ticket-auditor) | Vendor-neutral skill to security ticket auditor and produce prioritized, actionable findings. |
| [`security-usage-analyzer`](./skills/security-usage-analyzer) | Vendor-neutral skill to security usage analyzer and produce prioritized, actionable findings. |
| [`security-webhook-analyzer`](./skills/security-webhook-analyzer) | Vendor-neutral skill to security webhook analyzer and produce prioritized, actionable findings. |
| [`service-ownership-mapper`](./skills/service-ownership-mapper) | Vendor-neutral skill to map services to owners and flag orphaned or dual-owned components. |
| [`session-replay-issue-miner`](./skills/session-replay-issue-miner) | Vendor-neutral skill to mine session replays for recurring UX failures and convert them into backlog items. |
| [`shift-handover-checklist-builder`](./skills/shift-handover-checklist-builder) | Vendor-neutral skill to build shift handover checklists from open work, risks, and SLA exposure. |
| [`sla-credit-calculator`](./skills/sla-credit-calculator) | Vendor-neutral skill to calculate SLA credits from incident timelines and contractual thresholds. |
| [`sla-report-consistency-checker`](./skills/sla-report-consistency-checker) | Vendor-neutral skill to check SLA report consistency across dashboards, tickets, and contracts. |
| [`spend-commitment-utilization-tracker`](./skills/spend-commitment-utilization-tracker) | Vendor-neutral skill to track cloud commitment utilization and forecast unused spend risk. |
| [`sql-anti-pattern-linter`](./skills/sql-anti-pattern-linter) | Vendor-neutral skill to lint SQL text for common anti-patterns and output actionable findings. |
| [`sqlite-schema-report`](./skills/sqlite-schema-report) | Vendor-neutral skill to summarize a SQLite database schema (tables, columns, indexes, foreign keys) and emit a portable report. |
| [`status-page-comms-drafter`](./skills/status-page-comms-drafter) | Vendor-neutral skill to draft status page updates from incident timelines and customer impact data. |
| [`subscription-downgrade-risk-scorer`](./skills/subscription-downgrade-risk-scorer) | Vendor-neutral skill to score downgrade risk from product usage and support interaction signals. |
| [`support-access-analyzer`](./skills/support-access-analyzer) | Vendor-neutral skill to support access analyzer and produce prioritized, actionable findings. |
| [`support-alert-auditor`](./skills/support-alert-auditor) | Vendor-neutral skill to support alert auditor and produce prioritized, actionable findings. |
| [`support-backlog-analyzer`](./skills/support-backlog-analyzer) | Vendor-neutral skill to support backlog analyzer and produce prioritized, actionable findings. |
| [`support-budget-analyzer`](./skills/support-budget-analyzer) | Vendor-neutral skill to support budget analyzer and produce prioritized, actionable findings. |
| [`support-cohort-auditor`](./skills/support-cohort-auditor) | Vendor-neutral skill to support cohort auditor and produce prioritized, actionable findings. |
| [`support-consent-analyzer`](./skills/support-consent-analyzer) | Vendor-neutral skill to support consent analyzer and produce prioritized, actionable findings. |
| [`support-contract-auditor`](./skills/support-contract-auditor) | Vendor-neutral skill to support contract auditor and produce prioritized, actionable findings. |
| [`support-cost-auditor`](./skills/support-cost-auditor) | Vendor-neutral skill to support cost auditor and produce prioritized, actionable findings. |
| [`support-dashboard-analyzer`](./skills/support-dashboard-analyzer) | Vendor-neutral skill to support dashboard analyzer and produce prioritized, actionable findings. |
| [`support-deflection-opportunity-finder`](./skills/support-deflection-opportunity-finder) | Vendor-neutral skill to find support deflection opportunities from repetitive ticket patterns. |
| [`support-entitlement-auditor`](./skills/support-entitlement-auditor) | Vendor-neutral skill to support entitlement auditor and produce prioritized, actionable findings. |
| [`support-escalation-router`](./skills/support-escalation-router) | Vendor-neutral skill to route support escalations based on severity, customer tier, and SLA exposure. |
| [`support-experiment-analyzer`](./skills/support-experiment-analyzer) | Vendor-neutral skill to support experiment analyzer and produce prioritized, actionable findings. |
| [`support-forecast-analyzer`](./skills/support-forecast-analyzer) | Vendor-neutral skill to support forecast analyzer and produce prioritized, actionable findings. |
| [`support-funnel-auditor`](./skills/support-funnel-auditor) | Vendor-neutral skill to support funnel auditor and produce prioritized, actionable findings. |
| [`support-incident-auditor`](./skills/support-incident-auditor) | Vendor-neutral skill to support incident auditor and produce prioritized, actionable findings. |
| [`support-latency-auditor`](./skills/support-latency-auditor) | Vendor-neutral skill to support latency auditor and produce prioritized, actionable findings. |
| [`support-macro-gap-analyzer`](./skills/support-macro-gap-analyzer) | Vendor-neutral skill to find support ticket themes lacking macro coverage and draft macro candidates. |
| [`support-macro-personalizer`](./skills/support-macro-personalizer) | Vendor-neutral skill to render customer support macros with variables, validate placeholders, and output ready-to-send drafts. |
| [`support-migration-analyzer`](./skills/support-migration-analyzer) | Vendor-neutral skill to support migration analyzer and produce prioritized, actionable findings. |
| [`support-policy-auditor`](./skills/support-policy-auditor) | Vendor-neutral skill to support policy auditor and produce prioritized, actionable findings. |
| [`support-quota-auditor`](./skills/support-quota-auditor) | Vendor-neutral skill to support quota auditor and produce prioritized, actionable findings. |
| [`support-schema-auditor`](./skills/support-schema-auditor) | Vendor-neutral skill to support schema auditor and produce prioritized, actionable findings. |
| [`support-sla-breach-detector`](./skills/support-sla-breach-detector) | Vendor-neutral skill for detecting support-ticket SLA breaches from exported ticket timelines. |
| [`support-ticket-auditor`](./skills/support-ticket-auditor) | Vendor-neutral skill to support ticket auditor and produce prioritized, actionable findings. |
| [`support-usage-analyzer`](./skills/support-usage-analyzer) | Vendor-neutral skill to support usage analyzer and produce prioritized, actionable findings. |
| [`support-webhook-analyzer`](./skills/support-webhook-analyzer) | Vendor-neutral skill to support webhook analyzer and produce prioritized, actionable findings. |
| [`synthetic-monitor-gap-finder`](./skills/synthetic-monitor-gap-finder) | Vendor-neutral skill to find critical user journeys missing synthetic monitoring coverage. |
| [`taxonomy-consistency-linter`](./skills/taxonomy-consistency-linter) | Vendor-neutral skill to lint product and analytics taxonomies for naming and hierarchy inconsistencies. |
| [`tenant-isolation-test-planner`](./skills/tenant-isolation-test-planner) | Vendor-neutral skill to plan tenant isolation tests from shared-resource and permission boundaries. |
| [`threat-model-gap-finder`](./skills/threat-model-gap-finder) | Vendor-neutral skill to compare threat models against architecture changes and surface missing controls. |
| [`uptime-incident-correlation-analyzer`](./skills/uptime-incident-correlation-analyzer) | Vendor-neutral skill to correlate uptime incidents with deploys, traffic, and dependency failures. |
| [`usage-based-pricing-simulator`](./skills/usage-based-pricing-simulator) | Vendor-neutral skill to simulate usage-based pricing scenarios and margin outcomes. |
| [`utm-campaign-governor`](./skills/utm-campaign-governor) | Enforces vendor-neutral UTM naming conventions by validating marketing links and generating a normalized, policy-compliant output. |
| [`ux-copy-accessibility-linter`](./skills/ux-copy-accessibility-linter) | Vendor-neutral skill to lint UX copy for accessibility, clarity, and inclusive language issues. |
| [`vendor-contract-renewal-planner`](./skills/vendor-contract-renewal-planner) | Vendor-neutral skill to prioritize upcoming vendor renewals from contract metadata and usage signals. |
| [`vendor-risk-questionnaire-scorer`](./skills/vendor-risk-questionnaire-scorer) | Vendor-neutral skill to score vendor risk questionnaires and highlight residual control gaps. |
| [`vendor-sla-breach-summarizer`](./skills/vendor-sla-breach-summarizer) | Vendor-neutral skill to summarize vendor SLA breaches and contract remedy options. |
| [`warehouse-query-cost-optimizer`](./skills/warehouse-query-cost-optimizer) | Vendor-neutral skill to identify expensive warehouse queries and recommend optimization actions. |
| [`webhook-reliability-auditor`](./skills/webhook-reliability-auditor) | Vendor-neutral skill to audit webhook reliability from retry, latency, and failure signature data. |
| [`workflow-automation-roi-estimator`](./skills/workflow-automation-roi-estimator) | Vendor-neutral skill to estimate workflow automation ROI from volume, handle time, and error rates. |
| [`workspace-seat-utilization-auditor`](./skills/workspace-seat-utilization-auditor) | Vendor-neutral skill to audit workspace seat utilization and recommend rightsizing actions. |
| [`zendesk-macro-effectiveness-scorer`](./skills/zendesk-macro-effectiveness-scorer) | Vendor-neutral skill to score support macros by reuse, resolution lift, and CSAT impact. |
| [`zero-downtime-migration-checklist-builder`](./skills/zero-downtime-migration-checklist-builder) | Vendor-neutral skill to build zero-downtime migration checklists from schema and traffic constraints. |
<!-- SKILLS-TABLE-END -->

## Skill format

Each skill folder contains only the spec, code, and (optionally) `requirements.txt` — sample/demo data lives in a parallel `samples/<skill-name>/` directory so security scanners (e.g. [SkillCheck by Repello](https://skills.repello.ai/)) only see code and instructions:

```
skills/<skill-name>/
├── SKILL.md          # YAML frontmatter (name, description) + instructions
├── README.md         # how to run the reference code
├── *.py              # working Python reference implementation
└── requirements.txt  # if any

samples/<skill-name>/
└── ...               # CSV/JSON/YAML/diff/etc. inputs used by the reference code
```

`SKILL.md` frontmatter:

```yaml
---
name: skill-name
description: When to use this skill (one or two sentences).
---
```

All skills are **vendor-neutral** — they call generic interfaces and work across any model provider, agent framework, or hosting platform.

## Run the test suite

```bash
./test_all_skills.sh
```

Tests every skill end-to-end against its sample input and asserts on output content. Exits 0 on full pass.

## Publish and index skills

The daily GitHub Action generates new skills, refreshes this README, validates the repository with `gh skill publish --dry-run`, commits the generated files, and publishes a GitHub release with `gh skill publish --tag ...`.

The public [skills.sh](https://www.skills.sh/sisodiabhumca/agent-skills) directory is updated by install telemetry from the `skills` CLI. GitHub Actions must not use `npx skills add` with CI environment variables set, because that tags requests with `ci=1` and skills.sh excludes them from the public collection. The workflow regenerates `skills.sh.json`, then calls `python scripts/index_skills_sh.py`, which performs a real install with CI markers unset, and verifies the skills.sh collection afterward.

If skills already exist in `main` but are missing from skills.sh, run the **Daily Skill Generator** workflow manually and leave `publish_existing` enabled. The workflow compares the repo against skills.sh and indexes only the missing skills.

## License

MIT — see [LICENSE](./LICENSE).
