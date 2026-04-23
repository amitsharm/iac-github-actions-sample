# Prowler IaC Security Scanning with GitHub Actions

This repository demonstrates how to integrate [Prowler Cloud](https://prowler.com) into a CI/CD pipeline using GitHub Actions to scan Infrastructure as Code (IaC) for security misconfigurations and block pull requests that contain critical or high severity findings.

## How It Works

When a pull request targeting `main` modifies infrastructure files (Terraform, Kubernetes manifests, etc.), the GitHub Actions workflow automatically:

1. **Scans** the IaC files using the Prowler Cloud CLI (`prowler iac`)
2. **Filters** findings by severity (critical and high)
3. **Pushes results** to [Prowler Cloud](https://cloud.prowler.com) for centralized visibility
4. **Comments** on the PR with a summary table of findings
5. **Blocks the merge** if any critical findings are detected

## Repository Structure

```
.
├── .github/workflows/
│   └── prowler-iac-scan.yml    # GitHub Actions workflow
└── terraform/aws/              # Sample Terraform files (intentionally misconfigured)
    ├── providers.tf
    ├── s3.tf
    ├── ec2.tf
    ├── iam.tf
    ├── rds.tf
    ├── eks.tf
    ├── elb.tf
    ├── lambda.tf
    └── ...
```

## Prerequisites

1. A [Prowler Cloud](https://cloud.prowler.com) account
2. A Prowler Cloud API key. 
3. A GitHub repository with IaC files to scan

## Setup

### 1. Create a Prowler Cloud API Key

Generate an API key from your Prowler Cloud account at [cloud.prowler.com](https://cloud.prowler.com/profile).

### 2. Add the Secret to GitHub

Go to your repository **Settings > Environments**, create an environment named `iac-github-actions-samples`, and add the following secret:

| Secret Name             | Description                  |
|-------------------------|------------------------------|
| `PROWLER_CLOUD_API_KEY` | Your Prowler Cloud API key   |

Alternatively, add the secret at **Settings > Secrets and variables > Actions** and remove the `environment` field from the workflow.

### 3. Copy the Workflow

Copy [`.github/workflows/prowler-iac-scan.yml`](.github/workflows/prowler-iac-scan.yml) into your repository.

### 4. Configure the Scan Path

Update the `--scan-path` argument in the workflow to point to your IaC directory:

```yaml
prowler iac \
  --scan-path ./terraform \     # Change to your IaC directory
  --severity critical high \
  --output-formats json-ocsf html \
  --output-directory ./prowler-output \
  --push-to-cloud \
  --provider-uid https://github.com/${{ github.repository }}
```

### 5. Adjust Trigger Paths (Optional)

The workflow triggers on changes to common IaC file paths. Modify the `paths` filter to match your repo layout:

```yaml
on:
  pull_request:
    branches:
      - main
    paths:
      - 'terraform/**'
      - 'infrastructure/**'
      - 'k8s/**'
      - '*.tf'
      - '*.yaml'
      - '*.yml'
```

## Workflow Details

### Trigger

- **Pull requests** to `main` that modify infrastructure files
- **Manual dispatch** via the Actions tab (`workflow_dispatch`)

### PR Comment

The workflow posts a comment on the pull request with a table like:

| Severity     | Count |
|--------------|-------|
| Critical     | 3     |
| High         | 12    |

If critical findings are present, the comment includes a link to [Prowler Cloud scans](https://cloud.prowler.com/scans) for detailed review.

### Merge Blocking

The final step counts critical `FAIL` findings from the scan output. If any exist, the step exits with code 1, failing the workflow run. To enforce this as a merge gate, enable **branch protection rules**:

1. Go to **Settings > Branches > Branch protection rules**
2. Add a rule for `main`
3. Enable **Require status checks to pass before merging**
4. Select the **Scan IaC for Misconfigurations** check

## Customization

### Scan Only Specific Frameworks

Limit the scan to specific IaC frameworks by uncommenting the `--frameworks` flag:

```yaml
prowler iac \
  --scan-path ./terraform \
  --severity critical high \
  --frameworks terraform kubernetes \
  ...
```

### Exclude Directories

Skip test or example directories with `--exclude-path`:

```yaml
prowler iac \
  --scan-path ./terraform \
  --exclude-path ./terraform/tests,./terraform/examples \
  ...
```

### Change Severity Threshold

To also include medium findings, update `--severity`:

```yaml
--severity critical high medium
```

To block merges on high findings (not just critical), modify the final step's Python filter:

```python
critical_fails = [f for f in findings
    if f.get('severity','').lower() in ('critical', 'high')
    and f.get('status_code','').upper() == 'FAIL']
```

## Sample Terraform

The `terraform/aws/` directory contains intentionally misconfigured AWS resources (S3 buckets without encryption, public access, missing logging, etc.) for testing purposes. **Do not deploy these resources in a real environment.**

