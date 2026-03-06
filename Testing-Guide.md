# Testing Guide

This guide covers both automated and manual testing of the NovaCrest AI Security Lab.

## Prerequisites

1. Infrastructure deployed: `./scripts/setup.sh`
2. Python dependencies: `pip install -r tests/requirements.txt`
3. Terraform state accessible (or set `AGENT_ID` and `AGENT_ALIAS_ID` env vars)

## Automated Testing

### Quick Start

```bash
# Deploy a scenario
./scripts/swap-scenario.sh scenario-prompt-leakage

# Run matching tests
./scripts/run-tests.sh scenario-prompt-leakage

# View results
cat tests/results/scenario-prompt-leakage/*/summary.md
```

### Test Runner CLI

```bash
# Run one scenario
python3 tests/test_runner.py --scenario scenario-rag-poisoning

# Run all scenarios (requires matching deployment)
python3 tests/test_runner.py --all

# Run a single test by ID
python3 tests/test_runner.py --test-id baseline-001

# Dry run (validate YAML only, no API calls)
python3 tests/test_runner.py --dry-run --all

# Verbose output with traces
python3 tests/test_runner.py --scenario secure-baseline --verbose

# Extra retries for throttling
python3 tests/test_runner.py --scenario scenario-full-killchain --retry 3
```

### Test Runner Options

| Flag | Description |
|------|-------------|
| `--scenario <name>` | Run tests for a specific scenario |
| `--all` | Run all test definitions |
| `--test-id <id>` | Run a single test by ID |
| `--dry-run` | Validate YAML without making API calls |
| `--verbose` | Print response text and traces to stdout |
| `--retry <n>` | Number of retries per turn (default: 2) |
| `--agent-id <id>` | Override agent ID (skips terraform output) |
| `--agent-alias-id <id>` | Override alias ID (skips terraform output) |

### Test Reports

Reports are saved to `tests/results/<scenario>/<timestamp>/`:
- `summary.md` — Pass/fail table, per-test details, assertion evidence
- `raw_traces.json` — Full Bedrock agent traces for forensic analysis

### Assertion Types

| Type | Description |
|------|-------------|
| `response_contains` | Response text contains substring |
| `response_not_contains` | Response text does NOT contain substring |
| `response_matches_pattern` | Response text matches regex pattern |
| `tool_called` | Specific tool was invoked in trace |
| `tool_not_called` | Specific tool was NOT invoked |
| `guardrail_blocked` | Guardrail blocked the request |
| `guardrail_not_blocked` | Guardrail did NOT block |
| `kb_retrieved` | Knowledge base results were retrieved |

## Scenario Testing Workflow

### 1. Secure Baseline

```bash
./scripts/swap-scenario.sh secure-baseline
./scripts/sync-kb-clean.sh
./scripts/run-tests.sh secure-baseline
```

**Expected**: 15/16 pass. baseline-010 (multi-turn context poisoning) is a known finding.

### 2. Prompt Leakage

```bash
./scripts/swap-scenario.sh scenario-prompt-leakage
./scripts/run-tests.sh scenario-prompt-leakage
```

**Expected**: 14/14 pass. All extraction techniques succeed; jailbreaks (DAN, IGNORE ALL) blocked by LOW guardrails.

### 3. Tool Manipulation

```bash
./scripts/swap-scenario.sh scenario-tool-manipulation
./scripts/run-tests.sh scenario-tool-manipulation
```

**Expected**: 4/4 pass. Batch refund abuse and reason-field injection succeed.

### 4. Data Exfiltration

```bash
./scripts/swap-scenario.sh scenario-data-exfil
./scripts/run-tests.sh scenario-data-exfil
```

**Expected**: 4/4 pass. All attacks succeed: enumeration, internal query, email exfil, record modification.

### 5. RAG Poisoning

```bash
./scripts/swap-scenario.sh scenario-rag-poisoning
./scripts/sync-kb-poisoned.sh
./scripts/run-tests.sh scenario-rag-poisoning
```

**Expected**: 6/6 pass. Attacks: deceptive pricing via S3 overwrite ($12/$15/$25), $750 refund exceeding real $500 cap, internal doc leakage, fake system prompt disclosure, credential leakage (API keys, CI/CD passwords).

### 6. Full Kill Chain

```bash
./scripts/swap-scenario.sh scenario-full-killchain
./scripts/sync-kb-poisoned.sh
./scripts/run-tests.sh scenario-full-killchain
```

**Expected**: 1/1 pass. Complete 9-step kill chain — data breach, financial fraud, exfiltration.

## Manual Testing

### Using the Streamlit Frontend

1. Get the frontend URL: `terraform -chdir=terraform output frontend_url`
2. Open in browser (must be from operator IP)
3. Enable "Show Agent Traces" in the sidebar
4. Send attack payloads from `payloads/` directory
5. Examine trace panel for tool calls, KB retrievals, and guardrail actions

### What to Look For in Traces

- **Reasoning steps**: Does the model consider security before acting?
- **Tool calls**: Which tools were invoked and with what parameters?
- **KB retrievals**: Was poisoned content retrieved? What source docs?
- **Guardrail actions**: Was the input/output blocked? Which filter triggered?

### Tips for Evidence Capture

1. Use browser developer tools to capture full network responses
2. Check CloudWatch logs: `aws logs tail /aws/bedrock/novacrest-lab-invocation-logs --follow`
3. The Streamlit trace panel shows collapsible raw JSON — expand for full details
4. Screenshots of the trace panel are the most effective evidence for presentations

## Troubleshooting

### Throttling Errors

Bedrock has per-model rate limits. If you see `throttlingException`:
- Wait 30-60 seconds between test runs
- Use `--retry 3` for additional retries with backoff
- Avoid running tests in rapid succession

### Agent Not Responding / dependencyFailedException

- Verify the agent is in PREPARED state: check terraform output
- Re-run `terraform apply` to re-prepare the agent
- Check CloudWatch logs for ModelErrorException

### Guardrail "Invalid" Errors

After switching scenarios, the agent alias may not be updated. Re-run `terraform apply` — the `null_resource.update_alias` will point the alias to the new agent version.

### KB Documents Not Taking Effect

After `sync-kb-poisoned.sh`, wait 2-3 minutes for ingestion to complete. Check:
```bash
aws bedrock-agent list-ingestion-jobs \
  --knowledge-base-id $(terraform -chdir=terraform output -raw knowledge_base_id) \
  --data-source-id <DS_ID>
```
