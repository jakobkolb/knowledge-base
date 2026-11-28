# knowledge-base — Deployment Configuration

Kubernetes deployment for the [mcp-servers](https://github.com/jakobkolb/mcp-servers) suite, wired together so AI assistants can query your calendars and more.

Supports all Claude clients — iOS, Android, claude.ai web, Claude Code, and Claude Desktop — via OAuth 2.1 (MCP spec compliant).

---

## Architecture

```
Claude (any client)
    │
    ├─ OAuth dance ──────────────────────────► Dex  (auth.<baseDomain>)
    │                                           ↑ GitHub login upstream
    │
    └─ POST /mcp + Bearer JWT ───────────────► nginx ingress
                                                ├── /.well-known/* ──► well-known-server (no auth)
                                                └── /mcp           ──► oauth2-proxy (JWT validation)
                                                                         └──► MCP service
```

MCP endpoints (configured via `api-gateway.mcpEndpoints`):
- `calendar.<baseDomain>` → mcp-calendar pod
- `obsidian.<baseDomain>` → mcp-obsidian pod (with obsidian-headless sidecar for vault sync)
- `whatsapp.<baseDomain>` → mcp-whatsapp pod (read-only WhatsApp; bridge sidecar, paired via the `get_pairing_qr` tool, readable chats set in `mcp-whatsapp.env.WHATSAPP_ALLOWED_CHATS`)
- `hub.<baseDomain>` → mcp-hub pod: **one endpoint in front of all of the above**, see [mcp-hub](#mcp-hub-one-endpoint-for-all-servers)

---

## Repository Layout

```
chart/
├── Chart.yaml              ← umbrella chart; all deps from OCI
├── values.yaml             ← all non-secret config
├── values.secret.yaml      ← gitignored; credentials and secrets
└── secrets-bootstrap.sh    ← one-time secret creation helper
```

### Subcharts (all from OCI)

| Alias | Chart | Role |
|---|---|---|
| `mcp-calendar` | `oci://ghcr.io/jakobkolb/charts/mcp-server` | Calendar MCP server |
| `mcp-obsidian` | `oci://ghcr.io/jakobkolb/charts/mcp-server` | Obsidian vault MCP server (with headless sync sidecar) |
| `mcp-whatsapp` | `oci://ghcr.io/jakobkolb/charts/mcp-server` | Read-only WhatsApp MCP server (with bridge sidecar) |
| `api-gateway` | `oci://ghcr.io/jakobkolb/charts/api-gateway` | Dex + oauth2-proxy + well-known server + ingress |

The `api-gateway` chart is maintained at [jakobkolb/mcp-oauth-gateway](https://github.com/jakobkolb/mcp-oauth-gateway).

---

## Configuration

### Domain

Set once in `chart/values.yaml`:

```yaml
global:
  baseDomain: mcp.example.com      # MCP hosts become *.<baseDomain>; auth host becomes auth.<baseDomain>
  authServerUrl: https://auth.mcp.example.com   # must match https://auth.<baseDomain>
```

For staging, override `baseDomain` to e.g. `mcp-staging.example.com`.

### MCP endpoints

Add or remove endpoints in `chart/values.yaml`:

```yaml
api-gateway:
  mcpEndpoints:
    - subdomain: calendar
      service: mcp-calendar
    - subdomain: obsidian
      service: mcp-obsidian
      port: 8080     # optional — defaults to 8000 if omitted
```

Each entry gets a protected `/mcp` ingress and an unprotected `/.well-known` ingress.

### Secrets (`chart/values.secret.yaml`)

```yaml
global:
  secrets:
    githubClientId: ""        # GitHub OAuth App → Client ID
    githubClientSecret: ""    # GitHub OAuth App → Client Secret
    dexClientSecret: ""       # shared: Dex staticClient ↔ oauth2-proxy (generate randomly)
    cookieSecret: ""          # oauth2-proxy cookie secret: exactly 16, 24 or 32 bytes (openssl rand -hex 16)
    allowedEmails: ""         # who may log in: GitHub primary email, one address per line

mcp-calendar:
  configFile:
    content: |
      calendars:
        - type: icloud
          name: personal
          username: user@icloud.com
          password: ""          # app-specific password from appleid.apple.com
        - type: google
          name: work
          username: user@gmail.com
          password: ""          # app password from myaccount.google.com
```

The obsidian-headless sidecar requires a separate K8s Secret (not in `values.secret.yaml` since it's managed by `secrets-bootstrap.sh`):

```
obsidian-headless-auth:
  email:          # obsidian.md account email
  password:       # obsidian.md account password
  vault:          # vault name as shown in Obsidian Sync
  sync-password:  # end-to-end encryption password for the vault
```

---

## Prerequisites

- nginx ingress controller
- cert-manager with a `letsencrypt-prod` `ClusterIssuer`
- DNS wildcard record `*.<baseDomain>` pointing to the ingress load balancer IP

### One-time secret setup

**1. Create a GitHub OAuth App**
- Homepage URL: `https://auth.<baseDomain>`
- Authorization callback URL: `https://auth.<baseDomain>/callback`

**2. Generate random secrets**
```bash
openssl rand -base64 32   # → dexClientSecret
openssl rand -hex 16       # → cookieSecret (must be exactly 16, 24 or 32 bytes)
```

**3. Fill in `chart/values.secret.yaml`** with the GitHub credentials and generated secrets, or run:
```bash
bash chart/secrets-bootstrap.sh
```

---

## Deployment

```bash
helm dependency update chart/

helm upgrade --install knowledge-base chart/ \
  -f chart/values.yaml \
  -f chart/values.secret.yaml
```

### Connecting Claude clients

**Claude.ai / Claude iOS / Claude Android:**
1. Settings → Integrations → Add Custom Connector
2. Name: Calendar, URL: `https://calendar.<baseDomain>/mcp`
3. Advanced → OAuth Client ID: `claude-mcp` (leave OAuth Client Secret empty — claude-mcp is a public PKCE client)
4. Authenticate via GitHub
5. Repeat for `https://obsidian.<baseDomain>/mcp`

**Claude Code / Claude Desktop:**
Add to `~/.claude/settings.json` — Claude handles the OAuth browser flow automatically:
```json
{
  "mcpServers": {
    "calendar": { "type": "http", "url": "https://calendar.<baseDomain>/mcp" },
    "obsidian": { "type": "http", "url": "https://obsidian.<baseDomain>/mcp" }
  }
}
```

### mcp-hub: one endpoint for all servers

`https://hub.<baseDomain>/mcp` lists the tools of calendar, obsidian, whatsapp and print together, each under its server's prefix, and routes every call to the right server (`servers/mcp-hub` in mcp-servers). A client needs one connector instead of four. The servers keep their own endpoints for now, so clients can move over one at a time.

- **Tool names:** `<server>_<tool>` without doubling a prefix the tool already has: `calendar_list_events`, `obsidian_read_note`, `whatsapp_list_chats`, `print_document`, `print_list_printers`. In Claude Code the full name is `mcp__<connector>__<tool>`.
- **Login:** the same GitHub login and the same allow-list as every endpoint. Dex has a connector `github-hub` for it; claude.ai uses client ID `claude-mcp`, Open WebUI a connection with ID `hub` (client `open-webui`).
- **Which servers:** `global.hubBackends` in `chart/values.yaml` is the one list. It builds the hub's `HUB_BACKENDS` and the NetworkPolicies that let the hub, and only the hub, call those servers (`templates/hub-networkpolicy.yaml`).
- **A backend that is down** costs only its own tools; the rest stay listed. `/health` does not look at the backends.
- **Trade-offs:** there is no per-connector switch any more, so WhatsApp (untrusted text) shares a context with tools that have side effects. A WhatsApp-free hub is another release of the same image with a different `hubBackends`. And the hub is one more hop in the request path.

#### Trying it on staging

```bash
# 1. discovery names the hub as the resource; /mcp without a token is refused with a challenge
curl -s https://hub.mcp-staging.jakobjkolb.xyz/.well-known/oauth-protected-resource
curl -si -X POST https://hub.mcp-staging.jakobjkolb.xyz/mcp -H 'Content-Type: application/json' -d '{}' | grep -iE '^HTTP|www-authenticate'

# 2. connect (GitHub login; there should be no connector chooser) and look at the tools
claude mcp add --transport http hub-staging https://hub.mcp-staging.jakobjkolb.xyz/mcp
#    then make one call per server: a calendar list, an Obsidian read, whatsapp_get_auth_status,
#    and print_preview_document (returns an image)

# 3. the old endpoints still work, and the servers can only be reached through the gateway or the hub:
#    from a throwaway pod a server's Service must time out, while the hub's own call to it works
kubectl -n default run np-test --rm -it --restart=Never --image=busybox -- \
  wget -T 5 -qO- http://knowledge-base-staging-mcp-obsidian.mcp-staging:8080/health     # must time out
```

Only the hub is meant to stay later: once the clients have moved, the four servers are removed from `api-gateway.mcpEndpoints` and only the hub keeps a public endpoint.

---

## Verification

```bash
# Dex OIDC discovery
curl https://auth.<baseDomain>/.well-known/openid-configuration

# RFC 9728 resource metadata — must return JSON without auth
curl https://calendar.<baseDomain>/.well-known/oauth-protected-resource
curl https://obsidian.<baseDomain>/.well-known/oauth-protected-resource
curl https://hub.<baseDomain>/.well-known/oauth-protected-resource   # resource is the hub

# Unauthenticated MCP request — must return 401 with Bearer challenge
curl -i https://calendar.<baseDomain>/mcp
curl -i https://obsidian.<baseDomain>/mcp
```
