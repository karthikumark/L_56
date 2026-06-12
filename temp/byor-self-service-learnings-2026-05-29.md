# BYOR Self-Service Pipeline Fix - Learnings (2026-05-29)

## Project Context
- **Repo**: `app/app-52056/common/byor-self-service`
- **Branch**: `feature_dev`
- **Pipeline type**: Multi-level trigger (parent → env.yml → module.yml)
- **Terraform version**: v1.11.3
- **Azure provider**: v4.33.0

---

## Key Learnings

### 1. Runner Tag Expansion Does NOT Work in Multi-Level Triggers
- `tags: [$RUNNER_TAG]` does NOT reliably expand across multi-level trigger pipelines
- **Fix**: Hardcode runner tags directly in jobs: `tags: ["app-52056-dev"]` or `tags: [LSEG]`
- Variables forwarded via `pipeline_variables: true` and `yaml_variables: true` but tag resolution happens too early

### 2. Runner Assignment Rules (Critical)
| Job | Runner Tag | Reason |
|-----|-----------|--------|
| `0-deploy-azure-auth` | `LSEG` | Vault JWT auth (`dx1_gitlab_jwt`) only trusts LSEG shared K8s runner |
| `0-destroy-azure-auth` | `LSEG` | Same as above |
| `get-resource-details` | `LSEG` | Public Azure ARM API calls, no PE needed |
| `golden-image-read` | `LSEG` | Public Azure ARM API calls |
| `0-deploy-plan` | `app-52056-dev` | Needs PE access for KV/storage |
| `0-deploy-plan-des` | `app-52056-dev` | Needs PE access for KV/storage |
| `0-deploy-apply-des` | `app-52056-dev` | Needs PE access for KV/storage |
| All other plan/apply | `app-52056-dev` | VMSS runner with private endpoint access |

### 3. HashiCorp Vault JWT Auth
- **Vault**: `ppe.vault.lseg.com`, namespace `azure`, role `app-52056-owner`
- **Auth method**: `dx1_gitlab_jwt` — only accepts tokens from LSEG shared K8s runner
- **VMSS runner JWT** → 403 permission denied (not registered/trusted)
- **Symptom**: `permission denied` during `vault-service` login when job runs on wrong runner

### 4. Azure Key Vault Private Endpoint
- KV: `a1a52056devkvtfsteus201` — `public_network_access_enabled = false`
- Storage: `a1a52056devsttfsteus201` — `public_network_access_enabled = false`
- Only accessible via private endpoint from VMSS runner subnet
- LSEG shared K8s runner → `ForbiddenByConnection` error

### 5. `azurerm_storage_container` — Data Plane vs ARM API
- **`storage_account_name`** (deprecated) → Uses blob data plane (`blob.core.windows.net`)
  - Requires PE connectivity from Docker container
  - Docker bridge network on VMSS can't route to PE private IP (100.72.0.6)
  - Even with 360s `time_sleep`, PE may not be routable for new containers
- **`storage_account_id`** → Uses ARM management plane (`management.azure.com`)
  - Always reachable from any runner
  - No PE connectivity required
  - **This is the fix** — created in 1 second vs timeout

### 6. RSA-HSM Key `expiration_date` is ForceNew
- `timeadd(timestamp(), "8760h")` changes on EVERY plan → forces key replacement
- Azure KV soft-delete means destroy+create fails: "resource already exists"
- **Fix**: Pin expiration date to the deployed value: `"2027-05-29T14:51:41Z"`
- Key lifecycle managed by `rotation_policy (expire_after = "P365D")`

### 7. `az network firewall` Requires Extension
- Not built into az CLI — requires `azure-firewall` extension
- **Fix**: `az extension add --name azure-firewall --yes` before firewall commands
- The Terraform Docker image (`terraform-core/stable:azure-*`) doesn't include it

### 8. Shared Module Override Pattern
- No write access to `ci/stable/gitlab-runners/lmp-gitlab-runners/azure-linux-vmss-gitlab-runner-v2`
- **Workaround**: Copy patched module into own repo, override `TF_CORE_REMOTE_CODE_REPO`:
  ```yaml
  TF_CORE_REMOTE_CODE_REPO: "https://${CI_SERVER_HOST}/app/app-52056/common/byor-self-service"
  TF_CORE_REMOTE_CODE_REF: "${CI_COMMIT_REF_NAME}"
  ```
