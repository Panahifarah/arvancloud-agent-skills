# ArvanCloud agent skills (unofficial)

Agent skills that teach coding agents (Claude Code and other clients that read `SKILL.md`) to work safely with
[ArvanCloud](https://www.arvancloud.ir) through its hosted MCP server.

> Unofficial and community-maintained. Not affiliated with or endorsed by ArvanCloud. "ArvanCloud" is used only to name the service these skills target.

| Skill | Covers | MCP tools |
|---|---|---|
| `arvancloud` | account-wide safety rules, DBaaS, Logs, Billing. Load first | `dbaas_*`, `logs_*`, `billing_*` |
| `arvancloud-cdn` | CDN domains, cloud DNS, CNAME/NS setup, DNSSEC, WAF and account firewall rules, DDoS | `cdn_*` |
| `arvancloud-iaas` | regions, servers, flavors, images, networks, volumes, security groups, SSH keys | `iaas_*` |
| `arvancloud-storage` | Object Storage buckets, ACL/policy, CORS, lifecycle, versioning, lock, replication, websites, acceleration | `storage_*` |

What they add on top of the raw tools:
- The account is treated as production: reads are free, every write needs explicit approval showing tool, arguments and blast radius.
- Destructive operations that are not obviously deletes are named (whitelist replacement, DNS import, NS/DNSSEC changes, S3 credential refresh, object lock, public ACLs).
- Identifiers (regions, flavors, images, engine versions) are always resolved from list/catalog tools, never invented.
- Writes are verified with a follow-up `get`/`list`; async creates are polled until ACTIVE.
- Pointers to the server's own guidance resources (`cdn://docs/...`, `logs://docs/arql`, `storage://docs/...`).

Written against the hosted server's tool set as of 2026-12-03 (205 tools across `billing`, `cdn`, `dbaas`, `iaas`, `logs`, `storage`).
Tool names and arguments may change upstream; check `/mcp` if a tool is missing.

## Install

### 1. MCP server
Create a Machine User and API key in the ArvanCloud panel ([docs](https://docs.arvancloud.ir/en/accounts/iam/machine-user/)) with only the IAM policies you need.
Give the agent a read-only key unless you want it to make changes.

Claude Code, key from an environment variable (it is expanded by your shell and stored in `~/.claude.json`):
```sh
claude mcp add arvancloud --scope user --transport http https://mcp.arvancloud.ir \
  --header "Arvancloud-Api-Key: apikey ${ARVANCLOUD_API_KEY}"
```
To keep the key out of config files, use a `headersHelper` that reads it from a secret store at connect time, for example the GNOME keyring:
```sh
secret-tool store --label='ArvanCloud API key' service arvancloud account machine-user   # paste key at the prompt
cat > ~/.local/bin/arvancloud-mcp-headers <<'EOF'
#!/usr/bin/env bash
set -euo pipefail
printf '{"Arvancloud-Api-Key":"apikey %s"}\n' "$(secret-tool lookup service arvancloud account machine-user)"
EOF
chmod 700 ~/.local/bin/arvancloud-mcp-headers
claude mcp add-json --scope user arvancloud \
  '{"type":"http","url":"https://mcp.arvancloud.ir","headersHelper":"'"$HOME"'/.local/bin/arvancloud-mcp-headers"}'
```
Optional header `X-Mcp-Toolsets` selects tool groups (for example `all`, or `logs`).

### 2. Skills
Pick one. Restart the agent afterwards; the skills load automatically from their descriptions.

**Claude Code plugin** (updates with `/plugin`):
```
/plugin marketplace add Panahifarah/arvancloud-agent-skills
/plugin install arvancloud-agent-skills@arvancloud-agent-skills
```

**Any agent** (Claude Code, Codex, Cursor, Cline and others) with the [`skills`](https://www.npmjs.com/package/skills) CLI:
```sh
npx skills add Panahifarah/arvancloud-agent-skills --skill '*' --global
```

**By hand** (pin a release tag for reproducible installs):
```sh
git clone --branch v0.1.0 https://github.com/Panahifarah/arvancloud-agent-skills.git
mkdir -p ~/.claude/skills && cp -r arvancloud-agent-skills/skills/* ~/.claude/skills/
```

Sources: [GitHub](https://github.com/Panahifarah/arvancloud-agent-skills) (releases) and
[Gitea](https://src.panahifar.ir/ahp/arvancloud-agent-skills) (primary). Changes: [CHANGELOG.md](CHANGELOG.md).

## Contributing
Issues and pull requests are welcome. When a tool changes upstream, update the skill and state which server version you checked against.
Do not include API keys, account ids or real domain names in examples.

## License
[CC BY 4.0](LICENSE). © 2026 Amir Husayn Panahifar.
