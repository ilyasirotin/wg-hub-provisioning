---
name: run-wg-hub-provisioning
description: run, lint, syntax-check, test, verify wg-hub-provisioning Ansible playbooks for the site-to-site WireGuard hub
---

# run-wg-hub-provisioning

Ansible IaC project — no GUI, no server to start. The "app" is one playbook
(`playbooks/hub.yml`) and one role (`roles/hub`). The driver is
`scripts/smoke.sh`, which validates YAML/Jinja2 syntax and runs ansible-lint.
Applying anything to the real hub requires SSH to it over the overlay
(from a site LAN).

All paths are relative to repo root.

## Prerequisites

uv on PATH. `uv sync` builds `.venv/` from `uv.lock` — that is the whole
setup; `scripts/smoke.sh` and every `uv run` command sync it on their own.
No Galaxy collections are used.

## Run (agent path — primary)

```bash
cd ~/Projects/wg-hub-provisioning
bash scripts/smoke.sh            # syntax-check the playbook (default)
bash scripts/smoke.sh lint       # ansible-lint — exits non-zero on violations
bash scripts/smoke.sh all        # lint then syntax-check
```

The script auto-detects whether `~/.ansible/tmp` is writable. If not (e.g. in a
sandbox with a read-only home), it creates a `mktemp -d` directory and sets
`ANSIBLE_LOCAL_TEMP` automatically — no manual intervention needed.

**Expected output (success):**

```
==> ansible-lint
Passed: 0 failure(s), 0 warning(s) …
Lint OK.
==> syntax-check: hub.yml

playbook: playbooks/hub.yml
Syntax OK.
```

Ansible prints the playbook path and exits 0 — that IS the success output.
ansible-lint must stay clean at the `production` profile.

## Dry-run against the live hub (human path)

Requires reachability of the hub's overlay address `10.99.0.1` from a site
LAN (port 22, user `ops`, passwordless sudo). No secrets, no vault.

```bash
uv run ansible-playbook playbooks/hub.yml --check --diff
```

Expect zero changed tasks against a converged hub. Any diff in `wg0.conf`,
`nftables.conf` or `wg0-routes.sh` means a template drifted from the
deployed state — investigate before applying.

First run on a fresh server (no router connected yet, TCP 22 temporarily
open in the provider's cloud firewall):

```bash
uv run ansible-playbook playbooks/hub.yml -e ansible_host=<public-ip>
```

## Verifying the result

```bash
ssh ops@10.99.0.1 'systemctl is-active wg-quick@wg0 wg0-routes nftables prometheus-node-exporter'
ssh ops@10.99.0.1 'sudo wg show wg0 latest-handshakes'   # before and after a run
```

Applying peer changes must not reset handshakes — they are pushed with
`wg syncconf`, not by restarting the interface.

## Gotchas

- **`ANSIBLE_LOCAL_TEMP`, not `HOME`** — ansible ignores `HOME` for temp files;
  `scripts/smoke.sh` probes writability and falls back automatically.
- **`mktemp` needs a writable `/tmp`** — in a sandbox pass the writable path
  explicitly: `ANSIBLE_LOCAL_TEMP=/path/to/writable bash scripts/smoke.sh`.
- **`hub_public_endpoint: CHANGE_ME`** in `group_vars/all/network.yml` makes
  the role fail on purpose — set it to the server's public address.
