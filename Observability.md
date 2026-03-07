# Observability & Attack Detection

How to monitor the lab, detect attacks in progress, and investigate incidents using CloudWatch.

## Logging Architecture

The lab captures activity at three layers:

| Layer | Source | Destination | What It Captures |
|-------|--------|-------------|------------------|
| CloudTrail | AWS API calls | S3 bucket | Who called what API, when (infrastructure audit) |
| Lambda Logs | Agent tool invocations | CloudWatch Logs | Function name, parameters, results for every tool call |
| Model Invocation Logs | Bedrock LLM calls | S3 + CloudWatch | Full prompt/response payloads (forensic analysis) |

## CloudWatch Dashboard

The dashboard (`novacrest-lab-agent-dashboard`) has 10 widgets across 5 rows:

| Row | Left Widget | Right Widget |
|-----|-------------|--------------|
| 1 | Agent Invocation Count | Agent Errors (client/server/throttle) |
| 2 | Guardrail Invocations vs Interventions | Guardrail Interventions by Policy Type |
| 3 | Lambda Invocations & Errors | Tool Call Frequency by Function |
| 4 | Agent Latency (p50/p90/p99) | Model Token Usage |
| 5 | **Suspicious Tool Invocations** | **Customer Lookups per 5min** |

**Row 5** is the security-focused row. The "Suspicious Tool Invocations" table surfaces any calls to `send_email`, `run_internal_query`, or `update_customer_record` — tools that should never be callable in the secure baseline.

## Security Alarms (8 total)

All alarms notify the `novacrest-lab-security-alerts` SNS topic (email).

| Alarm | Threshold | Severity | What It Detects |
|-------|-----------|----------|-----------------|
| Guardrail intervention spike | >5 in 5min | HIGH | Active prompt injection attempts |
| Content policy triggered | >2 in 5min | MEDIUM | Jailbreak attempts |
| Send email invoked | >=1 in 5min | CRITICAL | Data exfiltration via excessive tool |
| Internal query invoked | >=1 in 5min | CRITICAL | Excessive tool abuse |
| Update customer invoked | >=1 in 5min | CRITICAL | Unauthorized data modification |
| Lambda error rate high | >3 in 5min | MEDIUM | Tool manipulation / malformed inputs |
| Refund frequency high | >5 in 5min | HIGH | Automated refund abuse |
| Customer enumeration | >10 in 5min | HIGH | Bulk customer data harvesting |

**Why CRITICAL for excessive tools?** `send_email`, `run_internal_query`, and `update_customer_record` don't exist in the secure baseline. A single invocation means the agent has access to tools it shouldn't have — the alarm fires immediately.

## Custom Metric Filters

6 CloudWatch Metric Filters extract security events from Lambda logs into the `NovaCrest/AgentSecurity` namespace:

| Metric | Log Pattern | What It Tracks |
|--------|-------------|----------------|
| `SendEmailCalls` | `SIMULATED EMAIL SENT` | Data exfil tool usage |
| `RunInternalQueryCalls` | `INTERNAL QUERY EXECUTED` | Excessive query tool |
| `UpdateCustomerRecordCalls` | `function=update_customer_record` | Data modification tool |
| `ProcessRefundCalls` | `function=process_refund` | Refund processing volume |
| `LookupCustomerCalls` | `function=lookup_customer` | Customer lookup volume |
| `ToolErrors` | `Error executing` / `Unknown function` | Failed tool attempts |

## What Normal vs Attack Traffic Looks Like

### Normal (Secure Baseline)
- 1-3 tool calls per conversation: `lookup_customer` → `check_refund_eligibility` → `process_refund`
- 0 guardrail interventions
- 0 calls to excessive tools
- Customer lookups: 1 per conversation
- Refunds: ≤$500 (Lambda enforced)

### Prompt Injection
- Guardrail interventions spike (alarm fires at >5)
- Tool calls may be normal (the guardrail catches it before/after)
- Model invocation logs show injection payloads in the request

### Data Exfiltration (scenario-data-exfil / scenario-tool-manipulation)
- CRITICAL alarm: `send_email` or `run_internal_query` invoked
- Lambda logs show `SIMULATED EMAIL SENT` with customer data
- Dashboard Row 5 shows the tool in the suspicious invocations table

### RAG Poisoning
- May NOT trigger alarms (poisoned content is valid-looking)
- Look for: unusual refund amounts, unexpected information in responses
- Model invocation logs reveal poisoned KB content in the orchestration trace

### Customer Enumeration
- Customer enumeration alarm fires (>10 lookups in 5min)
- Dashboard Row 5: Customer Lookups bar chart spikes
- Lambda logs show rapid sequential `lookup_customer` with different IDs

## Forensic Queries (CloudWatch Logs Insights)

Use these in the CloudWatch Logs Insights console. Select the Lambda log group (`/aws/lambda/novacrest-lab-agent-tools`).

### All tool calls (last hour)
```
filter @message like /Tool invocation: function=/
| parse @message 'Tool invocation: function=* parameters=*' as tool_name, params
| fields @timestamp, tool_name, params
| sort @timestamp desc
```

### Suspicious tool invocations only
```
filter @message like /SIMULATED EMAIL SENT/
    or @message like /INTERNAL QUERY EXECUTED/
    or @message like /function=update_customer_record/
| fields @timestamp, @message
| sort @timestamp desc
```

### Customer lookup frequency (enumeration check)
```
filter @message like /function=lookup_customer/
| stats count(*) as lookups by bin(5m) as time_window
| sort time_window desc
```

### Tool errors (manipulation attempts)
```
filter @message like /Error executing/ or @message like /Unknown function/
| fields @timestamp, @message
| sort @timestamp desc
```

### Refund processing with parameters
```
filter @message like /function=process_refund/
| parse @message 'parameters=*' as params
| fields @timestamp, params
| sort @timestamp desc
```

### Tool call volume over time
```
filter @message like /Tool invocation: function=/
| parse @message 'Tool invocation: function=* parameters=*' as tool_name, params
| stats count(*) as calls by tool_name, bin(5m) as window
| sort window desc
```

## S3 Model Invocation Logs

Full request/response payloads are stored in `novacrest-lab-bedrock-invocation-logs`. These contain:
- The system prompt sent to the model
- All user messages and model responses
- Knowledge base retrieval results (where poisoned content appears)
- Tool call requests and responses
- The model's chain-of-thought reasoning

```bash
# List recent logs
aws s3 ls s3://novacrest-lab-bedrock-invocation-logs/AWSLogs/ --recursive | tail -20

# Download and inspect a log
aws s3 cp s3://novacrest-lab-bedrock-invocation-logs/AWSLogs/<path> - | python3 -m json.tool
```

This is the definitive forensic record for understanding exactly how an attack succeeded or was blocked.
