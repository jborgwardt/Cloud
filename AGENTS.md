# AGENTS.md

## Cursor Cloud specific instructions

This repo is not a buildable app — it is the **Tailscale/Headscale bootstrap** for the Cursor cloud agent VM. There is no compile/build/test/lint suite; the only "code" is two bash scripts wired up by `.cursor/environment.json` (`install` → `.cursor/tailscale-install.sh`, `start` → `.cursor/tailscale-start.sh`). See `README.md` for the high-level summary.

- **Dependency:** the `install` step installs the Tailscale client (`tailscale`/`tailscaled`) if missing. It is idempotent.
- **Running it (join the tailnet):** run `./.cursor/tailscale-start.sh`. It starts `tailscaled` and runs `tailscale up --login-server=https://headscale.jail.sale`. It **requires the `HEADSCALE_AUTHKEY` secret** — without it the script prints a skip message and exits 0 (no join). Set it in Cursor dashboard → Cloud Agents → Secrets.
- **Hostname collisions:** the node registers with `--hostname=cursor-agent`. If that name is already held by a prior (offline) node, Headscale appends a numeric suffix (e.g. `cursor-agent-2`). This is normal.
- **Benign health warning:** on the Cloud VM `tailscale status` reports a health warning about `connmark` iptables rules (`Extension CONNMARK ... missing kernel module`). This is expected here (restricted kernel) and does **not** break connectivity.
- **DERP relay is expected:** peer connectivity works via DERP relay; `tailscale ping` shows `pong ... via DERP` and `direct connection not established`. Direct (peer-to-peer) links usually can't form from the NAT'd Cloud VM, so relayed traffic is the normal/healthy state, not a failure.
- **Verify quickly:** `tailscale status` (BackendState should be Running) and `tailscale ping 100.64.0.1` (the `pi` node) or `tailscale ping 100.64.0.2` (`unraid`).
- **Lint substitute:** since there is no linter, sanity-check the scripts with `bash -n .cursor/tailscale-install.sh .cursor/tailscale-start.sh`.
