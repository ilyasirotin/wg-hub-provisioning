# AGENTS.md

This file provides guidance to coding agents working with code in this repository.

## What this is

Ansible for one site-to-site WireGuard hub: a Debian 13 server relaying
between MikroTik site routers (overlay `10.99.0.0/24`, hub `10.99.0.1`),
so the LANs behind them reach each other. Host peers join the same overlay
with full access: servers (e.g. Prometheus scraping the hub's node_exporter)
and the operator's management devices (laptops, phones), which configure the
hub and the routers. There are no other users.

The network is described in **`group_vars/all/network.yml`** — the only
file edited to add or remove a peer. Everything else (`wg0.conf`, routes,
nftables, MikroTik `.rsc` snippets, host peer `.conf`s) is rendered from
the model. `README.md` has the operator workflow; this file covers working
on the code.

Four properties constrain the whole design. Violating any of them is a
bug, not a feature request:

1. **No peer reaches the internet through the hub.** No transit traffic, so no
   NAT and no `nat` table. Host peer configs are split-tunnel — a
   generated config containing `0.0.0.0/0` would black-hole the device.
2. **Routing is static.** One path per site LAN, no failover, no dynamic
   routing protocol. A dead site means an unreachable LAN and timeouts.
3. **SSH stays on port 22.** The provider's cloud firewall closes it from the
   internet and is managed in its panel, outside Ansible — so the playbook
   must not assume it exists, and nftables accepts TCP 22 unconditionally.
4. **The hub runs no DNS and issues no certificates.** Everything is reached
   by address.

## Environment & commands

- Python tooling via **uv**: dependencies in `pyproject.toml`, pinned in
  `uv.lock`, Python version in `.python-version`, interpreter uv-managed
  only (`python-preference = "only-managed"`). `uv sync` builds `.venv`;
  run tools with `uv run` (it syncs first). Change dependencies with
  `uv add` / `uv lock --upgrade`, never by hand-installing into `.venv`.
- No Galaxy collections are used.
- No secrets in the repository, no vault.

```bash
bash scripts/smoke.sh all                      # ansible-lint + syntax check
uv run ansible-playbook playbooks/hub.yml --syntax-check
uv run ansible-playbook playbooks/hub.yml --check --diff
uv run ansible-playbook playbooks/hub.yml
```

`ansible-lint` passes at the `production` profile and is the gate — there is no
test suite. Role variables must carry the `hub_` prefix (lint rule);
model and settings live in `group_vars/all/` instead of role defaults for
that reason.

The inventory points the hub at its overlay address (`10.99.0.1`, user
`ops`, port 22): the control machine sits in a site LAN and reaches it
through its site router. First run on a fresh server:
`-e ansible_host=<public-ip>`. `host_key_checking` is **on**. The `ops`
account is created by hand before the first run (`INSTALLATION.md`);
Ansible only maintains its sudoers entry.

## Architecture

One playbook, one role, five task files, executed in this order:

`playbooks/hub.yml` → `roles/hub` → `system.yml`, `keys.yml`, `wireguard.yml`,
`firewall.yml`, `metrics.yml`.

`main.yml` first asserts the model (unique names and addresses) and that
`hub_public_endpoint` is not the `CHANGE_ME` placeholder.

The model is a flat list. `peers[]` entries have `name` and `address`, plus
optional `lan_supernet`. Its presence means "site router": it extends
`AllowedIPs`, installs a route, and generates a `.rsc`. Without it the peer
is a host peer (server or management device) and gets a WireGuard `.conf`;
the role draws no distinction between the two. Every peer gets a `[Peer]`
block. Keep new fields consistent with how the templates consume the list.

**Keys (`keys.yml`).** Generated on the hub under `umask 077`, guarded by
`creates:` — an existing key is never regenerated, so a re-run cannot break a
paired peer. Slurped back into `hub_keys` / `hub_peer_keys`; every task that
touches key material uses `no_log: true`. Preserve that.

**Load-bearing details.** These were each debugged against a live failure:

- `Table = off` in `wg0.conf` keeps route management out of `wg-quick`, so
  peer changes apply via the `Sync WireGuard peers` handler (`wg syncconf`)
  without bouncing the interface and dropping every session. Adding a peer
  must never interrupt existing ones.
- No `Endpoint` for any peer — the hub learns them from handshakes.
- `wg0-routes.service` is `BindsTo=wg-quick@wg0.service`, so routes are
  withdrawn if WireGuard goes away.
- `nftables.conf` is validated with `nft -c -f` before deploy; a malformed
  ruleset applied directly locks the operator out. Forward keeps MSS clamping
  (`tcp flags syn tcp option maxseg size set rt mtu`) for PPPoE/VPN paths.
- node_exporter has a drop-in ordering it after `wg-quick@wg0`: it binds the
  overlay address and otherwise races wg0 at boot into its start limit.
  Check any unit change with `systemd-analyze verify default.target` on the
  hub, then a real reboot.
- `/etc/sysctl.d/99-wg-hub.conf`: the `99-` prefix makes it win over
  distribution defaults, and the runtime value is asserted afterwards — with
  forwarding off the kernel drops forwarded packets before nftables sees them
  while SSH keeps working, so the symptom points away from the cause.

## Conventions when editing

- Changing `network.yml` requires running the playbook; there is no
  separate render step.
- A new site changes every router's `allowed-address` and routes and every
  host peer's `AllowedIPs`: the regenerated `.rsc`/`.conf` must be
  delivered to all of them, not only to the new peer.
- Rendered artefacts stay on the hub in `/etc/wireguard/peers/` at mode `0600`;
  `*.priv` and `*.psk` are gitignored and must never be committed.
- Address-plan invariants are load-bearing for readability — follow them:
  overlay `10.99.0.0/24` with the hub at `.1`, site routers `.11–.19`,
  management devices `.20–.99`, servers `.100–.199`; LAN supernets `10.N.0.0/16`, VLANs
  `10.N.<vlan>.0/24`. 99 is never a site number.
- `INSTALLATION.md` holds only the manual pre-run step, the
  service account; keep it in sync with what the playbook assumes.
