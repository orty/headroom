# headroom-prod: Headroom's own resource group

Decided by Serge on 2026-11-16: subscription Powell Software DevTest (`a2672c72-…`, the only one where he can
create resources besides his personal MSDN, and where W.A.L.T.E.R. lives), resource group `headroom-prod-rg`
in francecentral, tags `{application: headroom, environment: prod, managed-by: bicep}`.

| Resource | Purpose |
|---|---|
| `headroom-prod-kv` | Single home of the shared Headroom proxy token (secret `headroom-proxy-token`). RBAC mode, purge protection, soft delete 90 days. |
| `headroom-proxy-identity` | User-assigned identity for the `headroom` container app (reads the token it enforces). |
| `headroom-gateway-identity` | User-assigned identity for the `headroom-dashboard` container app (the Entra gateway, injects the token). |
| `headroom-prod-logs` | Log Analytics workspace of `headroom-cae` (30 days, 1 GB/day cap). |

Not in Bicep, same RG, moved from RG-SAR on 2026-12-01 (an RG move in the same subscription keeps hostnames,
IPs and identities): `headroom-cae` (with its certificates and the `headroom-storage` mount), the container
apps `headroom` (`deploy-to-aca.yml`) and `headroom-dashboard` (`../headroom-dashboard/deploy.sh`),
`headroomprodacr` (`docker.yml`) and `headroomstg`. The environment's logs were switched to `headroom-prod-logs`
with `az containerapp env update --logs-workspace-id <customerId> --logs-workspace-key <key>`; earlier logs
stay in `workspacergsar8257` (RG-SAR) until its retention runs out.

Role assignments that a move drops and that were re-created by hand: `headroom-proxy-identity` AcrPull and
`github-headroom-acr-push` AcrPush on `headroomprodacr`, `github-headroom-deploy` Contributor on the
`headroom` app.

## Deploy

`./deploy.sh` (creates the RG if missing, then deploys `main.bicep`). Re-runnable.

## Access (not in Bicep)

Serge is Contributor on the subscription, so he can create the vault but not grant data-plane roles on it. One
ask to Fabien Camier: "Role Based Access Control Administrator" for Serge on `headroom-prod-rg` (as on
`walter-job-rg`). Then, with az:

- Serge: `Key Vault Secrets Officer` on the vault (to set and rotate the secret).
- `headroom-proxy-identity`, `headroom-gateway-identity`: `Key Vault Secrets User` on the secret
  `headroom-proxy-token` only.
- W.A.L.T.E.R.'s reader identity (`walter-container-apps-identity`, and the job identity after GA 4c):
  `Key Vault Secrets User` on that secret only.

Then the container apps switch their `headroom-proxy-token` secret to a Key Vault reference (identity attached),
W.A.L.T.E.R.'s App Configuration key points to the same secret, and the hand copies (keyvault-SAR,
`sync-headroom-token.ps1`, `walter-prod-kv`) are retired. A rotation is then one secret update plus restarts.
