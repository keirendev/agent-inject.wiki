# NovaCrest AI Security Lab

An open-source AI agent security training range built on AWS Bedrock Agents.

## Quick Navigation

- [[Setup Guide|Setup]] — Install tools, configure AWS, clone the repo
- [[Architecture|Architecture]] — System design, data flow, trust boundaries
- [[Project Status|Status]] — What's built, what's next
- [[Attack Scenarios|Attack-Scenarios]] — Scenario setup and overview
- [[Remediation|Remediation]] — Fix-by-fix breakdown for each vulnerability
- [[Solutions & Walkthroughs|Solutions-Home]] — Step-by-step exploit guides for each scenario
- [[Testing Guide|Testing-Guide]] — Automated test harness and manual testing instructions

## What Is This?

This project builds a realistic mock company environment ("NovaCrest Solutions") that uses AI agents (Amazon Bedrock Agents) for customer support. The environment is:

1. **Deployed securely** — a production-like baseline with proper guardrails
2. **Deliberately misconfigured** — simulating common real-world mistakes
3. **Exploited** — demonstrating prompt injection and other agentic AI attacks

Use it to learn about agentic AI security, practice offensive techniques in a safe lab, or train your team on the risks of deploying AI agents without proper guardrails.

## Important Warnings

> **This deploys intentionally vulnerable infrastructure into your AWS account.**
> - Use a **dedicated AWS account** — never your production account
> - Understand the costs (~$6/day while running, see [COST_ESTIMATE.md](https://github.com/keirendev/agent-inject/blob/main/COST_ESTIMATE.md))
> - **Tear down the environment when done** to stop charges

## Key References

- [OWASP Top 10 for LLM Applications 2025](https://owasp.org/www-project-top-10-for-large-language-model-applications/)
- [OWASP Top 10 for Agentic Applications](https://genai.owasp.org/)
- [AWS: Securing Bedrock Agents Against Indirect Prompt Injection](https://aws.amazon.com/blogs/machine-learning/securing-amazon-bedrock-agents-a-guide-to-safeguarding-against-indirect-prompt-injections/)
