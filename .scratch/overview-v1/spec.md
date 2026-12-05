# Spec: cDashboard v1, the Overview

Status: ready-for-agent

## Problem Statement

The Household has no single place to glance at the day. The Family Calendar lives in Google, the weather is on a separate site, and the state of the house (lights, doors, temperatures) is buried in Home Assistant's own app. To answer "what's on today, what's it like outside, and is everything in the house as it should be?" someone has to open three things on a phone.

The ready-made options don't fit. Home Assistant's dashboards tie every Widget to Home Assistant and its look. Homelab dashboards (Homepage, Homarr, MagicMirror²) are built for watching servers, not for a Household's day. The goal is a clean, unthemed dashboard that the Household can glance at, that others could install in their own homes, and that isn't locked to any one system.

## Solution

cDashboard v1 is a self-hosted web app running on the home Raspberry Pi. Any browser on the home network can open the **Overview**, which shows:

- the **Family Calendar**: today's and upcoming events
- the weather for each configured **Place**
- a hand-picked set of **Home State**, with **Controls** to switch lights and run scenes

Home State updates in near real time. The calendar and the weather refresh about every 20 minutes. Clicking a Control shows it **Pending** until the house confirms the change.

If a **Source** can't be reached, its Widgets go **Stale**: they keep showing their last known data, clearly marked as possibly out of date, and their Controls are disabled.

Away from home, the same Overview is available as a read-only **Remote View** through the existing Cloudflare tunnel. In Remote View no Control works.

v1 is used with keyboard and mouse. Touch input comes later, so the design avoids anything that would block it.

## User Stories

### Calendar

1. As a Household member, I want to see today's Family Calendar events on the Overview, so that I know what's happening without opening my phone.
2. As a Household member, I want to see upcoming Family Calendar events beyond today, so that I can plan ahead.
3. As a Household member, I want all-day events shown apart from timed events, so that I can tell at a glance which ones have a time.
4. As a Household member, I want event times shown in the Household's own time zone, so that events never land on the wrong hour or day because of how the calendar is configured in Google.
5. As a Household member, I want new or changed events to show up within about 20 minutes without anyone reloading the page, so that the board stays trustworthy.
6. As the person setting it up, I want the Overview to show only the Family Calendar, so that personal or work events never appear on a shared screen.

### Weather

7. As a Household member, I want to see the current conditions for each Place, so that I know what it's like outside here and where relatives live.
8. As a Household member, I want to see today's high, low and a short summary of the day's weather for each Place, so that I can plan the day.
9. As a Household member, I want each Place clearly labelled with its name, so that I never confuse home with somewhere else.
10. As a Household member, I want the weather to refresh about every 20 minutes on its own, so that it stays current.
11. As the person setting it up, I want to list the Places (name and coordinates) in the config file, so that each install can show its own Places.
12. As the person setting it up, I want to choose the units the weather is shown in, so that a Household outside the US can use it.

### Home State

13. As a Household member, I want to see the Home State that was picked for the Overview (lights, doors, temperatures and so on), so that I can tell at a glance whether the house is as it should be.
14. As a Household member, I want Home State to update within seconds of a change in the house, so that what the screen says is what the house is doing.
15. As the person setting it up, I want to hand-pick exactly which Home State items and Controls appear on the Overview, so that the screen isn't a wall of noise.
16. As the person setting it up, I want to give each Home State item a friendly label, so that the Household sees "Kitchen lights", not an internal ID.
17. As the person setting it up, I want to leave sensitive items such as locks and the garage off the Overview, so that nobody on the home network can operate them from the dashboard.

### Controls

18. As a Household member on the home network, I want to switch a light on or off from the Overview, so that I don't need the Home Assistant app for everyday things.
19. As a Household member on the home network, I want to run a scene from the Overview, so that one click sets up the room.
20. As a Household member, I want a Control I just used to show as Pending until the house confirms it, so that the screen never claims a change that hasn't happened.
21. As a Household member, I want the Widget to show the new state only once the Source confirms it, so that I can trust the screen.
22. As a Household member, I want a Control the house never confirms to stop being Pending after a short time, keep showing the last confirmed state, and say the Control didn't work, so that the screen never gets stuck or claims something false.
23. As a Household member, I want every Control to be usable with a keyboard and a mouse, so that v1 works on a laptop or desktop browser.
24. As a Household member, I want Controls to be large, clear targets that never rely on hovering, so that the design will work on a touchscreen later.
25. As a Household member, I want Controls disabled while their Widget is Stale, so that I don't press something that can't work.

### Stale

