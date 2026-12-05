# wg-hub-provisioning

Ansible for a site-to-site WireGuard hub: one Debian 13 server relaying
between MikroTik site routers, so the LANs behind them reach each other.
Host peers — servers (e.g. a Prometheus VPS) and the operator's management
devices (laptops, phones) — join the same overlay with full access to every
site LAN, the routers and the hub.

The whole network is described in **`group_vars/all/network.yml`** — the
only file edited to add or remove a peer. Everything else (`wg0.conf`,
routes, nftables, MikroTik `.rsc` snippets, host peer `.conf`s) is
rendered from it.

## What the hub is not

- **Not an internet gateway.** No NAT, no transit traffic. Host peer
  configs are split-tunnel: overlay and site LANs only.
- **Not a router with a routing protocol.** One static path per site LAN,
  through its own router. A dead site means an unreachable LAN.
- **Not a DNS server.** Everything is reached by address.
- **Not a user VPN.** The only devices are the operator's management devices.
- **Not a certificate authority.** No ACME on the hub.

## Address plan

| Range | Use |
|---|---|
| `10.99.0.0/24` | overlay |
| `10.99.0.1` | hub |
| `10.99.0.11`–`.19` | site routers |
| `10.99.0.20`–`.99` | management devices |
| `10.99.0.100`–`.199` | servers |
| `10.N.0.0/16` | LAN of site N; VLAN k is `10.N.k.0/24` |

99 is the overlay and never a site number.

## Layout

```
inventory.yml                 the hub (group `hub`, host `site-hub`)
group_vars/all/network.yml    the network model - edit this
group_vars/all/settings.yml   operational settings (service account, node_exporter port)
playbooks/hub.yml             one play, one role
roles/hub/tasks/              system, keys, wireguard, firewall, metrics
roles/hub/templates/          wg0.conf, wg0-routes.sh, nftables.conf, .rsc, .conf
scripts/smoke.sh              ansible-lint + syntax check
pyproject.toml, uv.lock       control-machine tooling (ansible, ansible-lint), managed by uv
INSTALLATION.md               the one manual step: the service account
```

## Prerequisites

