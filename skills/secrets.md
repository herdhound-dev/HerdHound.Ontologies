---
name: secrets
description: How agents handle secrets and credentials. Use whenever configuration, environment variables, keys, certificates, tokens, connection strings or cloud logins are involved, and when a HerdHound secrets rule blocks an action.
---

# Secrets

**A secret that has entered the transcript, a log or git history is leaked.** Tell the user so they can rotate it.

## Never
- **Read, write or search secret files:**
  - `.env`, `.env.local`, `.env.production` and other env files with real values
  - keys and certificates: `*.pfx`, `*.pem`, `*.key`, `id_rsa`
  - tool credential stores: `~/.ssh`, `~/.aws/credentials`, `~/.azure`, gcloud config, `~/.kube/config`, `~/.docker/config.json`, `.git-credentials`, `.netrc`, .NET UserSecrets
- **Print secrets:**
  - cloud CLIs: `az account get-access-token`, `az … keys list`, `show-connection-string`, `az keyvault secret show`, `Get-AzAccessToken`, `aws secretsmanager get-secret-value`, `gcloud auth print-access-token`
  - Kubernetes: `kubectl get secret -o yaml`, `kubectl config view --raw`
  - other tools: `gh auth token`, `dotnet user-secrets list`
  - environment: `printenv`, `env`, `Get-ChildItem env:`, `echo $TOKEN`
- **Commit secrets:** `git add .env`, `git add *.pem`, or `git add -f` to get around `.gitignore`.
- **Log secret values:** passwords, tokens, keys, connection strings or Authorization headers in log, print or console calls.

## Instead
- **Config:** keep a committed `.env.example` (or `appsettings.Development.json`) with variable names and placeholders. Ask the user which values are set.
- **At run time:** read from environment variables, Key Vault / Secrets Manager / Secret Manager, .NET user-secrets or mounted files. Prefer **managed identity / workload identity** over keys and connection strings.
- **CLIs:** let the tool authenticate itself (`az login`, `aws sso login`, `gcloud auth login`, `DefaultAzureCredential`). Don't pass tokens around.
- **Logging:** log that a value is present, or a redacted form (last 4 characters). Configure redaction in the logger (Serilog destructuring policies, pino `redact`, logging filters).
- Literal secrets in code and IaC are blocked by the IaC ontology. Use `@secure()` / `sensitive = true` parameters and secret-store references.
