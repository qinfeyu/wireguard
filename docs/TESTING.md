# Testing checklist: before running this on a real firewall

Follow these steps in order. Don't skip to a later step just because an
earlier one looked fine — each one catches a different class of
mistake, and the cheap checks should always run before the expensive
ones.

Run every command from the project root (the folder containing
`wireguard.yml` and `inventory/`).

---

## 1. Static checks (zero risk, no server contacted)

```bash
# YAML / playbook syntax
ansible-playbook -i inventory/hosts.yml wireguard.yml --syntax-check
```

```bash
# Linting (bad practices, deprecated syntax) — optional but recommended
pip install --user ansible-lint
ansible-lint wireguard.yml
```

**Pass criteria:** no errors. Fix anything reported before moving on.

---

## 2. Dry run against the real inventory (no changes applied)

```bash
ansible-playbook -i inventory/hosts.yml wireguard.yml --check --diff
```

- `--check` reports what *would* happen without applying it.
- `--diff` shows the exact line-by-line config change.

**Caveat:** the preflight `assert` tasks and the `wg show` /
`wg show ... dump` commands in this playbook are read-only, so they
run for real even in check mode — that's expected and safe. What you're
checking for here is: does the diff show only the change you actually
intend, and do the preflight checks pass (or fail with a message that
makes sense to you)?

**Pass criteria:** diff is empty, or exactly the change you expect.
No unexpected `FAIL` messages from the preflight asserts.

**Do not proceed past this step until the diff looks right.** Go to
step 3 before trying `--check` again if anything looks off — don't
iterate against production.

---

## 3. Full run against a disposable test VM (not a real firewall)

Spin up a throwaway Debian VM (cloud instance, VirtualBox, Proxmox —
anything with a real kernel, not a lightweight unprivileged container,
since WireGuard needs real network-namespace/kernel support).

Generate throwaway test keys — never reuse real firewall keys for this:

```bash
wg genkey | tee test-fw-private.key | wg pubkey > test-fw-public.key
wg genkey | tee test-peer-private.key | wg pubkey > test-peer-public.key
```

Create a separate test inventory (keep this out of git — it's scratch):

```yaml
# inventory/test.yml
all:
  children:
    firewall:
      hosts:
        test-fw:
          ansible_host: <your-test-vm-ip>
          wg_address: "10.10.99.1/24"
          wg_private_key: "<contents of test-fw-private.key>"
          wg_peers:
            - name: test-peer
              public_key: "<contents of test-peer-public.key>"
              allowed_ips: "10.10.99.2/32"
      vars:
        wg_interface: wg0
        wg_conf_dir: /etc/wireguard
        wg_listen_port: 51820
        wg_allow_override: false
        wg_allow_peer_removal: false
```

Run it for real against only the test VM:

```bash
ansible-playbook -i inventory/test.yml wireguard.yml --limit test-fw
```

Then verify by hand, on the VM:

```bash
sudo wg show wg0
sudo systemctl status wg-quick@wg0
sudo cat /etc/wireguard/wg0.conf
```

**Pass criteria:** play completes with no failures; `wg show` lists
the test peer; the service is `active (running)` and enabled.

---

## 4. Deliberately break it, and confirm it refuses (test the safety net itself)

The whole point of this playbook is that it refuses destructive
changes by default. Prove that on the test VM — don't just trust the
code.

**Test A — interface identity mismatch:**

```bash
# Edit inventory/test.yml: change wg_address to something different
# from what's actually live (e.g. "10.10.98.1/24"), then run:
ansible-playbook -i inventory/test.yml wireguard.yml --limit test-fw
```

**Expected:** play **fails** with the Address/ListenPort/PrivateKey
mismatch message. Nothing is applied. Revert the var back when done.

**Test B — peer removal:**

```bash
# Edit inventory/test.yml: delete the test-peer entry from wg_peers,
# then run:
ansible-playbook -i inventory/test.yml wireguard.yml --limit test-fw
```

**Expected:** play **fails** with the "peer(s) ... would be REMOVED"
message. Nothing is applied.

**Test C — explicit override actually works:**

```bash
ansible-playbook -i inventory/test.yml wireguard.yml --limit test-fw -e wg_allow_peer_removal=true
```

**Expected:** play **succeeds** this time, and `wg show wg0` on the VM
confirms the peer is actually gone.

**Pass criteria:** A and B fail with the expected message; C succeeds
and the live state matches. If any of these behaves differently,
something is wrong with the playbook logic itself — fix it and restart
from step 1 before going further.

---

## 5. Idempotency check

Run the same play twice in a row against the test VM:

```bash
ansible-playbook -i inventory/test.yml wireguard.yml --limit test-fw
ansible-playbook -i inventory/test.yml wireguard.yml --limit test-fw
```

**Pass criteria:** the second run reports no meaningful `changed`
tasks (aside from always-run read-only tasks like `wg show` or
`pause`, which show as `ok`/not applicable to idempotency). If the
template task shows `changed` again on an identical second run, your
vars or template produce unstable output (e.g. peer ordering differing
between runs) — fix that before running against production.

---

## 6. Backup before the first real run on an actual firewall

Even with all the checks above, take a manual snapshot first. This
costs nothing and means a mistake is recoverable even if every
automated check above somehow missed it.

On the real firewall, before running the playbook against it for the
very first time:

```bash
sudo cp -a /etc/wireguard /etc/wireguard.bak-$(date +%Y%m%d)
sudo wg showconf wg0 > ~/wg0-live-backup-$(date +%Y%m%d).conf
```

---

## 7. First real run — one firewall at a time, dry run first

```bash
# Dry run against just f1
ansible-playbook -i inventory/hosts.yml wireguard.yml --limit f1 --check --diff
```

**Pass criteria:** diff is empty or exactly what you expect, no
preflight failures.

Only then:

```bash
ansible-playbook -i inventory/hosts.yml wireguard.yml --limit f1
```

Verify manually on f1 (same commands as step 3), then repeat for f2
and f3 — one at a time, not all three in the same run, the first time
you ever apply this to each box.

---

## Summary table

| Step | Risk to production | What it catches |
|---|---|---|
| 1. Syntax check / lint | none | typos, bad YAML, bad practices |
| 2. `--check --diff` on real inventory | low (read-only) | confirms intended change matches reality |
| 3. Full run on disposable test VM | none | install/template/service logic actually works |
| 4. Deliberate mismatch + removal tests | none | preflight/verify actually refuse correctly |
| 5. Idempotency (run twice) | none | unstable templating |
| 6. Backup real firewall config | none (insurance) | recovery path if something still goes wrong |
| 7. `--limit <one host>` real run, dry run first | contained to one box | real-world edge cases specific to that box |

Don't run against all three firewalls in the same command until at
least one of them has been through steps 6–7 successfully on its own.
