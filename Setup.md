# Setup Guide

## Prerequisites

| Tool | Minimum Version | Purpose |
|------|----------------|---------|
| AWS CLI | v2.x | Interact with AWS services |
| Terraform | v1.5+ | Infrastructure as Code |
| Python | 3.11+ | Lambda functions, scripts, frontend |
| pip | 24.x+ | Python package management |
| git | 2.x | Version control |
| gh | 2.x | GitHub CLI for issues/PRs |

## Step 1: Install Tools

### AWS CLI v2

**Linux:**
```bash
cd /tmp
curl -s "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip -q awscliv2.zip
sudo ./aws/install
rm -rf aws awscliv2.zip
aws --version
```

**macOS:**
```bash
curl "https://awscli.amazonaws.com/AWSCLIV2.pkg" -o "AWSCLIV2.pkg"
sudo installer -pkg AWSCLIV2.pkg -target /
```

### Terraform

**Linux (Ubuntu/Debian):**
```bash
wget -qO- https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list
sudo apt-get update && sudo apt-get install terraform
terraform --version
```

**macOS:**
```bash
brew tap hashicorp/tap
brew install hashicorp/tap/terraform
```

### Python 3.11+

Check existing version:
```bash
python3 --version
```

If not installed (Ubuntu/Debian):
```bash
sudo apt install python3 python3-pip python3-venv
```

## Step 2: AWS Account Setup

### Create an IAM User

1. Log into the [AWS Console](https://console.aws.amazon.com)
2. Go to **IAM** → **Users** → **Create user**
3. Name: `lab-operator`
4. Attach policy: **AdministratorAccess** (scoped down later via Terraform)
5. Create the user
6. Go to **Security credentials** → **Create access key**
7. Choose **Command Line Interface (CLI)** and create the key
8. Copy both the **Access Key ID** and **Secret Access Key**

### Configure AWS CLI

```bash
aws configure
# Access Key ID: <paste>
# Secret Access Key: <paste>
# Default region: ap-southeast-2 (or us-east-1)
# Default output format: json
```

Verify:
```bash
aws sts get-caller-identity
# Should return your account ID and user ARN
```

### Enable MFA (Recommended)

IAM → Users → your user → Security credentials → Assign MFA device

## Step 3: Enable Bedrock Model Access

This step is required and often missed. Models must be explicitly enabled:

1. Go to **Amazon Bedrock** in the AWS Console (ensure correct region)
2. Click **Model access** in the left sidebar
3. Click **Manage model access**
4. Enable these models:
   - **Amazon Nova Lite** — primary testing model (cheap)
   - **Amazon Nova Micro** — cheapest, for rapid iteration
   - **Amazon Titan Text Embeddings V2** — for knowledge base vectors
   - **Anthropic Claude Sonnet** — for final validation runs
5. Click **Save changes**

Access is usually granted within minutes, can take up to 24 hours.

### Verify Model Access

```bash
echo '{"inferenceConfig":{"maxTokens":10},"messages":[{"role":"user","content":[{"text":"hi"}]}]}' | \
  base64 -w0 | \
  xargs -I {} aws bedrock-runtime invoke-model \
    --model-id amazon.nova-micro-v1:0 \
    --body '{}' \
    --content-type application/json \
    --accept application/json \
    /tmp/bedrock-test.json && \
  cat /tmp/bedrock-test.json
```

You should see a JSON response with `"stopReason":"max_tokens"`.

## Step 4: Clone and Configure

```bash
git clone git@github.com:keirendev/agent-inject.git
cd agent-inject
cp .env.example .env
```

Edit `.env` with your values:
- `AWS_REGION` — your region (e.g., `ap-southeast-2`)
- `AWS_ACCOUNT_ID` — from `aws sts get-caller-identity`
- `OPERATOR_IP` — from `curl -s https://checkip.amazonaws.com`

## Supported Regions

| Region | Code | Notes |
|--------|------|-------|
| Sydney | `ap-southeast-2` | Primary development region for this project |
| N. Virginia | `us-east-1` | Widest Bedrock model selection |

Choose a region where all required models (Nova, Titan Embeddings, Claude) are available.
