# Runner Tag Assignment Rules - Quick Reference

## Rule: Which jobs go where?

### LSEG (Shared K8s Runner)
- `0-deploy-azure-auth` — Vault JWT auth
- `0-destroy-azure-auth` — Vault JWT auth
- `get-resource-details` — public Azure API
- `golden-image-read` — public Azure API

### app-52056-dev (Private VMSS Runner)
- `0-deploy-plan` — modules 1,2,5 (general plan)
- `0-deploy-plan-des` — modules 3,4 (KV/storage/DES)
- `0-deploy-plan-win-runner` — module 6 (Windows)
- `0-deploy-apply` — module 1
- `0-deploy-apply-des` — modules 3,4
- `0-deploy-apply-uniform-runner` — module 2
- `linux-runner-flexible-creds` — SSH key to vault
- `win-runner-creds` — password to vault

## Decision Tree
```
Does the job need Vault JWT auth?
├── YES → tags: [LSEG]
└── NO
    Does the job access KV/Storage data plane (PE required)?
    ├── YES → tags: ["app-52056-dev"]
    └── NO (just public ARM API)
        └── tags: [LSEG] (simpler, always works)
```

## Important Notes
- NEVER use `tags: [$RUNNER_TAG]` — variable expansion fails in multi-level triggers
- Always hardcode the tag value directly
- The VMSS runner JWT is NOT registered with HashiCorp Vault
- The LSEG K8s runner does NOT have PE connectivity
