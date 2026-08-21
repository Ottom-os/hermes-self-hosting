---
name: hermes-self-hosting
description: Use when operating a self-hosted Hermes VPS in Docker.
foundry:
  tier: free
  rarity: Epic
  license: MIT
---

# Hermes Self-Hosting (VPS / Docker container)

Operational knowledge for a Hermes instance running inside a Docker container on a rented VPS. The container runtime IS the service manager — systemd-based fixes inside the container do not apply.

## Core model

1. **Identify where you are.** Prompt `root@<12-hex>` = inside the container. A hostname like `root@srvNNNNNNN` = the Docker host. Confirm with `cat /proc/1/cmdline` — `/entrypoint.sh` means container PID 1.
2. **Container restart = Docker restart policy, set on the HOST:** `docker update --restart unless-stopped <container-id>`. Verify: `docker inspect -f '{{.HostConfig.RestartPolicy.Name}}' <container-id>`.
3. **Read `/entrypoint.sh` before designing fixes.** The stock Hermes container entrypoint already starts `hermes gateway run` at boot if config.yaml exists — so container-restart ⇒ gateway-restart. Don't rebuild what the entrypoint does.
4. **Residual gap:** entrypoint only fires at container boot. A gateway crash while the container stays up needs an in-container watchdog. **Proven pattern:** no `crontab` binary exists in the stock container — use a Hermes cron job instead: health-check script under `~/.hermes/scripts/<name>.sh` (cron requires paths relative to `~/.hermes/scripts/`), registered via cronjob tool with `no_agent=true`, `deliver='local'`, `schedule='every 5m'`. Script checks `pgrep -f "hermes gateway run"` AND an HTTP health check per web service (process-alive ≠ serving), restarts on failure, logs interventions only. This pattern covers any in-container service (gateway, custom dashes).
5. **Verify channel health before building on it.** When the user asks "is Telegram/gateway working?": `pgrep -fa "gateway run"` + `tail <logs>/gateway.log`. No process = restart it (below), don't troubleshoot Telegram config first.
6. **Getting the user to the host shell:** `exit` from the container shell; if the session drops, SSH to the VPS IP (credentials in the provider panel, or the provider's browser "Terminal/Console" which opens on the host).
7. **New service port unreachable externally?** Check in order: (a) process alive + bound `0.0.0.0` inside container (curl localhost OK), (b) host firewall `ufw allow <port>/tcp` on the host shell, (c) Docker port mapping — `docker port <container-id>` on the host shows what IS published; if the new port isn't listed, no firewall rule will help. Fix options: container recreate with `-p <port>:<port>` (brief downtime — get explicit approval), OR a **host-side socat forwarder systemd unit** (zero downtime; resolves container IP dynamically at start so it survives container restarts). Note the stock Hermes container maps its dashboard port to an EPHEMERAL host port (e.g. `4860/tcp -> 0.0.0.0:32768`) — always check `docker port` before assuming `<port>:<port>` identity. **Compose-managed containers break the naive IP template** — `{{.NetworkSettings.IPAddress}}` is empty under docker compose; use `{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}` in the forwarder ExecStart. **Host shell paste trap:** browser-based provider terminals split long pasted commands at wrap points and swallow heredoc terminators — never hand the user long one-liners or heredocs to paste; write files in-container under the shared data dir (host-visible via bind mount) and give SHORT commands only, one per step.
8. **User preference on access patterns:** some users reject SSH-tunnel workarounds (`ssh -L`) for viewing container-hosted dashboards — they want permanent public URLs, no live SSH session to babysit. Offer the socat forwarder (or container recreate) as the primary fix, not the tunnel.
9. **Agent-driven host admin:** when a host-side task needs >2 shell steps, stop walking the user through paste-by-paste shell surgery. Best option: **root SSH key auth** — user runs ONE command on the host (`ssh-keygen -t ed25519 -f /root/.ssh/id_ed25519 -N "" -q && cat /root/.ssh/id_ed25519`), pastes the private key block, then appends the pubkey to authorized_keys (`cat /root/.ssh/id_ed25519.pub >> /root/.ssh/authorized_keys`). From then on the agent SSHes directly and executes everything itself. Fallback: **Webmin** GUI (`setup-repos.sh --force` — piped stdin eats the y/N prompt; then `apt-get install -y webmin`, `ufw allow 10000/tcp`) — File Manager for multi-line file edits, Command Shell for short commands.
10. **Log infrastructure fixes as tickets the moment they're requested.** Host/infra repair sessions get a ticket ID at start and a decision-log entry at close; do not defer bookkeeping until the end.
11. **Separate persisted, loaded, and verified configuration state.** After `hermes config set`, read the value back, then trace whether the gateway reloads that setting per inbound message or only at startup. Do not prescribe a restart by habit. Report exactly which state is proven: saved, dynamically consumed, or behaviorally exercised.
12. **Do not create a session-reset catch-22.** Before recommending `/new` or `/reset`, inspect the current session and acknowledge whether the user already performed it. Never repeat `/new` as the next action after the user confirms they already started a new session; move to verifying the guardrail on the new session.
13. **Exclusive process-ownership: the agent NEVER kills a watchdog-managed service directly.** When the agent edits a service the watchdog guards, a kill+rebind races the watchdog's tick — it respawns an older in-memory build first, or the agent's `pgrep -f "path/server.py"` misses the real process (it runs as bare `python server.py`, no path prefix) and the agent kills ghosts while a survivor serves the OLD build. Symptom: "200 but my new code isn't there." The fix is NOT to race faster — it's to give the watchdog sole ownership of process lifecycle:
    - **Reload flag (routine code reloads):** agent `touch`es `<dir>/.reload-<svc>`; the watchdog detects it and performs the kill-by-port-owner + wait-for-free-port + rebind itself. Proven: 7s clean reload, agent issued zero kill commands.
    - **Monitor mode (long live debugging):** `<dir>/.watchdog-mode` = `monitor:<expiry_epoch>` (explicit epoch, NOT mtime — a long build heartbeats it). Watchdog observes + logs what it WOULD have done, acts on nothing. **Expiry failsafe:** expired flag ignored → watchdog snaps back to enforce and logs `mode-auto-restore`; the safety net can never stay off by accident.
    - **Audit:** one JSONL records reload-requests, mode changes, per-observation port-state/PID/cmdline/would-have-run. Alert on DOWN→UP→DOWN flapping (crash loop), not a static build-window DOWN.
    - The one rule that must not break: **agent drops intent flags; the watchdog executes ALL state changes.**

## Restarting the gateway inside the container

- Use the agent runtime's background terminal (`exec /opt/hermes/.venv/bin/hermes gateway run >> <logs>/gateway.log 2>&1`) — never `nohup ... &` wrappers if the runtime rejects shell-level backgrounding.
- Readiness check (separate call): `tail <logs>/gateway.log` and look for `set_my_commands OK` + `Gateway housekeeping started` before telling the user to test Telegram.
- Log timestamps in gateway.log are UTC — convert to the user's local tz when citing them.
- A `Received SIGINT as a planned gateway stop` entry means the previous gateway was deliberately stopped (e.g. user Ctrl+C during maintenance) — restart it before debugging anything else.

## Pitfalls

- Traefik `basicAuth` middleware rejects `openssl passwd -6` (SHA-512-crypt `$6$`) hashes — users get 401 with correct password. Generate bcrypt instead: `uv run --with bcrypt --no-project python -c "import bcrypt; print(bcrypt.hashpw(pw.encode(), bcrypt.gensalt()).decode())"`. The Traefik container has no `htpasswd` binary.
- Host SSH access from the container: keep the key under the container's data dir (e.g. `<data>/.ssh/<keyname>`), `ssh -i <key> root@<vps-ip>`. Traefik host config lives at the host's docker config dir (file provider, hot-reloads on save — always `cp` a `.bak` first).
- Don't propose `hermes gateway install --system` / systemd units inside a container — no init system; the install will refuse or silently not survive reboot.
- Don't propose editing the container shell's crontab for boot persistence — cron inside a container does not start the container.
- Always verify the fix with the `docker inspect` one-liner and have the user paste output before declaring a ticket closed.
- **Docker-baked source is not editable from inside the container:** the Hermes source at `/opt/hermes/` is baked into the Docker image (root-owned, agent user has no write permission). A write-safe-root env var may restrict patch/write tools to the data dir only. To modify gateway source code, use `docker exec` from the host via root SSH. But edits are **lost on container rebuild** — for durable changes, either build a custom image or use an external watchdog that works through the mounted data volume.
