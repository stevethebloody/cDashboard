# 09: Run on the Pi under Portainer

**What to build:** The first Household's cDashboard runs as a Portainer stack on the Raspberry Pi, using the portable image. The home port is reachable from browsers on the home network. The Cloudflare tunnel points only at the Remote View port, behind Cloudflare Access sign-in (set up in Cloudflare). Refreshing the weekly Google sign-in is a matter of updating one environment variable in the stack and redeploying.

**Blocked by:** 08 (Portable container image)

**Status:** ready-for-agent

- [ ] The stack runs on the Pi from the portable image
- [ ] A browser on the home network opens the Overview with working Controls
- [ ] The tunnel reaches only the Remote View port, behind Cloudflare Access; Controls don't work there
- [ ] Updating the Google refresh token and redeploying brings the calendar back from Stale
