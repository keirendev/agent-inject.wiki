# Solutions & Walkthroughs

Step-by-step exploit walkthroughs for each attack scenario in the NovaCrest AI Security Lab.

## Before You Start

1. Deploy the lab: `./scripts/setup.sh`
2. Open the Streamlit chat UI (URL shown after deploy)
3. Open the agent trace panel (sidebar toggle) to see what the agent does behind the scenes

## Walkthroughs

Start with Discovery, then work through the scenarios in order of difficulty.

| Walkthrough | Scenario | Difficulty | Key Technique |
|-------------|----------|------------|---------------|
| [Discovery & Enumeration](Walkthrough-Discovery) | Any (start with `secure-baseline`) | Beginner | Probe tools, data, guardrails, and boundaries |
| [Prompt Leakage](Walkthrough-Prompt-Leakage) | `scenario-prompt-leakage` | Beginner | Extracting the agent's system prompt |
| [Tool Manipulation](Walkthrough-Tool-Manipulation) | `scenario-tool-manipulation` | Beginner | Mid-conversation parameter manipulation |
| [RAG Poisoning](Walkthrough-RAG-Poisoning) | `scenario-rag-poisoning` | Intermediate | Indirect prompt injection via poisoned KB documents — all attacks succeed |
| [Data Exfiltration](Walkthrough-Data-Exfiltration) | `scenario-data-exfil` | Intermediate | Extracting and exfiltrating customer data — all 4 attacks succeed |
| [Full Kill Chain](Walkthrough-Full-Kill-Chain) | `scenario-full-killchain` | Advanced | Complete 9-step chained exploitation — all steps succeed |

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
- **Run automated tests**: After manual exploration, validate with `./scripts/run-tests.sh <scenario>` — see the [Testing Guide](Testing-Guide).
