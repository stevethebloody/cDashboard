# 02: All Places, live and self-refreshing

**What to build:** The Overview shows weather for every Place in the config file, in order. Weather refreshes at startup and about every 20 minutes. Changes are pushed to every open browser without a reload, and a browser reconnects by itself after the server restarts or the network drops.

**Blocked by:** 01 (Weather for one Place on the Overview)

**Status:** ready-for-agent

- [ ] Every configured Place appears, labelled with its name, in config order
- [ ] Weather is fetched at startup and again roughly every 20 minutes (verified with the fake clock)
- [ ] An updated reading reaches an already-open browser without a reload
- [ ] A browser left open reconnects on its own after a server restart and picks up current data
