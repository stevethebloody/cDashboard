# 01: Weather for one Place on the Overview

**What to build:** The thinnest working version of cDashboard. Running the app from its code (no container yet) and opening it in a browser shows the Overview with one weather Widget for one Place: current conditions, today's high, today's low and a short summary, from the Pirate Weather Source. The Place, units and Household time zone come from the config file. The Pirate Weather key comes from an environment variable. This sets up the TypeScript codebase (server plus browser UI), the Source interface (ADR 0001: Widgets never depend on a particular Source), and the main test harness: the real app with fake Sources and a fake clock.

**Blocked by:** None (can start immediately)

**Status:** ready-for-agent

- [ ] Opening the app in a browser shows a weather Widget for the configured Place with current conditions, high, low and summary
- [ ] The Place name, coordinates, units and time zone come from the config file; nothing about the original Household is hardcoded
- [ ] The Pirate Weather key is read only from an environment variable
- [ ] The app refuses to start, with a clear message, when the config file is invalid or a secret is missing
- [ ] The weather Widget depends only on the Source interface, not on Pirate Weather
- [ ] The main test harness runs the real app with a fake weather Source and a fake clock, and asserts on what the browser receives
- [ ] The Pirate Weather adapter is tested against saved API responses
- [ ] Clean, unthemed look; nothing depends on hover
