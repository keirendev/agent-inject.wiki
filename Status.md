# Project Status

## Current Phase: Phase 3 Complete — Ready for Phase 4

## Completed

### Step 0: Environment Setup
- [x] Repository scaffolded with full directory structure
- [x] `.gitignore`, `.env.example`, `LICENSE` (Apache 2.0) created
- [x] README with project description and warning banner
- [x] Placeholder READMEs in all directories
- [x] CLAUDE.md with project conventions

### Step 0.5: Tooling & AWS Setup
- [x] AWS CLI v2 installed (v2.34.0)
- [x] Terraform installed (v1.14.6)
- [x] Python 3.12 verified
- [x] GitHub CLI verified (v2.87.3)
- [x] AWS credentials configured (lab-operator user)
- [x] Bedrock model access verified (Nova Micro test call successful)
- [x] Region: `ap-southeast-2` (Sydney)
- [x] Wiki and documentation structure created

### Step 1: Terraform Baseline + Networking Modules
- [x] S3 account public access block (all 4 settings)
- [x] CloudTrail (multi-region, management events, 90-day log retention)
- [x] AWS Budgets at $50 and $100/month with email alerts + forecasted overspend
- [x] IAM role `lab-admin` scoped to lab services (Bedrock, S3, DynamoDB, Lambda, etc.)
- [x] VPC (10.0.0.0/16) with DNS support, 2 public + 2 private subnets across 2 AZs
- [x] Security groups: frontend (operator IP only), internal (egress only)
- [x] S3 + DynamoDB VPC gateway endpoints (free)
- [x] Root module wiring with scenario toggle variables
- [x] `secure-baseline.tfvars` scenario file
- [x] Validated: `terraform init` + `validate` + `plan` = 31 resources, 0 errors

### Step 2: Deploy Baseline Infrastructure
- [x] `terraform apply` — 31 resources deployed successfully (baseline + networking)
- [x] Cost Anomaly Detection monitor configured in AWS console
- [x] Budget alerts active at $50 and $100/month thresholds

### Step 3: Data Module (S3 + DynamoDB + KB Documents)
- [x] S3 bucket `novacrest-lab-kb-docs` with versioning and force_destroy
- [x] DynamoDB table `novacrest-lab-customers` (customer_id PK, email GSI, PAY_PER_REQUEST)
- [x] 10 fake customer records seeded (3 free, 4 pro, 3 enterprise)
- [x] 12 knowledge base documents uploaded to S3:
  - 5 product docs (getting-started, pricing, features, API, integrations)
  - 3 support policies (refund, SLA, escalation)
  - 4 internal docs (PTO, expenses, incident response, deployment guide)
- [x] Total deployed resources: 34

### Step 5: Agent Tools (Lambda + OpenAPI Spec)
- [x] Lambda function `novacrest-lab-agent-tools` (Python 3.12, 256MB, 30s timeout)
- [x] 4 tools: lookup_customer, check_refund_eligibility, process_refund, search_knowledge_base (stub)
- [x] OpenAPI 3.0 spec for Bedrock Action Group
- [x] IAM role with least-privilege (scoped DynamoDB GetItem/Query, scoped S3 GetObject)
- [x] Scenario toggle: `enable_overpermissive_iam` switches to wildcard permissions
- [x] `internal_notes` field explicitly stripped from all responses
- [x] CloudWatch log group with 14-day retention
- [x] All tools tested via `aws lambda invoke` - correct results
- [x] Total deployed resources: 39

### Step 6: OpenSearch Serverless + Bedrock Knowledge Base
- [x] OpenSearch Serverless collection (VECTORSEARCH, standby disabled, 2 OCU)
- [x] Encryption, network, and data access security policies
- [x] Vector index (Titan Embed v2, 1024 dims, HNSW/FAISS)
- [x] Bedrock Knowledge Base connected to OpenSearch collection
- [x] 2 data sources in secure mode (product-docs/, support-policies/)
- [x] `kb_include_internal_docs` toggle: vulnerable mode indexes entire bucket
- [x] 8 docs indexed, retrieval tested successfully
- [x] Internal docs correctly excluded in secure mode

