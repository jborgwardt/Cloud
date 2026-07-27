# Cloud

Cursor cloud agent environment for Tailscale/Headscale bootstrap.

On install, Tailscale is installed if missing. On start, the agent joins the Headscale tailnet (`https://headscale.jail.sale`) as `cursor-agent`.

**Required secret:** set `HEADSCALE_AUTHKEY` in the Cursor dashboard (Cloud Agents → Secrets). Without it, start skips the tailnet join.
