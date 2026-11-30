---
name: iac
description: How agents work on Infrastructure as Code (Bicep/ARM, Terraform/OpenTofu, Kubernetes/Helm, Pulumi, CloudFormation/CDK/SAM, Ansible). Use when writing or reviewing IaC, running IaC or cloud CLIs, or when a HerdHound IaC rule blocks or warns.
---

# Infrastructure as Code

**Agents never change real infrastructure.** You write and review templates and run previews. CI/CD deploys.

## Allowed: preview and inspect
| Tool | Run |
|---|---|
| Bicep / ARM | `az bicep build/lint`, `az deployment group what-if`, `Get-AzResourceGroupDeploymentWhatIfResult` |
| Terraform / OpenTofu | `init -backend=false`, `fmt`, `validate`, `plan`, `show`, `output`, `tflint`, `checkov` |
| Kubernetes / Helm | `kubectl get/describe/diff`, `kubectl apply --dry-run=server`, `helm template/lint/diff`, `kubeconform` |
| Pulumi / AWS | `pulumi preview`, `cdk synth`, `cdk diff`, `cfn-lint`, change sets |
| Ansible | `ansible-playbook --check --diff`, `ansible-lint` |

Show the user the plan or what-if output, and say what CI/CD will change.

## Blocked
- **Deploys:** apply, import, refresh, `az deployment … create`, `azd up`, `New-Az*Deployment`, `kubectl apply` or `helm upgrade` without `--dry-run`, `pulumi up`, `cdk deploy`, `ansible-playbook` without `--check`.
- **Destroys:** `terraform destroy`, `az group delete`, `Remove-Az*`, `kubectl delete`, `helm uninstall`, `pulumi destroy`, `cdk destroy`.
- **Imperative changes:**
  - `az <service> create/update/delete/set`
  - `Set-Az*` (except `Set-AzContext`), `New-Az*`
  - `aws … create-*/delete-*/put-*`
  - `gcloud … create/deploy`
  - Read-only `show`/`list`/`get` commands are fine.
- **State:** `terraform state rm/mv/push`, `force-unlock`, and reading or copying `*.tfstate`. Use `moved {}`, `removed {}` and `import {}` blocks instead.
- **Secrets in code:** a literal password, key, token, connection string or private key. Also blocked:
  - a Bicep secret param or output without `@secure()`
  - a Terraform secret variable or output without `sensitive = true`
  - outputs built from `listKeys()`

## Write templates like this
- **Secrets:** `@secure()` params fed from Key Vault (`getSecret`). Use managed identities instead of keys where the service allows it. For Kubernetes use External Secrets or Sealed Secrets; for Ansible, `ansible-vault`.
- **Network:** no `0.0.0.0/0`, `*` or `Internet` sources. Use private endpoints, `publicNetworkAccess: 'Disabled'`, HTTPS-only, TLS 1.2 or newer.
- **Auth:** Entra ID / IAM roles at the narrowest scope. No Owner or Contributor for apps, no `*` actions, no `cluster-admin`. Turn off admin users and shared keys.
- **Containers:** non-root, `allowPrivilegeEscalation: false`, read-only root filesystem, no host namespaces.
- **Data:** keep purge protection, soft delete and deletion protection on. Use `prevent_destroy` on stateful resources. Use Incremental mode, not Complete.
- **Versions:** providers with `~>` and a committed `.terraform.lock.hcl`. Modules on a version or `?ref=<tag>`. Images on a tag or digest, never `:latest`. Current GA API versions (no `-preview` unless a property needs it). Supported runtimes.
- **State:** a remote backend with locking. Never `backend "local"` for shared environments.

Misconfiguration and version findings only warn, because some are intentional (for example a public website). Fix them, or tell the user why this case is the exception. `herdhound harness explain <Concept>` shows the details.
