---
name: arvancloud
description: (Unofficial) Work with ArvanCloud through its MCP server (mcp__arvancloud__*) - account-wide rules, plus DBaaS, Logs (spaces, sinks, forwarders) and Billing. Load first for any ArvanCloud task; CDN, IaaS and Object Storage have their own skills.
---
- Target is a live cloud account: treat it as **production**. Read freely; every create/update/delete/power/purge needs explicit approval for that action, showing tool, arguments and blast radius first.
- Tools come from the hosted `arvancloud` MCP server (`https://mcp.arvancloud.ir`); its Machine User API key is configured in the MCP client. Never ask for the key in chat, print it, write it to a file or pass it as a tool argument. 401/403 = key revoked or Machine User lacks the IAM policy; say so, do not retry.
- Never invent ids, names, regions, plans, images or versions: resolve with `*_list`/`*_get`/catalog tools; ask when still ambiguous.
- Tool annotations: `destructiveHint` covers more than deletes (rule updates, reprioritise, resize, import, purge, credential refresh). Treat those as deletes.
- After any write, verify with the matching `get`/`list` and report the observed state, not the API's 2xx. Async creates return 202: poll `get` until ACTIVE.
- Paginated lists: pass `page`/`perPage` until empty; do not conclude "not found" from page 1.
- The server ships guidance as MCP resources; read the relevant one before non-trivial writes: `cdn://docs/domain-operations`, `iaas://docs/provision`, `dbaas://docs/provision`, `logs://docs/arql`, `storage://docs/{bucket,bucket-config,bucket-policy,replication,acceleration,access-point,antivirus,bucket-download,reports,uploads}`.
- Report API errors verbatim. Prefer MCP tools; for something not covered, the REST API is documented at https://www.arvancloud.ir/fa/dev/api (send the key via the helper, never inline).

## DBaaS (`dbaas_*`)
- `dbaas_catalog_get` first: engines, versions, AZs (e.g. `ir-thr-ba1`) and flavorRefs. `cluster_create` takes no password.
- Health: `cluster_get`, `cluster_metrics`, `cluster_logs` (`category` e.g. `slow_query`). Diagnose before resizing: slow queries and missing indexes usually beat a bigger flavor.
- Before `cluster_resize`, `cluster_node_remove`, `database_delete`, `cluster_delete`: `backup_create` and confirm it in `backup_list`.
- `cluster_set_whitelist` **replaces** the list: fetch current IPs, show old → new, never drop the caller's own access silently.

## Logs (`logs_*`)
- Model: sinks route matching logs (ARQL `inclusionRule`/`exclusionRule`) to a space (`logSpace`) or forwarder (`logForwarder`); `destinationId` is the destination's **name**.
- Read the ARQL reference resource `logs://docs/arql` before writing rules. Example: `severity == "ERROR" AND resource.type == "cdn"`.
- `space_update` lowering `retentionDays` drops older logs; deleting a space/forwarder breaks sinks pointing at it: list sinks first.

## Billing (`billing_*`)
- Read-only except `billing_burn_threshold_set` (min 500000 IRR / 2 EUR / 200 RUB): approval required.
- Cost questions: `wallet_get`, `cycle_list` → `cycle_usage_item_list` (filter by `productId`/`instanceId`), `invoice_list`, `tariff_list` for unit prices. State currency.