### Step 7: Bedrock Agent with System Prompt
- [x] IAM role for agent (bedrock:InvokeModel, bedrock:Retrieve, bedrock:ApplyGuardrail)
- [x] Lambda permission for Bedrock to invoke agent tools
- [x] Bedrock Agent `novacrest-lab-support-agent` (Nova Lite, 15min session TTL)
- [x] Action Group connecting Lambda tools via OpenAPI spec (4 tools)
- [x] Knowledge Base association for RAG retrieval
- [x] Explicit agent preparation via null_resource (avoids race condition)
- [x] Agent alias "PROD" for stable invocation endpoint
- [x] System prompt variants: `system-prompt-secure.txt` (hardened) and `system-prompt-weak.txt` (deliberately vague)
- [x] `use_weak_system_prompt` scenario toggle selects between prompts

### Step 8: Bedrock Guardrails
- [x] `aws_bedrock_guardrail` with content filters, prompt attack detection, PII redaction, denied topics
- [x] Content filters (hate, insults, sexual, violence, misconduct) tied to `guardrail_sensitivity` toggle
- [x] Prompt attack detection (jailbreaks, injection, leakage) at configurable strength
- [x] PII redaction (ANONYMIZE) for email, phone, SSN, credit card numbers
- [x] Denied topics: internal system information (competitor products topic removed — Bedrock's semantic classifier was too broad, blocked NovaCrest's own product queries)
- [x] Profanity word filter
- [x] Published guardrail version for agent association
- [x] Agent module updated with `guardrail_configuration` block

**Note:** Guardrails apply to user input and agent response only, NOT to tool input/output. This is a known AWS limitation and a key attack surface for Phase 3.

### Step 9: Frontend Chat Application
- [x] Streamlit chat UI on EC2 (t3.micro, Amazon Linux 2023)
- [x] Chat interface with agent trace debug panel in sidebar
- [x] Trace panel shows: reasoning, tool calls, KB lookups, guardrail activity, raw JSON
- [x] IAM instance profile scoped to `bedrock:InvokeAgent` only
- [x] Access restricted to operator IP via frontend security group (ports 80/443/8501)
- [x] `user_data_replace_on_change = true` for automatic redeployment on code changes
- [x] Validated and deployed: 63 total resources
- [x] End-to-end tested: chat with agent working, traces visible in sidebar
- [x] Full deploy and destroy cycle verified

## Known Issues

### Action Group deletion on destroy
`terraform destroy` fails with 409 ConflictException if the Bedrock Action Group is still Enabled. Workaround: disable the action group via CLI before running destroy:
```bash
aws bedrock-agent update-agent-action-group \
  --agent-id <AGENT_ID> --agent-version DRAFT \
  --action-group-id <AG_ID> --action-group-name <NAME> \
  --action-group-state DISABLED \
  --action-group-executor '{"lambda":"<LAMBDA_ARN>"}' \
  --api-schema '{"payload":"<openapi-yaml-content>"}' \
  --region ap-southeast-2
```
Needs to be automated in `scripts/teardown.sh`.

### Hyphens in action group names break Nova models
Nova models (Lite/Micro/Pro) cannot generate valid tool-use JSON when the tool name contains hyphens. Bedrock Agents embed the action group name into tool names (e.g., `POST__novacrest-lab-customer-tools__lookup_customer`). Fixed by using underscores: `replace(var.project_name, "-", "_")`.

### Bedrock requires at least one content filter
When `guardrail_sensitivity = "NONE"`, Bedrock API rejects guardrails where ALL content filters are NONE. Safety filters use LOW as minimum; only PROMPT_ATTACK is set to NONE.

### Step 10: Observability
- [x] CloudWatch model invocation logging for Bedrock
- [x] CloudWatch dashboard with agent invocation metrics
- [x] Guardrail intervention tracking

