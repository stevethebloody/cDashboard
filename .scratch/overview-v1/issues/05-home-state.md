# 05: Hand-picked Home State

**What to build:** The Overview shows the Home State items hand-picked in the config file, each with its friendly label, from the Home Assistant Source. Home Assistant's base URL is in the config file and its access token comes from an environment variable. Home State is pushed in near real time, so a change in the house appears on screen within seconds. If the push connection drops, the Home State Widgets go Stale with a plain-language reason and recover on their own. Nothing Home Assistant-specific (such as its areas) leaks past the adapter.

**Blocked by:** 02 (All Places, live and self-refreshing), 03 (Stale Widgets with plain-language reasons)

**Status:** ready-for-agent

- [ ] Only the configured items appear, in config order, with their friendly labels
- [ ] A change in the house reaches an open browser within seconds
- [ ] Losing the connection marks the Home State Widgets Stale with a readable reason; reconnecting clears it
- [ ] Main-harness test: a fake Source pushes a change and the browser receives it
- [ ] Adapter tests: saved Home Assistant states and change events become Home State items
