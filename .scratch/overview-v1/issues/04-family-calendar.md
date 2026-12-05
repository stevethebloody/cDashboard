# 04: Family Calendar

**What to build:** The Overview shows today's and upcoming Family Calendar events from the Google Calendar Source. The Source uses cDashboard's own Google connection (not Home Assistant), with the client details and refresh token from environment variables (Testing mode; the token is refreshed by hand weekly). All times are shown in the Household's time zone, whatever the calendar is set to in Google, and all-day events are shown apart from timed ones. The calendar refreshes at startup and about every 20 minutes. When the sign-in has expired, the calendar Widget goes Stale with the reason "Google sign-in expired".

**Blocked by:** 02 (All Places, live and self-refreshing), 03 (Stale Widgets with plain-language reasons)

**Status:** ready-for-agent

- [ ] Today's and upcoming Family Calendar events appear on the Overview; no other calendar is shown
- [ ] Times appear in the configured Household time zone, even though the calendar is set to UTC in Google
- [ ] All-day events are visually separate from timed events and land on the right day
- [ ] Refreshes at startup and roughly every 20 minutes
- [ ] An expired or rejected sign-in makes the Widget Stale with "Google sign-in expired"
- [ ] Adapter tests with saved responses cover timed events, all-day events, other time zones and an expired sign-in
