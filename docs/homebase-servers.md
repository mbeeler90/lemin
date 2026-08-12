# Homebase Infrastructure — Server Memory

Operating memory for the two boxes running `homebase`, `homebase-test` and
`orchestration`. Oracle is live production; Hetzner is a cold standby kept only
for rollback.

> **Verification status:** the connection details below are as supplied by the
> owner and have **not** been verified by SSH. See
> [Verification status](#verification-status) before relying on service states.

## Server 1 — Oracle (LIVE production, default target)

| | |
|---|---|
| SSH | `ssh ubuntu@152.67.86.196` |
| Tailscale | `100.94.38.105` / `ubuntu-4gb-nbg1-1.tailf0cb51.ts.net` |
| Hostname reports as | `homebase` |
| OS / arch | Ubuntu 24.04, arm64 |
| Resources | 2 OCPU, 12 GB RAM |
| Privileges | user `ubuntu` has passwordless sudo |

Services:

| Service | Port | Role |
|---|---|---|
| `homebase` | 8770 | production PWA |
| `homebase-test` | 8771 | staging |
| `orchestration` | — | Telegram bot |

Repos: `/opt/homebase`, `/opt/homebase-test`, `/root/orchestration`

> The Tailscale name `ubuntu-4gb-nbg1-1.tailf0cb51.ts.net` collides with the
> Hetzner box's hostname (`ubuntu-4gb-nbg1-1`). The Tailscale node name appears
> to be a leftover from the migration. Confirm which box you are on with
> `hostname` after connecting — do not infer it from the name you dialled.

## Server 2 — Hetzner (OLD box, rollback only)

| | |
|---|---|
| SSH | `ssh root@91.98.236.22` |
| Hostname reports as | `ubuntu-4gb-nbg1-1` |
| OS | Ubuntu |
| Resources | 2 vCPU, 3.7 GB RAM |

The same three services exist here but are **stopped and disabled**.

## Access

Both boxes trust the SSH key `SHA256 ssh-ed25519
…IJ2HlZumS8i5UvfdYk6ilIrlFKicz33715rpkQVY/SIO` — the owner's personal key, not
a per-server key. Any machine that already has that key can reach both boxes.

`Permission denied (publickey)` means the machine you are on does not have the
key. That is not a server fault and not something to work around — tell the
owner so its key can be added.

## Rules

1. **Default to Oracle for all work.** Hetzner is a cold standby.

2. **NEVER start `orchestration.service` on Hetzner.** Two Telegram pollers
   sharing one bot token cause `409 getUpdates` conflicts, and commands then
   land on the wrong box nondeterministically. Before starting `orchestration`
   anywhere, run on **both** boxes:

   ```
   systemctl is-active orchestration
   ```

   `disabled` does **not** mean "not running" — a disabled unit will not start
   at boot but can still be running right now. Check `is-active`, not just
   `is-enabled`.

3. **All cron jobs and systemd timers are intentionally paused on both boxes.**
   Do not enable or re-create any without asking first.

4. **Do not decommission, wipe or cancel the Hetzner box.**

5. **Homebase deploy workflow:** branch → test on 8771 → owner approves →
   merge → deploy to prod 8770. **Never edit prod directly.**

## Verification status

Not yet verified. The session in which this file was written was a Claude Code
web/cloud container whose network policy permits outbound HTTPS through an agent
proxy only; direct TCP to port 22 times out, so neither box was reachable. No
SSH key was present in that container either.

The following are therefore **unconfirmed**: reported hostnames, uptimes, and
the active/inactive state of `homebase`, `homebase-test` and `orchestration` on
both boxes.

To verify, run from a machine holding the key above and record the results here:

```sh
for target in ubuntu@152.67.86.196 root@91.98.236.22; do
  echo "=== $target ==="
  ssh "$target" 'hostname; uptime; systemctl is-active homebase homebase-test orchestration'
done
```

Treat rule 2 as binding regardless of verification state.
