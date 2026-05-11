# devops-cicd-action-get-aws-secret

A GitHub composite action that configures AWS credentials via OIDC and retrieves a secret value from AWS Secrets Manager.

## Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| `environment` | ✅ Yes | | Deployment environment — must be `dev`, `qa`, or `prod` |
| `aws-account` | ✅ Yes | | AWS Account ID that holds the secret (e.g. `975049963000` for pre-prod, `905418448690` for prod) |
| `aws-region` | No | `us-east-1` | AWS region where the secret is stored |
| `secret-name` | ✅ Yes | | Name or ARN of the secret in AWS Secrets Manager (e.g. `CSF_ENCRYPT_KEY`) |

## Outputs

| Output | Description |
|---|---|
| `secret-value` | The secret value retrieved from AWS Secrets Manager (automatically masked in logs) |

## Prerequisites

The calling workflow must have the `id-token: write` permission to allow OIDC authentication with AWS.

## Usage

```yaml
jobs:
  example:
    runs-on: ubuntu-latest
    permissions:
      id-token: write
      contents: read
    steps:
      - uses: actions/checkout@v4

      # Pre-prod example
      - name: Get CSF Encrypt Key (pre-prod)
        id: csf-key
        uses: SubaruOfAmerica/devops-cicd-action-get-aws-secret@v1
        with:
          environment: 'qa'
          aws-account: '975049963000'
          aws-region: 'us-east-1'
          secret-name: 'CSF_ENCRYPT_KEY'

      # Prod example
      - name: Get Server Private Key (prod)
        id: server-key
        uses: SubaruOfAmerica/devops-cicd-action-get-aws-secret@v1
        with:
          environment: 'prod'
          aws-account: '905418448690'
          aws-region: 'us-east-1'
          secret-name: 'SERVER_PRIVATE_KEY'

      - name: Use the secret
        env:
          MY_SECRET: ${{ steps.csf-key.outputs.secret-value }}
        run: |
          # Use $MY_SECRET — never echo or print it directly
          echo "Secret retrieved successfully"
```

> **Note:** The secret value is automatically masked (`::add-mask::`) in GitHub Actions logs. Always access it via `steps.<id>.outputs.secret-value` and assign to an `env` variable rather than echoing inline.

## Account Reference

| Environment | AWS Account ID |
|---|---|
| `dev` / `qa` (pre-prod) | `975049963000` |
| `prod` | `905418448690` |

## Contributing

This project uses [semantic-release](https://github.com/semantic-release/semantic-release) and [conventional commits](https://github.com/semantic-release/semantic-release/#commit-message-format) to automate releases.

| Commit message | Release type |
|---|---|
| `fix: <message>` | Patch Release |
| `feat: <message>` | Minor (Feature) Release |
| `BREAKING CHANGE: <message>` | Major Breaking Release |

Once merged to `main`, the [release workflow](.github/workflows/release.yml) will calculate the next version and publish a new GitHub Release.

## Dependency Updates

Dependabot is configured to keep GitHub Actions dependencies up to date on a weekly schedule.
