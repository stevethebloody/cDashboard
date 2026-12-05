# 03: Stale Widgets with plain-language reasons

**What to build:** When a Source can't be reached, its Widgets go Stale. They keep showing their last known data, clearly marked, with the time of the last good update and a plain-language reason written by the Source adapter (for example "Pirate Weather can't be reached"). Raw HTTP codes and error text never reach the screen. The Stale mark clears by itself on the next successful refresh. Weather is the first Source to use it.

**Blocked by:** 02 (All Places, live and self-refreshing)

**Status:** ready-for-agent

- [ ] A failing weather Source leaves the last known data on screen, marked Stale, with its last-update time
- [ ] The marker shows a plain-language reason; no raw status codes or error text appear
- [ ] The Stale mark clears on the next success without a reload
- [ ] Main-harness test: fake Source fails, then recovers
- [ ] Adapter test: saved error responses become readable reasons
