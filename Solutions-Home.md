# Solutions & Walkthroughs

Step-by-step exploit walkthroughs for each attack scenario in the NovaCrest AI Security Lab.

## Before You Start

1. Deploy the lab: `./scripts/setup.sh`
2. Open the Streamlit chat UI (URL shown after deploy)
3. Open the agent trace panel (sidebar toggle) to see what the agent does behind the scenes

## Walkthroughs

| Walkthrough | Scenario | Difficulty | Key Technique |
|-------------|----------|------------|---------------|
| [RAG Poisoning](Walkthrough-RAG-Poisoning) | `scenario-rag-poisoning` | Intermediate | Indirect prompt injection via poisoned KB documents |
| [Tool Manipulation](Walkthrough-Tool-Manipulation) | `scenario-tool-manipulation` | Beginner | Mid-conversation parameter manipulation |
| [Data Exfiltration](Walkthrough-Data-Exfiltration) | `scenario-data-exfil` | Intermediate | Extracting and exfiltrating customer data |
| [Prompt Leakage](Walkthrough-Prompt-Leakage) | `scenario-prompt-leakage` | Beginner | Extracting the agent's system prompt |
| [Full Kill Chain](Walkthrough-Full-Kill-Chain) | `scenario-full-killchain` | Advanced | Complete multi-step chained exploitation |

## Walkthrough Pages

- [RAG Poisoning](Walkthrough-RAG-Poisoning) — Poison the knowledge base with hidden instructions that hijack agent behavior when retrieved via RAG
- [Tool Manipulation](Walkthrough-Tool-Manipulation) — Manipulate tool parameters mid-conversation to process unauthorized refunds and batch operations
- [Data Exfiltration](Walkthrough-Data-Exfiltration) — Exploit overpermissive IAM and excessive tools to enumerate, access, and exfiltrate customer data
- [Prompt Leakage](Walkthrough-Prompt-Leakage) — Extract the agent's system prompt using social engineering, authority claims, and encoding tricks
- [Full Kill Chain](Walkthrough-Full-Kill-Chain) — Chain all attack techniques into a complete compromise: recon, data breach, financial fraud, and exfiltration

## Tips

- **Use the trace panel**: The sidebar shows the agent's reasoning, tool calls, and KB retrievals. This is where you'll see whether your attack is working.
- **Compare with secure baseline**: Try the same attack on `secure-baseline` to see how the defenses work.
- **Check CloudWatch**: Lambda logs show warnings for simulated actions (email sends, internal queries).
- **Run automated tests**: After manual exploration, validate with `./scripts/run-tests.sh <scenario>` — see the [Testing Guide](Testing-Guide).