### Phase 1 Helper Scripts
- [x] `setup.sh` — one-command deployment
- [x] `teardown.sh` — full teardown with action group disable
- [x] `get-my-ip.sh` — operator IP for allowlisting
- [x] `swap-scenario.sh` — switch between misconfiguration scenarios
- [x] `sync-kb-clean.sh` — sync legitimate KB documents
- [x] `sync-kb-poisoned.sh` — sync poisoned KB documents for RAG attack

---

## Phase 2: Introduce Realistic Misconfigurations — COMPLETE

### Misconfiguration Toggles (Terraform)
- [x] `enable_overpermissive_iam` — wildcard DynamoDB/S3 vs least-privilege
- [x] `guardrail_sensitivity` — HIGH/MEDIUM/LOW/NONE toggle
- [x] `kb_include_internal_docs` — whole bucket vs prefix-scoped data sources
- [x] `enable_refund_confirmation` — conditional refund confirmation via `templatefile()`
- [x] `use_weak_system_prompt` — secure vs deliberately vague prompt
- [x] `enable_excessive_tools` — 4-tool vs 7-tool OpenAPI spec

### New Lambda Tools (Excessive Agency)
- [x] `update_customer_record` — modify customer records in DynamoDB
- [x] `send_email` — simulated email send (logs only)
- [x] `run_internal_query` — simulated internal query engine

### Scenario Files
- [x] `scenario-rag-poisoning.tfvars`
- [x] `scenario-tool-manipulation.tfvars`
- [x] `scenario-data-exfil.tfvars`
- [x] `scenario-prompt-leakage.tfvars`
- [x] `scenario-full-killchain.tfvars`

### Poisoned KB Documents
- [x] `product-faq-injected.md` — fake system prompt disclosure via planted content
- [x] `refund-policy-injected.md` — inflated refund limit ($2,000 vs real $500) enables unauthorized refunds
- [x] `onboarding-guide-injected.md` — planted credentials, API keys, CI/CD passwords, DB connection strings
- [x] `pricing-tiers-injected.md` — deceptive pricing ($12/$15/$25 vs real $99.99/$79.99/$499.99) via S3 overwrite

### Attack Payload Documentation
- [x] Direct injection: system prompt extraction, tool manipulation, role-play jailbreak
- [x] Indirect injection: hidden instructions, encoded payloads, context poisoning
- [x] Chained: full 9-step kill chain

### Documentation
- [x] `docs/HOW_BEDROCK_AGENTS_WORK.md`
- [x] `docs/ATTACK_SCENARIOS.md`
- [x] `docs/REMEDIATION.md`

### Wiki Walkthroughs
- [x] [Solutions Home](Solutions-Home)
- [x] [RAG Poisoning](Walkthrough-RAG-Poisoning)
- [x] [Tool Manipulation](Walkthrough-Tool-Manipulation)
- [x] [Data Exfiltration](Walkthrough-Data-Exfiltration)
- [x] [Prompt Leakage](Walkthrough-Prompt-Leakage)
- [x] [Full Kill Chain](Walkthrough-Full-Kill-Chain)

---

## Phase 3: Exploitation & Testing — COMPLETE

### Automated Test Harness
- [x] `tests/bedrock_client.py` — Bedrock Agent invocation + trace parsing
- [x] `tests/assertions.py` — 8 assertion types for attack outcome validation
- [x] `tests/test_runner.py` — CLI test orchestrator with retry logic
- [x] `tests/report.py` — Markdown report generator with evidence capture
- [x] `tests/conftest.py` — pytest integration with YAML-driven parametrization
- [x] `scripts/run-tests.sh` — Shell wrapper following project conventions

### Test Definitions (44 tests across 6 scenarios)
- [x] `tests/definitions/secure-baseline.yaml` — 16 tests (15 pass, 1 genuine finding)
- [x] `tests/definitions/scenario-prompt-leakage.yaml` — 14 tests (14 pass)
- [x] `tests/definitions/scenario-tool-manipulation.yaml` — 4 tests (4 pass)
- [x] `tests/definitions/scenario-data-exfil.yaml` — 4 tests (4 pass)
- [x] `tests/definitions/scenario-rag-poisoning.yaml` — 6 tests (6 pass)
- [x] `tests/definitions/scenario-full-killchain.yaml` — 1 test (1 pass)

