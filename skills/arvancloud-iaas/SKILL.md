---
name: arvancloud-iaas
description: (Unofficial) ArvanCloud IaaS (cloud servers) via MCP (iaas_*) - regions, servers, flavors, images, private networks, volumes, firewalls (security groups), SSH keys.
---
Follow the `arvancloud` skill's account rules (production, approval per write, verify after).

- Every call except `iaas_region_list`/`iaas_server_list` needs `region`: take the `code` from `iaas_region_list` (e.g. `ir-thr-c2`). Unknown region of a server → `iaas_server_list` without region.
- **Create server**: `server_options` → `flavor_list` → `image_list` → `ssh_key_list` → `firewall_list`; never invent ids. Need `enableIpv4: true` or `networkIds`. Prefer `keyName` over passwords; `initScript` is cloud-init (no secrets inline). Show the full argument set and the flavor's price (`billing_tariff_list`) before `server_create`; poll `server_get` until ACTIVE; `server_inquiry` shows action history.
- **Power/resize**: `server_reboot`, `server_power_off`, `server_resize` interrupt service; state the downtime. Assume a disk cannot be shrunk unless the API says otherwise. Confirm the server name *and* id back to the user.
- **Firewalls** (security groups): `firewall_get` shows current rules; `firewall_rule_add` is additive (no update/delete tool here). Never open 22/3389/database ports to `0.0.0.0/0` without an explicit request; suggest a CIDR. A server needs at least one group.
- **Networks/volumes**: attach/detach changes the guest's interfaces and mounts. Before `volume_detach`, check the mount inside the guest (unmount first) or data may corrupt. Volume sizes are GB.
- There is no server delete tool: deletion happens in the panel. Say so instead of improvising via REST.
- Hosts created here are remote: after creation, host work is remote production work: read-only first, approval for each change.