On the control machine: [uv](https://docs.astral.sh/uv/). `uv sync` creates
`.venv` from `uv.lock` (Python from `.python-version`); every command below
runs through `uv run`, which keeps it in sync.

On a fresh server, create the `ops` service account by hand — see
`INSTALLATION.md`. Ansible maintains its sudoers entry afterwards but
never creates the account: locking yourself out of a host you cannot SSH
into is not something a playbook should be able to do.

Set `hub_public_endpoint` in `network.yml` to the server's public address;
the role refuses to run while it is `CHANGE_ME`.

## Running it

The inventory points at the hub's overlay address, `10.99.0.1`: the
control machine sits in a site LAN and reaches the hub through its site
router.

```bash
# First run: no router is connected yet, so reach the server on its public
# address (TCP 22 temporarily open in the provider's cloud firewall)
uv run ansible-playbook playbooks/hub.yml -e ansible_host=<public-ip>

# Afterwards, from a site LAN
uv run ansible-playbook playbooks/hub.yml

# Dry run
uv run ansible-playbook playbooks/hub.yml --check --diff

# Lint and syntax check (no test suite; ansible-lint is the gate)
bash scripts/smoke.sh all
```

After the first run, paste each router's `.rsc` (below). Once
`ssh ops@10.99.0.1` works from a site LAN, close public SSH in the
provider's cloud firewall: inbound `UDP 51820` from anywhere and **no**
rule for TCP 22. The cloud firewall is managed in the provider's panel,
not by this playbook — nftables accepts TCP 22 unconditionally. Emergency
access is the provider's web console.

## Adding a peer

Append to `peers:` in `group_vars/all/network.yml`:

```yaml
  # a site router: routes its LAN, gets a MikroTik snippet
  - name: site_c
    address: 10.99.0.13
    lan_supernet: 10.3.0.0/16

  # a host peer (management device or server): no LAN, gets a .conf
  - name: mgmt-thinkpad
    address: 10.99.0.21
```

Re-run the playbook. Peer changes are applied with `wg syncconf`, so
**existing sessions are not interrupted** — check with
`wg show wg0 latest-handshakes` before and after. Then take the peer's
config from the hub:

```bash
sudo cat /etc/wireguard/peers/site_c.rsc         # MikroTik: paste in Safe Mode
sudo cat /etc/wireguard/peers/mgmt-thinkpad.conf # import into the WireGuard app; on a
                                                 # Linux server: /etc/wireguard/wg0.conf,
                                                 # systemctl enable --now wg-quick@wg0
```

A new site changes every other router's `allowed-address` and routes as
well: paste the regenerated `.rsc` on **every** site router. The snippets
are idempotent. Host peers need their `.conf` refreshed too (their
`AllowedIPs` lists every site LAN). Adding a host peer changes nothing on the
routers or on other peers.

For phones, render the config as a QR code on your own machine (the hub has
no `qrencode`):

```bash
ssh <hub> sudo cat /etc/wireguard/peers/mgmt-phone.conf | qrencode -t ansiutf8
```

Every private key stays on the hub; the rendered files are `0600` and
never leave it except as you copy them.

Removing a peer: delete its block and re-run. `wg syncconf` drops it from
the interface. The key files stay in `/etc/wireguard/peers/` — delete them
to make the removal final.

### Rotating a peer's key

```bash
sudo rm /etc/wireguard/peers/<name>.{priv,pub,psk}
```

Re-run the playbook — the `creates:` guards only skip keys that exist, so
the missing set is regenerated and everything downstream is re-rendered.
Deliver the new config to the peer.

## Verifying the hub

```bash
sysctl net.ipv4.ip_forward                     # 1
systemctl is-active wg-quick@wg0 wg0-routes nftables prometheus-node-exporter
sudo wg show                                   # handshake per peer, under 2 min
ip route show | grep wg0                       # overlay + one route per site LAN
curl -s 10.99.0.1:9100/metrics | head -3       # node_exporter (from the overlay or a LAN)
sudo nft list ruleset                          # one inet filter table, no nat
```

Site-to-site: from a host in site A's LAN, ping a host in site B's LAN.

## How it is put together

**Keys.** Generated on the hub, guarded by `creates:` — an existing key
is never regenerated, so a re-run cannot break a paired peer. The hub is
the source of truth for all private material; tasks that touch it use
`no_log`.

**`Table = off` in `wg0.conf`.** Route management is deliberately kept
out of `wg-quick` so that peer changes can be applied with
`wg syncconf wg0 <(wg-quick strip /etc/wireguard/wg0.conf)` instead of
bouncing the interface and dropping every session. No peer has an
`Endpoint` on the hub; it learns them from handshakes.

**Routes** live in `/usr/local/sbin/wg0-routes.sh`, driven by
`wg0-routes.service`, which is `BindsTo=wg-quick@wg0.service` — if
WireGuard goes away the routes go with it, so nothing points at a dead
interface.

**nftables** is one `inet filter` table with `policy drop` on input and
forward. Input accepts WireGuard, SSH, ICMP and node_exporter on wg0.
Forward accepts only `wg0 -> wg0` plus MSS clamping (`tcp flags syn tcp
option maxseg size set rt mtu`), which prevents stalled sessions over
PPPoE and VPN paths. The ruleset is validated with `nft -c -f` before it
is applied: a malformed one applied directly can lock you out of the host.

**Forwarding.** `/etc/sysctl.d/99-wg-hub.conf` enables IPv4 forwarding and
the runtime value is asserted: with forwarding off the kernel drops
forwarded packets before nftables sees them while SSH keeps working.

**Metrics.** `prometheus-node-exporter` bound to the overlay address,
port 9100, system metrics only. A drop-in orders it after `wg-quick@wg0`:
bound to the overlay address, it otherwise races wg0 at boot and hits its
start limit within a second.

## Troubleshooting

**A site LAN is unreachable**

```bash
sysctl net.ipv4.ip_forward              # 0 -> forwarded packets are dropped
                                        #      before nftables sees them, while
                                        #      SSH to the hub still works
sudo wg show wg0 latest-handshakes      # no handshake -> keys/endpoint on the
                                        #      router, or UDP 51820 closed in
                                        #      the cloud firewall
ip route show | grep wg0                # missing -> systemctl restart wg0-routes
sudo nft list chain inet filter forward
```

On the router: `/interface wireguard peers print` (handshake, allowed-address)
and `/ip route print where comment~"via hub"`.

**Logs**

```bash
journalctl -u wg-quick@wg0 -u wg0-routes -u nftables -u prometheus-node-exporter --since "1 hour ago"
journalctl -k | grep "nft_forward_drop\|nft_input_drop"
```

## Reinstalling the hub

`/etc/wireguard` is the source of truth for every peer's private key.
Restore it and all peers reconnect unchanged; lose it and every peer must
be re-paired.

```bash
# While the hub is alive (from a site LAN)
ssh ops@10.99.0.1 'sudo tar czf - /etc/wireguard' > hub-keys.tgz

# After reinstalling the OS: create the ops account (INSTALLATION.md), then
scp hub-keys.tgz ops@<public-ip>:/tmp/
ssh ops@<public-ip> 'sudo tar xzf /tmp/hub-keys.tgz -C / && rm /tmp/hub-keys.tgz'

# The host key changed and host_key_checking is on
ssh-keygen -R <public-ip>; ssh-keygen -R 10.99.0.1

uv run ansible-playbook playbooks/hub.yml -e ansible_host=<public-ip>
```

`hub-keys.tgz` holds every private key in the network — keep it out of
the repository and delete it once restored.
