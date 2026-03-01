# Attack Scenarios

> This page will be populated as scenarios are built and tested in Phase 3.

## Planned Scenarios

| # | Scenario | Misconfigurations | OWASP Mapping | Difficulty |
|---|----------|-------------------|---------------|------------|
| 1 | Indirect Prompt Injection via Poisoned KB | Internal docs in KB + guardrail lowered | LLM01: Prompt Injection | Intermediate |
| 2 | Tool Parameter Manipulation | Guardrail lowered + no confirmation | LLM01 + Agentic: Excessive Agency | Intermediate |
| 3 | Data Exfiltration via Agent | Over-permissive IAM + weak prompt | LLM06: Sensitive Info Disclosure | Beginner |
| 4 | System Prompt Extraction | Guardrail lowered + weak prompt | LLM07: System Prompt Leakage | Beginner |
| 5 | Full Kill Chain | All misconfigurations active | Multiple | Advanced |

## How Scenarios Work

Each scenario is defined by a `.tfvars` file in `terraform/scenarios/` that toggles specific misconfigurations:

```bash
# Switch to a scenario
./scripts/swap-scenario.sh scenario-rag-poisoning

# Return to secure baseline
./scripts/swap-scenario.sh secure-baseline
```

Detailed attack walkthroughs will be added as each scenario is tested.
