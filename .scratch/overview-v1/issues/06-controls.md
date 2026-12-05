# 06: Controls for lights and scenes

**What to build:** On the home network, Household members can switch lights and run scenes from the Overview using a keyboard or mouse. Controls are large targets that never rely on hover, ready for touch later. Using a Control makes it Pending; the Widget shows the new state only once the Source confirms the house changed. If no confirmation arrives within a short timeout, the Control fails: Pending clears, the last confirmed state stays, and the Widget briefly says it didn't work. Controls are disabled while their Widget is Stale. Which Controls appear is set by the hand-picked config (the first Household leaves locks and garage off).

**Blocked by:** 05 (Hand-picked Home State)

**Status:** ready-for-agent

- [ ] Lights can be switched and scenes run from the Overview with keyboard alone and with mouse alone
- [ ] A used Control shows Pending until the Source confirms; the new state appears only after confirmation
- [ ] An unconfirmed Control fails after the timeout, keeps the last confirmed state and says it failed
- [ ] Controls are disabled while their Widget is Stale
- [ ] Main-harness tests cover confirm, timeout and Stale-disabled cases with a fake Source
