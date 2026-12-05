# 07: Remote View on its own read-only port

**What to build:** cDashboard listens on two ports. The home-network port works as before. The remote port serves the same Overview as a Remote View: everything is visible, but its API has no way to run a Control at all (not merely hidden buttons). This is the port the Cloudflare tunnel will point at, since tunnel traffic arrives from the same Pi and can't be told apart by address.

**Blocked by:** 06 (Controls for lights and scenes)

**Status:** ready-for-agent

- [ ] Both ports are set in the config file
- [ ] The remote port serves the same Overview, live-updating, with Controls shown as unavailable
- [ ] Every attempt to run a Control through the remote port is rejected
- [ ] Main-harness test proves the remote port rejects every Control while the home port still accepts them
