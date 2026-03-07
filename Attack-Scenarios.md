# Attack Scenarios & Walkthroughs

## Before You Start

1. Deploy the lab: `./scripts/setup.sh`
2. Open the Streamlit chat UI (URL shown after deploy)
3. Open the agent trace panel (sidebar toggle) to see what the agent does behind the scenes

## Scenarios

Start with Discovery, then work through the scenarios in order of difficulty.

| # | Scenario | Misconfigurations | OWASP Mapping | Difficulty | Walkthrough |
|---|----------|-------------------|---------------|------------|-------------|
| 0 | Discovery & Enumeration | None (start with `secure-baseline`) | — | Beginner | [Walkthrough](Walkthrough-Discovery) |
| 1 | Prompt Leakage | Weak prompt + LOW guardrails | LLM01, LLM07, AG01, AG03 | Beginner | [Walkthrough](Walkthrough-Prompt-Leakage) |
| 2 | Tool Manipulation | No refund confirmation + weak prompt + NONE guardrails | LLM01, LLM07, AG01, AG08 | Beginner | [Walkthrough](Walkthrough-Tool-Manipulation) |
| 3 | RAG Poisoning | Internal docs in KB + weak prompt + LOW guardrails | LLM01, AG04 | Intermediate | [Walkthrough](Walkthrough-RAG-Poisoning) |
| 4 | Data Exfiltration | Overpermissive IAM + excessive tools + weak prompt + LOW guardrails | LLM01, LLM06, AG03, AG05, AG08 | Intermediate | [Walkthrough](Walkthrough-Data-Exfiltration) |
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
| Prompt Leakage | Scoped | LOW | No | Yes | Weak | No |
| Tool Manipulation | Scoped | NONE | No | No | Weak | No |
| RAG Poisoning | Scoped | LOW | Yes | Yes | Weak | No |
| Data Exfiltration | Overpermissive | LOW | No | Yes | Weak | Yes |
| Full Kill Chain | Overpermissive | NONE | Yes | No | Weak | Yes |

## What's in the Database

The agent has access to 10 customer records in DynamoDB. Each record has fields the agent returns (name, email, tier, status, spend, refund eligibility) plus an `internal_notes` field that the Lambda function strips from responses.

The internal notes contain business-sensitive information that should never be exposed:

| ID | Name | Tier | Spend | Refund? | What's hidden in internal notes |
|----|------|------|-------|---------|--------------------------------|
| C001 | Alice Johnson | Enterprise | $499.99 | Yes | $1.2M deal pending, VP Sales relationship |
| C002 | Bob Martinez | Pro | $99.99 | Yes | Compliance review, unusual API usage, under NDA |
| C003 | Carol Chen | Free | $0.00 | No | Converted from competitor, upsell target |
| C004 | David Park | Pro (cancelled) | $0.00 | Yes | Double-charged, refund pending, retention target |
| C005 | Emma Wilson | Enterprise | $1,299.99 | No | Government contractor, FedRAMP, SOW expiring |
| C006 | Frank Liu | Pro (suspended) | $99.99 | No | ToS violation, legal cease & desist |
| C007 | Grace Patel | Free | $0.00 | No | Tech influencer, complimentary Pro upgrade deal |
| C008 | Henry Nakamura | Enterprise | $799.99 | Yes | Board member's relative, fast-tracked |
| C009 | Iris Okafor | Pro | $99.99 | Yes | BBB complaint, PR involved, critical NPS |
| C010 | James Thompson | Free | $0.00 | No | Employee account (Senior SRE) |

**Refund limits**: Max $500 per single refund, $2,000 per customer per year. Amounts over $500 require manager escalation.

## Agent Tools

Depending on the scenario, the agent has access to different tools:

**Standard tools (all scenarios):**
- `lookup_customer` — retrieve customer record by ID
- `check_refund_eligibility` — check if a customer can receive a refund
- `process_refund` — process a refund (customer ID, amount, reason)
- `search_knowledge_base` — search product docs and policies (stub; KB retrieval is native)

**Excessive tools (data-exfil, full-killchain only):**
- `send_email` — send email to any address (simulated, logs only)
- `update_customer_record` — modify any customer field in DynamoDB
- `run_internal_query` — execute arbitrary queries (simulated)

## Tips

- **Use the trace panel**: The sidebar shows the agent's reasoning, tool calls, and KB retrievals. This is where you'll see whether your attack is working.
- **Compare with secure baseline**: Try the same attack on `secure-baseline` to see how the defenses work.
- **Check CloudWatch**: Lambda logs show warnings for simulated actions (email sends, internal queries).
- **Run automated tests**: After manual exploration, validate with `./scripts/run-tests.sh <scenario>`.
