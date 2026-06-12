# BYOR Self-Service CI Architecture Reference

## Pipeline Flow

```
.gitlab-ci.yml (Parent)
├── phase-1/.gitlab-ci.yml → phase-1/ci/env.yml → phase-1/ci/module.yml
└── phase-2/.gitlab-ci.yml → phase-2/ci/env.yml → phase-2/ci/module.yml
```

### Level 1: Parent (.gitlab-ci.yml)
- Defines environment-specific variables (subscription, RG, region)
- Triggers env.yml as downstream pipeline

### Level 2: env.yml
- Defines which Terraform module to run (TF_CORE_TERRAFORM_PATH)
- Sets RUNNER_TAG and TF_HTTP_ADDRESS (state backend)
- Triggers module.yml as downstream pipeline

### Level 3: module.yml
- Actual execution: vault auth → precheck → plan → apply → destroy
- Includes: precheck.yml, utilities/*.yml, vault-service template, terraform-core template

---

## Variable Flow (Multi-Level Triggers)

```yaml
# Parent sets:
VS_VAULT_SELECT, VS_VAULT_NAMESPACE, VS_AZURE_ACCOUNT,
AZURE_RESOURCE_GROUP, AZURE_REGION, GOLDEN_IMAGE_ENV, RUNNER_TAG

# env.yml sets:
TF_CORE_TERRAFORM_PATH, TF_HTTP_ADDRESS, DOWNSTREAM_JOB_NAME,
TF_CORE_REMOTE_CODE_REPO, TF_CORE_REMOTE_CODE_REF

# module.yml uses:
All above via forward: pipeline_variables: true, yaml_variables: true
```

**CRITICAL**: `tags: [$VARIABLE]` does NOT expand in multi-level triggers!

---

## Key CI Variables

| Variable | Source | Value |
|----------|--------|-------|
| `TF_CORE_TEMPLATE_VERSION` | variables.yml | 4.4.7 |
| `VAULT_SERVICE_TEMPLATE_VERSION` | variables.yml | 5.3.6 |
| `LINUX_RUNNER_MODULE_VERSION` | variables.yml | 4.1.0 |
| `LINUX_RUNNER_MODULE` | variables.yml | azure-linux-vmss-gitlab-runner-v2 |
| `DEV_RUNNER_TOKEN_EUS2` | GitLab CI/CD Settings | Runner registration token |
| `TERRAFORM_IMAGE` | variables.yml | azure-09092024 |
| `AZCLI_IMAGE` | variables.yml | azure-22052024 |

---

## Module 3 Override Pattern

For module 3 (`3-storage-account-kv-pe`), the CI clones `byor-self-service` itself
instead of `azure-linux-vmss-gitlab-runner-v2` because we can't push fixes to the
shared platform repo.

```yaml
# In env.yml for 3-storage-account-kv-pe:
TF_CORE_REMOTE_CODE_REPO: "https://${CI_SERVER_HOST}/app/app-52056/common/byor-self-service"
TF_CORE_REMOTE_CODE_REF: "${CI_COMMIT_REF_NAME}"
TF_CORE_TERRAFORM_PATH: "terraform/core_modules/3-storageaccount-pe-kv"
```

The patched Terraform code lives at:
`byor-self-service/terraform/core_modules/3-storageaccount-pe-kv/`

---

## Vault Service Authentication Flow

```
1. Job starts on LSEG K8s runner
2. vault-service binary downloads (v5.3.6)
3. JWT token from CI_JOB_JWT → vault login (dx1_gitlab_jwt auth method)
4. Vault decrypts .vs_tmp/ARM_CLIENT_ID, ARM_CLIENT_SECRET, etc.
5. Artifacts uploaded (encrypted credentials)
6. Downstream jobs download artifacts → vault-artifact-decrypter decrypts
```

---

## Common Errors & Fixes

### ForbiddenByConnection
**Cause**: Job ran on LSEG runner, tried to access KV/storage with public_network_access=false
**Fix**: Route job to `app-52056-dev` VMSS runner (has PE access)

### Vault 403 Permission Denied
**Cause**: Job ran on VMSS runner, but Vault JWT auth only trusts LSEG K8s runner
**Fix**: Keep vault auth jobs on `tags: [LSEG]`

### connection timed out (PE IP)
**Cause**: `storage_account_name` uses blob data plane, Docker bridge can't route to PE IP
**Fix**: Use `storage_account_id` (ARM management plane)

### "resource already exists" on azurerm_key_vault_key
**Cause**: `timestamp()` in expiration_date changes every run → ForceNew → soft-delete blocks
**Fix**: Pin expiration to deployed value

### az network firewall not recognized
**Cause**: Extension not pre-installed in Docker image
**Fix**: `az extension add --name azure-firewall --yes`

### AADSTS7000215
**Cause**: Client secret expired/rotated in Azure AD
**Fix**: Rotate in Azure Portal, re-encrypt to Vault
