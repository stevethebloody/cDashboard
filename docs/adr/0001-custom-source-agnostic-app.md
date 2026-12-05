# Custom, source-agnostic app instead of Home Assistant's dashboards

We're building cDashboard as its own app rather than a Home Assistant dashboard or an off-the-shelf homelab dashboard, because it has to be portable and source-agnostic: a household that doesn't run Home Assistant should be able to swap in a different Source without touching any Widget. The price is that we write and maintain an adapter for every Source ourselves, including ones Home Assistant already integrates (TrueNAS, Portainer).

## Considered Options

- **Home Assistant dashboards**: least code, and HA already reaches Portainer and TrueNAS, but it ties every Widget to HA and to HA's look.
- **Off-the-shelf dashboards** (Homepage, Homarr, MagicMirror²): quick to stand up, but homelab-oriented and not built around a Household's day.
- **Custom front end reading everything through HA's API**: rejected for the same reason as HA dashboards. HA would be the only possible Source.