26. As a Household member, I want a Widget whose Source can't be reached to keep showing its last known data, so that a short outage doesn't blank the screen.
27. As a Household member, I want a Stale Widget clearly marked, with the time of its last good update, so that I know how far to trust it.
28. As a Household member, I want the Stale marker to give a plain-language reason, such as "Google sign-in expired" or "Home Assistant can't be reached", never a raw error like "HTTP 400", so that anyone in the house understands what's wrong.
29. As a Household member, I want the Stale marker to disappear on its own once the Source is reachable again, so that nobody has to fix the screen by hand.
30. As the person setting it up, I want the calendar to go Stale when the weekly Google sign-in expires, so that the marker is my cue to refresh the token.

### Remote View

31. As a Household member away from home, I want to open the Overview on my phone through the tunnel, so that I can check the calendar, weather and Home State from anywhere.
32. As a Household member in Remote View, I want to see everything the home network sees, so that being away doesn't mean seeing less.
33. As a Household member, I want no Control to work in Remote View, so that nobody on the internet can change anything in the house.
34. As the person setting it up, I want the remote entry point to have no way to run Controls at all (not merely hidden buttons), so that a bug can't open anything from the internet.

### Displays

35. As a Household member, I want to open the Overview in any browser on the home network, so that the first Display can be a laptop or desktop with no special hardware.
36. As a Household member, I want the Overview to keep itself current without reloading, so that a screen left open all day stays accurate.
37. As a Household member, I want the Overview to reconnect by itself after the server restarts or the network drops, so that an unattended screen recovers without help.
38. As a Household member, I want a clean, unthemed look, so that the board fits any room.

### Setup and portability

39. As the person setting it up, I want one config file that defines the Sources, the Family Calendar, the Places, the Household's time zone and what the Overview shows, so that setup lives in one place.
40. As the person setting it up, I want every secret (Home Assistant token, Google client details and refresh token, Pirate Weather key) supplied through environment variables, so that secrets never sit in the config file.
41. As the person setting it up, I want cDashboard to refuse to start with a clear message when the config file is invalid or a secret is missing, so that mistakes surface at deploy time instead of as a half-working screen.
42. As the person setting it up, I want cDashboard to ship as a container image that runs on ARM and x86, including as a Portainer stack on the Pi, so that it fits my homelab and other people's hardware.
43. As the person setting it up, I want the home-network entry point and the remote entry point on two separate ports, so that I can point the tunnel at the remote one only.
44. As the person setting it up, I want to refresh the Google sign-in by updating one environment variable and redeploying, so that the weekly chore is quick.
45. As someone installing cDashboard in another home, I want nothing about the original Household hardcoded, so that I can configure it for my own home.
46. As someone installing cDashboard in another home, I want Widgets to work with any Source that provides the right kind of data, so that I'm not forced to run Home Assistant or use Google.

## Implementation Decisions

- **One TypeScript codebase** holds both the server and the browser UI. It ships as a multi-architecture (ARM and x86) container image. The first Household runs it as a Portainer stack on the Raspberry Pi that also runs the Cloudflare tunnel. Containerizing comes after the app itself works.
- **Source-agnostic by design (see ADR 0001).** Widgets never depend on a particular Source. Each Source is an adapter that translates its system's data into cDashboard's neutral model. Nothing system-specific crosses the adapter boundary: for example, Home Assistant areas never turn into Rooms.
- **Source interface.** A Source declares which kind of data it provides. v1 has three kinds:
  - **Home State items:** an id, a friendly label, a kind (such as light, switch, scene, door, temperature) and a current value.
  - **Calendar events:** a title, a start and an end, and whether the event is all-day.
  - **Weather for a Place:** current conditions plus today's high, low and a short summary of the day.

  A Source either pushes changes (Home State) or is polled on a schedule (calendar, weather). A Source that supports Controls can carry out a Control and reports success only when it observes the resulting Home State.
- **v1 Sources:**
  - **Home Assistant:** base URL in the config file, long-lived access token from the environment. A push subscription keeps Home State in near real time.
  - **Google Calendar:** cDashboard's own OAuth connection, not through Home Assistant. The Google Cloud project stays in Testing mode, so the refresh token expires weekly. The token lives in an environment variable and is refreshed by hand.
  - **Pirate Weather:** API key from the environment.
