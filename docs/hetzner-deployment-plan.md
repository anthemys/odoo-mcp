# Hetzner deployment plan (not applied)

This plan was prepared from a read-only inspection of `vpc-prod` on 2026-12-11.
No server, DNS, Odoo, Vaultwarden, systemd, or Nginx change has been made.

## Target

- Public connector URL: `https://mcp.lotronic-europe.com/mcp`
- Health URL: `https://mcp.lotronic-europe.com/health`
- Service: `odoo-mcp.service`
- Dedicated system user and group: `odoo-mcp`
- Application directory: `/opt/odoo-mcp`
- Persistent encrypted-user store: `/var/lib/odoo-mcp/users.json`

`mcp.lotronic-europe.com` did not resolve during the read-only check. The
`lotronic-europe.com` zone is delegated to `ns1.o2switch.net` and
`ns2.o2switch.net`; create its A/AAAA record to the Hetzner host before issuing
the certificate.

## Existing host conventions observed

- Nginx is enabled and running; vhosts are symlinked from
  `/etc/nginx/sites-enabled` to `/etc/nginx/sites-available`.
- `agents.vpc-services.fr` is the closest proxy pattern: an ACME webroot,
  TLS files under `/etc/letsencrypt/live/<name>/`, HSTS, and a localhost
  upstream with forwarded host/proto/IP headers.
- Existing application services use a dedicated `User`, `Group`,
  `WorkingDirectory`, localhost-only bind, and `Restart=always`.
- `certbot` and `certbot.timer` already exist. Nginx must be syntax-checked
  before a reload; neither Nginx nor unrelated services need a restart.

## Apply only after approval

1. Create the `odoo-mcp` system user with no login shell; install the audited,
   pinned source revision under `/opt/odoo-mcp`, owned by that user, and build
   it with Node 22. Create `/var/lib/odoo-mcp` owned by `odoo-mcp` with mode
   `0700` for `users.json` (the service writes it with mode `0600`).
2. Generate `MCP_ENCRYPTION_KEY` and `MCP_ADMIN_PASSWORD` locally without
   displaying them; immediately store both in Vaultwarden, company **Lotronic
   Europe**, item **Serveur MCP Odoo**. Put the runtime variables in
   `/etc/odoo-mcp/odoo-mcp.env`, root-owned mode `0600`, consumed only by
   `EnvironmentFile=` in `odoo-mcp.service`; do not put secrets in Git,
   shell history, command lines, or Nginx.
3. Install `odoo-mcp.service` as `User=odoo-mcp`,
   `WorkingDirectory=/opt/odoo-mcp`, `EnvironmentFile=/etc/odoo-mcp/odoo-mcp.env`,
   `ExecStart` for the pinned HTTP-mode binary, `MODE=http`, a localhost-only
   `MCP_PORT`, `MCP_TRUST_PROXY=true`, `MCP_PUBLIC_URL=https://mcp.lotronic-europe.com`,
   and `MCP_USER_STORE_PATH=/var/lib/odoo-mcp/users.json`. Enable and start
   only this new service.
4. Add a dedicated Nginx vhost for `mcp.lotronic-europe.com`, initially with
   the existing ACME webroot; obtain the certificate using that webroot, then
   proxy only to `127.0.0.1:<MCP_PORT>` with `Host`, `X-Real-IP`,
   `X-Forwarded-For`, and `X-Forwarded-Proto` headers, HSTS, and no exposed
   upstream port. Run `nginx -t`; reload Nginx only if it succeeds.
5. Add only `victoria.ernotte@lotronic.net` through the connector allowlist.
   Victoria enters her own Odoo API key in the consent form; do not create or
   copy an Odoo key. Verify `/health`, OAuth protected-resource metadata, and
   unauthenticated `/mcp` returning `401` with `WWW-Authenticate`, then use
   the exact connector URL above in Claude.ai.

## Exposed tool policy

The hardened fork exposes nine tools: `odoo_search_read`, `odoo_read`,
`odoo_create`, `odoo_write`, `odoo_search_count`, `odoo_execute`,
`odoo_run_report`, `odoo_call_action`, and `odoo_fields_get`.
`odoo_unlink` is absent from `tools/list`, and both generic method and action
routes reject an `unlink` method name.
