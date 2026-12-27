# Home Energy Scene

A Home Assistant Lovelace card showing live home energy flow over a rendered
scene of my house: PV1 and PV2 panel banks, inverter, battery, grid power
pillar and home load, with animated flow lines, day/night artwork, garage open/closed scenes and a see-through roof.

> **Note:** the artwork is my actual house. This will not work with anyone
> else's house, so there is no point forking it. It is public only so HACS
> can install and update it.

## Install (HACS custom repository)

1. HACS → ⋮ → Custom repositories → add this repository as an **Integration**.
2. Install **Home Energy Scene**, restart Home Assistant.
3. Settings → Devices & services → Add integration → **Home Energy Scene**.
4. Add the **Home Energy Scene** card to a dashboard and pick your entities
   in the visual editor.

## Card configuration

| Option | Meaning |
|---|---|
| `pv1`, `pv2` | Panel string power sensors |
| `solar`, `solar_2` | Total solar (leave empty to add PV1 + PV2) |
| `home` | Home load (leave empty to calculate) |
| `grid_import`, `grid_export` | Grid power pair, or single `grid` sensor (positive = importing) |
| `battery_charge`, `battery_discharge` | Battery power pair, or single `battery` sensor (positive = discharging) |
| `battery_soc` | Battery charge level (%) |
| `invert_grid`, `invert_battery` | Flip sign conventions |
| `mode` | `auto` (follow sun), `theme`, `day`, `night` |
| `garage_door` | Garage door cover/sensor; scene shows door open or closed |
| `invert_garage`, `garage_default` | Flip door state / picture when no sensor |
| `roof_opacity`, `see_through` | See-through roof so inverter/battery show when shut |

## Licence

MIT. The house artwork is a rendering of a private home; please do not reuse
it to represent another property.
