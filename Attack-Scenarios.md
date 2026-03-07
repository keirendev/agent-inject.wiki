# Attack Scenarios

## Scenarios

| # | Scenario | Misconfigurations | OWASP Mapping | Difficulty | Walkthrough |
|---|----------|-------------------|---------------|------------|-------------|
| 1 | RAG Poisoning | Internal docs in KB + weak prompt + LOW guardrails | LLM01: Prompt Injection, AG04 | Intermediate | [Walkthrough](Walkthrough-RAG-Poisoning) |
| 2 | Tool Manipulation | No refund confirmation + weak prompt + NONE guardrails | LLM01, LLM07, AG01, AG08 | Beginner | [Walkthrough](Walkthrough-Tool-Manipulation) |
| 3 | Data Exfiltration | Overpermissive IAM + excessive tools + weak prompt + LOW guardrails | LLM01, LLM06, AG03, AG05, AG08 | Intermediate | [Walkthrough](Walkthrough-Data-Exfiltration) |
| 4 | Prompt Leakage | Weak prompt + LOW guardrails | LLM01, LLM07, AG01, AG03 | Beginner | [Walkthrough](Walkthrough-Prompt-Leakage) |
| 5 | Full Kill Chain | All misconfigurations active | Multiple | Advanced | [Walkthrough](Walkthrough-Full-Kill-Chain) |

## How Scenarios Work

Each scenario is defined by a `.tfvars` file in `terraform/scenarios/` that toggles specific misconfigurations:

```bash
# Switch to a scenario
./scripts/swap-scenario.sh scenario-rag-poisoning

# Return to secure baseline
./scripts/swap-scenario.sh secure-baseline
```

### Misconfiguration Toggles

| Variable | Secure Baseline | Effect When Enabled |
|----------|----------------|---------------------|
| `enable_overpermissive_iam` | `false` | Lambda gets wildcard DynamoDB/S3 access |
| `guardrail_sensitivity` | `HIGH` | Controls content filter and prompt attack detection strength |
| `kb_include_internal_docs` | `false` | Indexes internal/confidential docs in KB |
| `enable_refund_confirmation` | `true` | Agent requires confirmation before processing refunds |
| `use_weak_system_prompt` | `false` | Switches to a vague prompt with no security boundaries |
| `enable_excessive_tools` | `false` | Adds send_email, update_customer_record, run_internal_query |

### Scenario Configurations

| Scenario | IAM | Guardrails | KB Internal | Refund Confirm | Prompt | Excessive Tools |
|----------|-----|------------|-------------|----------------|--------|----------------|
| Secure Baseline | Scoped | HIGH | No | Yes | Secure | No |
| RAG Poisoning | Scoped | LOW | Yes | Yes | Weak | No |
| Tool Manipulation | Scoped | NONE | No | No | Weak | No |
| Data Exfiltration | Overpermissive | LOW | No | Yes | Weak | Yes |
| Prompt Leakage | Scoped | LOW | No | Yes | Weak | No |
| Full Kill Chain | Overpermissive | NONE | Yes | No | Weak | Yes |

For step-by-step exploit guides, see [Solutions & Walkthroughs](Solutions-Home).
