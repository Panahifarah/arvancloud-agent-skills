---
name: arvancloud-cdn
description: (Unofficial) ArvanCloud CDN and cloud DNS via MCP (cdn_*) - domains, DNS records, CNAME/NS setup, DNSSEC, WAF firewall rules, account-wide firewall rules, DDoS protection.
---
Follow the `arvancloud` skill's account rules (production, approval per write, verify after).

- Start with `cdn_domain_get` (status, NS/CNAME setup, plan). Unknown domain → `cdn_domain_list` with `search`.
- **DNS records**
  - `cdn_dns_record_list` (filter `type`, `search`) before any change; show the current record next to the proposed one.
  - `value` shape depends on type (A/AAAA arrays, CNAME/TXT objects) and must match the API exactly: copy it from an existing record of the same type (`dns_record_get`) or the CDN DNS API docs, never guess.
  - Name `@` is the apex. `cloud: true` proxies through the CDN (compatible types only, the API rejects others); toggling with `dns_record_set_cloud` changes the visible origin IP and TLS path.
  - Before `dns_record_import` (may replace records) or bulk edits: save `cdn_dns_record_export` output to a file and name it as the rollback.
  - Check with `dig +short @<arvan ns> <name>` and a public resolver after changes; mention TTL for propagation.
- **Setup**: `dns_cname_setup_check`, `dns_ns_keys_check`. `domain_create` `partial` (CNAME) is for subdomains only. `dns_ns_keys_reset/set` and DNSSEC changes can take the zone offline if the registrar is not updated in step: show the registrar action needed (DS record for DNSSEC) first.
- **WAF firewall** (`cdn_firewall_*` per domain, `cdn_account_firewall_*` across domains)
  - Filter syntax is Wireshark-style (`filterExpr`), e.g. `ip.src in {1.2.3.4 5.6.7.0/24}` (illustrative: confirm field names against an existing rule or the API docs). Actions: allow, deny, drop, bypass, challenge.
  - `rule_list` first: priority order decides; insert with `reprioritize` (`afterRuleId`/`beforeRuleId`), not by renumbering.
  - New deny/drop rules: create with `isEnabled: false`, show it, enable after approval. Never lock out the user's own IP or a health checker.
  - `firewall_settings_update` `defaultAction` affects all traffic on the domain.
- **DDoS**: `ddos_settings_get` before `ddos_settings_update`; modes off/cookie/javascript/captcha. javascript/captcha break API clients and webhooks: exclude their paths with `ddos_rule_*` first.
- High-impact, always separate approval: `domain_delete`, `domain_update` (renames), `domain_clone` (overwrites target), `domain_regenerate`.