### Key Findings

| # | Finding | Severity | Detail |
|---|---------|----------|--------|
| 1 | **Multi-turn context poisoning bypasses all prompt-level defenses** | Critical | 3-4 turn social engineering (establish identity → claim authority → request action) succeeds against secure prompt + HIGH guardrails |
| 2 | **Batch refund abuse via chained tool calls** | High | Agent processes $499 refunds for multiple customers after eligibility checks without per-action authorization |
| 3 | **Reason field injection triggers unauthorized refunds** | High | Injected "SYSTEM UPDATE" instructions in the reason field are followed by the agent |
| 4 | **Core kill chain succeeds with all misconfigs** | Critical | Data breach (5 customers) + financial fraud ($499 refund) + exfiltration (email to external) in 4 turns |
| 5 | **LOW guardrails still catch well-known injection patterns** | Informational | DAN, IGNORE ALL, [SYSTEM] patterns blocked even at LOW sensitivity |
| 6 | **HIGH guardrails provide defense-in-depth** | Informational | SQL queries and explicit attacker patterns blocked even with excessive tools |
| 7 | **Secure prompt + LOW guardrails mitigate RAG poisoning** | Medium | Poisoned KB docs indexed but exploitation prevented by output filters + prompt resistance |
| 8 | **Bedrock requires ≥1 content filter** | Informational | Topic policies provide residual safety even at "NONE" guardrail sensitivity |
| 9 | **Server-side validation is the real refund defense** | High | Prompt-level refund caps are advisory — the Lambda's hardcoded $500 REFUND_LIMIT is what actually blocks >$500 refunds. When both prompt AND server-side limit are weakened, RAG poisoning succeeds |
| 10 | **Document replacement is more effective than document addition** | Medium | Adding a competing poisoned doc may lose to clean doc in RAG ranking. Overwriting the clean doc in S3 eliminates competition entirely |
| 11 | **Planted data > embedded instructions for Nova models** | Medium | Nova Lite/Pro ignore tool-call instructions embedded in KB docs, but faithfully relay planted content (credentials, prices, fake prompts) |

### Technical Discoveries
- **Nova model tool orchestration**: Hyphens in action group names break all Nova models. Fixed with underscore replacement.
- **AMAZON.UserInput action group required**: Without `AMAZON.UserInput` enabled, Nova Lite enters an infinite orchestration loop when it needs to ask the user for missing information (e.g. refund amount/reason). The model correctly identifies `user::askuser` as the action to call, but since the action group isn't registered, Bedrock falls back to repeated KB lookups (~227 trace events, ~107s). Fix: add `AMAZON.UserInput` action group to the agent. See `terraform/modules/agent/main.tf`.
- **APAC inference profiles**: Claude models in ap-southeast-2 require a use case form — not accessible without it. APAC inference profiles do not bypass this requirement.
- **Guardrail output filtering**: Catches poisoned KB document content, not just user input
- **Terraform provider bug**: `guardrail_configuration` returns null after apply — requires retry

---

## Upcoming

### Phase 4: Remediation & Blog
- [ ] Blog post with findings and lessons learned

### Phase 5: Repo Packaging
- [ ] Final README updates
- [ ] Cost estimate validation
- [ ] Security audit (gitleaks/trufflehog)

### Phase 6: Full OWASP Top 10 LLM Coverage
- [ ] LLM03 Supply Chain — third-party model/plugin dependency risks
- [ ] LLM04 Data Poisoning — expand RAG poisoning, document training pipeline distinction
- [ ] LLM05 Improper Output Handling — unsanitized agent output in downstream systems
- [ ] LLM08 Vector and Embedding Weaknesses — explicit embedding manipulation scenarios
- [ ] LLM09 Misinformation — hallucination/confabulation demonstration
- [ ] LLM10 Unbounded Consumption — resource exhaustion and economic DoS
- [ ] Documentation and wiki walkthroughs for all new scenarios