- CI clones into `gitlab-runner/` → `TF_CORE_TERRAFORM_PATH` resolves correctly

### 9. AADSTS7000215 - Invalid Client Secret
- Vault decryption succeeds but decrypted secret is stale/expired in Azure AD
- **Fix**: Rotate secret in Azure Portal → re-encrypt to HashiCorp Vault
- Transient — may appear if another team member rotates the SPN secret

---

## Infrastructure Deployed (EastUS2)

| Resource | Name | ID |
|----------|------|-----|
| Key Vault | `a1a52056devkvtfsteus201` | `/subscriptions/67953a46-.../Microsoft.KeyVault/vaults/a1a52056devkvtfsteus201` |
| Storage Account | `a1a52056devsttfsteus201` | `/subscriptions/67953a46-.../Microsoft.Storage/storageAccounts/a1a52056devsttfsteus201` |
| Storage Container | `terraform` | `.../blobServices/default/containers/terraform` |
| KV Private Endpoint | `a1a-52056-dev-pe-tfst-eus2-01` | PE IP for KV |
| Storage Private Endpoint | `a1a-52056-dev-pe-storage-eus2-01` | PE IP: 100.72.0.6 |
| User Assigned Identity | `a1a-52056-dev-msi-tfst-eus2-01` | Used for CMK on storage |
| KV Key (RSA-HSM) | `a1a52056devsttfsteus201-key` | Expires 2027-05-29, rotation P365D |

---

## Commits Made (feature_dev branch)

| Commit | Description |
|--------|-------------|
| `5ddbfe2` | Use app-52056-dev runner tag for phase-2 parent job |
| `6a5d9e6` | Hardcode app-52056-dev for DES plan/apply jobs |
| `2179bb4` | Replace all LSEG tags with app-52056-dev across phase-2 CI |
| `e2f2e4d` | Replace all LSEG tags with app-52056-dev across phase-1 CI |
| `d3a285d` | Restore LSEG tag for vault auth jobs |
| `e3865fb` | Install azure-firewall extension before az network firewall commands |
| `f472178` | Run precheck jobs on LSEG runner |
| `76d1586` | Patch module 3 locally — ARM API for storage container |
| `ae6fd04` | Pin expiration dates to deployed values — prevents ForceNew on KV key |

---

## Runner Details

| Runner | Tag | Executor | Access |
|--------|-----|----------|--------|
| LSEG shared K8s | `LSEG` | Kubernetes | Vault JWT trusted, no PE access |
| VMSS private | `app-52056-dev` | Docker | PE access to KV/storage, Vault JWT NOT trusted |
| VMSS hostname | `instance000000` | gitlab-runner 19.0.0 | system ID: r_e4Kr8CDeqMif |

---

## Files Modified

### CI Pipeline Files
- `phase-1/.gitlab-ci.yml` — RUNNER_TAG: "app-52056-dev"
- `phase-1/ci/env.yml` — module 3 override to clone own repo
- `phase-1/ci/module.yml` — vault auth jobs: LSEG, others: app-52056-dev
- `phase-1/ci/precheck.yml` — LSEG + azure-firewall extension
- `phase-1/ci/utilities/linux-runner-flexible-creds.yml` — app-52056-dev
- `phase-1/ci/utilities/win-runner-creds.yml` — app-52056-dev
- `phase-2/.gitlab-ci.yml` — RUNNER_TAG: "app-52056-dev"
- `phase-2/ci/env.yml` — module 3 override to clone own repo
- `phase-2/ci/module.yml` — vault auth jobs: LSEG, others: app-52056-dev
- `phase-2/ci/precheck.yml` — LSEG + azure-firewall extension
- `phase-2/ci/utilities/linux-runner-flexible-creds.yml` — app-52056-dev
- `phase-2/ci/utilities/win-runner-creds.yml` — app-52056-dev

### Terraform Files (patched locally)
- `terraform/core_modules/3-storageaccount-pe-kv/main.tf`
  - `storage_account_id` instead of `storage_account_name`
  - Pinned `cmk_key_expiration_date = "2027-05-29T14:51:41Z"`
  - Pinned `kv_secret_expiration_date = "2027-05-29T14:51:41Z"`
