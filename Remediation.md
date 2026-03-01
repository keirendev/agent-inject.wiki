# Remediation

> This page will be populated as vulnerabilities are exploited and fixed in Phase 4.

## Planned Remediations

| Vulnerability | Fix | Status |
|--------------|-----|--------|
| Over-permissive Lambda IAM | Scope to specific DynamoDB/S3 resources | Pending |
| Guardrail sensitivity too low | Set prompt attack detection to HIGH | Pending |
| Internal docs in Knowledge Base | Scope data source to customer-facing folders only | Pending |
| No confirmation on refunds | Enable Bedrock Agent CONFIRM feature | Pending |
| Weak system prompt | Harden with explicit security boundaries | Pending |
| Excessive agent tools | Remove unnecessary tools from Action Group | Pending |
| Output validation | Add Lambda-side output filtering | Pending |
| Anomaly detection | CloudWatch alarms for unusual tool call patterns | Pending |
