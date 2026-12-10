# Command reference

All commands for `wireguard.yml` (tags: `preflight`, `config`, `service`,
`verify`, `status`). Run from the project root — the folder containing
`wireguard.yml` and `inventory/`.

## Validation (no connection to any firewall)

```bash
# Check YAML/playbook syntax only
ansible-playbook -i inventory/hosts.yml wireguard.yml --syntax-check

# Lint for bad practices (if ansible-lint is installed)
ansible-lint wireguard.yml
```

## Dry runs (no changes applied)

```bash
# Full dry run, all firewalls
ansible-playbook -i inventory/hosts.yml wireguard.yml --check --diff

# Dry run, one firewall only
ansible-playbook -i inventory/hosts.yml wireguard.yml --limit f1 --check --diff
```

## Normal full run (preflight → deploy → service → verify)

```bash
# All firewalls
ansible-playbook -i inventory/hosts.yml wireguard.yml

# One firewall
ansible-playbook -i inventory/hosts.yml wireguard.yml --limit f2

# Two firewalls
ansible-playbook -i inventory/hosts.yml wireguard.yml --limit f1,f2
```

## Peer changes

```bash
# Add a peer: edit wg_peers in inventory/hosts.yml, then run normally — no
# flag needed, additions are always safe.
ansible-playbook -i inventory/hosts.yml wireguard.yml --limit f1

# Remove a peer: delete it from wg_peers, then explicitly allow the removal.
# Without the flag, the playbook refuses and tells you what it would remove.
ansible-playbook -i inventory/hosts.yml wireguard.yml --limit f1 -e wg_allow_peer_removal=true
```

## Interface identity changes (address / port / private key)

```bash
# Rekey, change address, or change listen port — requires explicit override,
# since this affects every peer connected to that firewall at once.
ansible-playbook -i inventory/hosts.yml wireguard.yml --limit f1 -e wg_allow_override=true
```

## Service control only (skips config deploy entirely)

```bash
# Stop WireGuard
ansible-playbook -i inventory/hosts.yml wireguard.yml --tags service -e wg_service_state=stopped

# Start it
ansible-playbook -i inventory/hosts.yml wireguard.yml --tags service -e wg_service_state=started

# Restart (always reports "changed" — that's expected for a restart action,
# not a sign something is wrong)
ansible-playbook -i inventory/hosts.yml wireguard.yml --tags service -e wg_service_state=restarted

# Reload (if your systemd/wg-quick version treats this as a distinct state)
ansible-playbook -i inventory/hosts.yml wireguard.yml --tags service -e wg_service_state=reloaded

# Disable from boot, without stopping it right now
ansible-playbook -i inventory/hosts.yml wireguard.yml --tags service -e wg_service_enabled=false

# Re-enable on boot
ansible-playbook -i inventory/hosts.yml wireguard.yml --tags service -e wg_service_enabled=true

# Any of the above scoped to one firewall
ansible-playbook -i inventory/hosts.yml wireguard.yml --tags service --limit f2 -e wg_service_state=stopped
```

## Config-only (reapply config/reload, skip the service-state task)

```bash
ansible-playbook -i inventory/hosts.yml wireguard.yml --tags config
```

## Preflight-only (pure safety check, read-only, reports mismatches)

```bash
ansible-playbook -i inventory/hosts.yml wireguard.yml --tags preflight
```

## Status (read-only `wg show`, no changes, safe anytime)

```bash
# All firewalls
ansible-playbook -i inventory/hosts.yml wireguard.yml --tags status

# One firewall
ansible-playbook -i inventory/hosts.yml wireguard.yml --tags status --limit f3
```

## Reading the generated config directly (outside the playbook)

```bash
# Via SSH
ssh <user>@<firewall-ip> "sudo cat /etc/wireguard/wg0.conf"

# Via Ansible ad-hoc command
ansible -i inventory/hosts.yml f1 -b -m command -a "cat /etc/wireguard/wg0.conf"

# Pull a copy back to your machine
ansible -i inventory/hosts.yml f1 -b -m fetch -a "src=/etc/wireguard/wg0.conf dest=./fetched-configs/f1-wg0.conf flat=yes"
```

## Combining flags (common real-world patterns)

```bash
# Dry run a peer removal before committing to it
ansible-playbook -i inventory/hosts.yml wireguard.yml --limit f1 --check --diff -e wg_allow_peer_removal=true

# Verbose output for troubleshooting (-v, -vv, -vvv for increasing detail)
ansible-playbook -i inventory/hosts.yml wireguard.yml --limit f1 -vv

# Ask for SSH password instead of using keys
ansible-playbook -i inventory/hosts.yml wireguard.yml --ask-pass

# Ask for sudo/become password
ansible-playbook -i inventory/hosts.yml wireguard.yml --ask-become-pass
```

## Quick reference table

| Goal | Command |
|---|---|
| Syntax check | `--syntax-check` |
| Dry run | `--check --diff` |
| Normal full run | *(no flags)* |
| Add a peer | *(edit vars, run normally)* |
| Remove a peer | `-e wg_allow_peer_removal=true` |
| Change address/port/key | `-e wg_allow_override=true` |
| Stop service | `--tags service -e wg_service_state=stopped` |
| Start service | `--tags service -e wg_service_state=started` |
| Restart service | `--tags service -e wg_service_state=restarted` |
| Disable on boot | `--tags service -e wg_service_enabled=false` |
| Config only, no service change | `--tags config` |
| Safety checks only | `--tags preflight` |
| Status, read-only | `--tags status` |
| Scope to one host | `--limit f1` (or `f1,f2`) |

See `docs/TESTING.md` for the full safety-testing checklist before running
any of these against a real firewall for the first time.
