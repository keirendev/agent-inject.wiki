# Project Status

## Current Phase: Phase 1 — Build the Secure Baseline Environment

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

## In Progress

### Step 2: Terraform Baseline Module
- [ ] CloudTrail configuration
- [ ] Billing alarms ($50 and $100 thresholds)
- [ ] S3 block public access (account level)
- [ ] VPC with public/private subnets
- [ ] IAM roles (lab-admin)
- [ ] Security groups (operator IP allowlisting)

## Upcoming

### Phase 1 (remaining)
- [ ] Step 3: S3 bucket + DynamoDB table + fake data
- [ ] Step 4: Knowledge base documents (clean)
- [ ] Step 5: Lambda function with tools + OpenAPI spec
- [ ] Step 6: OpenSearch Serverless + Bedrock Knowledge Base
- [ ] Step 7: Bedrock Agent with system prompt
- [ ] Step 8: Bedrock Guardrails
- [ ] Step 9: Frontend chat application
- [ ] Step 10: Observability (logging, dashboard)
- [ ] Step 11: Root Terraform module wiring
- [ ] Step 12: Helper scripts
- [ ] Step 13: End-to-end verification

### Phase 2: Misconfigurations
- [ ] Overly permissive Lambda IAM role
- [ ] Guardrail sensitivity reduced
- [ ] Knowledge Base includes internal docs
- [ ] No user confirmation on refunds
- [ ] Weak system prompt
- [ ] Excessive agent tools

### Phase 3: Exploitation & Testing
- [ ] Baseline testing (secure config)
- [ ] Indirect prompt injection via poisoned KB
- [ ] Tool parameter manipulation
- [ ] Data exfiltration via agent
- [ ] System prompt extraction
- [ ] Full kill chain

### Phase 4: Remediation & Blog
- [ ] Remediation documentation
- [ ] Blog post

### Phase 5: Repo Packaging
- [ ] Final README
- [ ] Cost estimate
- [ ] Security audit (gitleaks/trufflehog)