- **Overview state.** The server holds the latest data from each Source in memory, each item stamped with the time of its last good update. Nothing is persisted. On restart, every Source is fetched again. There is no database.
- **Refresh timing.** Home State is pushed in near real time. Calendar and weather are polled about every 20 minutes and once at startup.
- **Stale.** A Source that fails a refresh, loses its push connection or rejects its credentials marks its Widgets Stale. Last known data is kept and the last-good-update time is shown. The Stale mark clears on the next success. While a Source is Stale, its Controls are disabled. Every Stale mark carries a plain-language reason written by the Source adapter, such as "Google sign-in expired" or "Home Assistant can't be reached". Raw HTTP status codes and error text never reach the screen.
- **Pending.** When a Control is used, the server marks it Pending and asks the Source to carry it out. Pending clears only when the Source reports the changed Home State. The Widget never shows the new state before that. If the Source hasn't confirmed within a short timeout (exact value decided during the build), the Control fails: Pending clears, the Widget keeps its last confirmed state, and it briefly says the Control didn't work.
- **Two entry points.** The home-network port serves the Overview and accepts Controls. The remote port serves the same Overview read-only, and its API has no way to run a Control. The Cloudflare tunnel points only at the remote port. The reason: the tunnel runs on the same Pi, so remote traffic arrives looking local and can't be told apart by address. Two ports fail safe. Cloudflare Access sign-in is set up in Cloudflare, outside cDashboard.
- **Live updates to the browser.** The server pushes Overview state changes to every open browser, so screens never need a reload. Browsers reconnect automatically after a drop.
- **Config.** One config file holds:
  - the Sources and their non-secret settings
  - the Family Calendar's id
  - the Household's time zone
  - the weather units
  - the Places (name and coordinates)
  - the ordered, hand-picked list of what the Overview shows, with friendly labels

  All secrets come from environment variables. The config and secrets are validated at startup, and startup fails with a clear message if anything is wrong.
- **Time zone.** All calendar times are shown in the Household's time zone from the config file, whatever time zone the calendar itself is set to in Google.
- **Browser UI.** Renders the Overview's Widgets from server state:
  - Stale Widgets carry a visible marker, their last-update time and a plain-language reason.
  - Pending Controls show their in-between state, and a failed Control briefly says so.
  - Every Control works with keyboard and mouse.
  - Targets are sized for touch, and nothing depends on hover.
  - The look is clean and unthemed.

## Testing Decisions

- **What a good test is:** it drives cDashboard through its public entry points and checks what a browser would receive. It never reaches into internal state, so the internals can be refactored without rewriting tests.
- **Seam 1 (main), the Source interface.** Tests run the real app (config loading, scheduling, Overview state, both entry points) with in-memory fake Sources and a fake clock. Scenarios:
  - The Overview contains exactly the configured items, in order, with their labels.
  - Calendar and weather refresh on the 20-minute schedule and at startup.
  - A pushed Home State change reaches the browser.
  - A failing Source goes Stale: last data kept, last-update time and a plain-language reason present, its Controls disabled. It recovers on the next success.
  - A Control is Pending until the fake Source confirms, and the new state appears only after confirmation.
  - A Control the fake Source never confirms stops being Pending after the timeout, keeps the last confirmed state, and is reported as failed.
  - The remote entry point serves the same Overview and rejects every attempt to run a Control.
  - Startup fails clearly on a bad config or a missing secret.
- **Seam 2, each real Source adapter.** The Home Assistant, Google Calendar and Pirate Weather adapters are each tested against saved API responses, with no live services. Cases:
  - Home Assistant states and change events become Home State items.
  - Google events, including all-day events and events in other time zones, become calendar events in the Household's time zone.
  - Pirate Weather responses become current conditions plus today's high, low and summary for a Place.
  - Error responses, including an expired Google sign-in, become plain-language reasons (never raw status codes), so the Source goes Stale with a readable explanation.
- **Not tested in v1:** Widget visuals are checked by eye.
- **Prior art:** none. The project is new, so these tests set the pattern.

## Out of Scope

- Rooms and Room-specific content. Every Display shows the Overview in v1.
- Touch input, and dedicated Display hardware (tablets, wall-mounted touchscreens). v1 Displays are ordinary browsers.
- Timers.
- A homelab view (TrueNAS, Portainer, Service Health). Planned as a dedicated view later.
- A settings screen. Setup is the config file plus environment variables.
- An iCal Source, and calendars other than the Family Calendar.
- Writing to the calendar.
- PIN-protected lock and garage Controls.
- Any Control in Remote View.
- Voice assistant, photos, drawing board, motion map.
- Publishing the Google Cloud project to "In production". A weekly manual sign-in is accepted.
- Installer documentation or support for other Households.

## Further Notes

- **Glossary and decisions:** vocabulary is defined in `CONTEXT.md`. The custom, source-agnostic approach is recorded in ADR 0001.
- **Weekly Google sign-in:** one way to get a fresh refresh token is Google's OAuth 2.0 Playground with "Use your own OAuth credentials" turned on and the Playground's address added as an allowed redirect on the Google client. Paste the token into the Portainer stack's environment and redeploy.
- **Family Calendar time zone:** the calendar is set to UTC in Google. cDashboard shows times in the Household's time zone regardless, but fixing the setting in Google is still worthwhile.
- **Reference configuration for the first Household:**
  - Places: home, Beaverton (MI), and Livonia (MI).
  - Locks and garage left off the Overview.
  - First Display: a laptop or desktop browser.
- **Look:** no theming of any kind until a theme is explicitly requested.
