# UltimatePower Card

**English** · [Česky](README.cs.md) · [Deutsch](README.de.md)

[![SolarML pilot](https://img.shields.io/badge/SolarML-join%20the%20pilot-F7B500.svg)](https://solarml.cz/en/pilot?utm_source=github&utm_medium=readme&utm_campaign=ultimatepower)

A Home Assistant dashboard card that shows where your energy is flowing right now: solar production, house consumption, batteries and the grid, with animated flows and an energy balance you can page through. The layout follows the energy monitor known from Loxone.

<p>
  <img src="https://raw.githubusercontent.com/Developer089/UltimatePower-Card/main/docs/images/preview-dark-en.png" width="380" alt="Card in the dark theme: solar production feeding the house, the batteries and the grid">
  <img src="https://raw.githubusercontent.com/Developer089/UltimatePower-Card/main/docs/images/preview-light-en.png" width="380" alt="Card in the light theme: batteries and the grid feeding the house in the evening">
</p>

The screenshots use demo data.

> **Status:** early development (v0.x). Options may change before the first stable release.

## Features

- **Four main nodes around a central hub:** production, consumption, battery and grid. The card fits one dashboard column.
- **Any number of PV strings, batteries and appliances.** Strings sit in a row above production; batteries (with a state-of-charge ring) and appliances hang below their node.
- **Colours with one meaning:** green is your own energy (production, battery, export), orange is consumption and grid import. Idle nodes turn grey.
- **Animated flow:** dots run from the source to the consumer and speed up steeply with power. A node that supplies energy pulses outwards, a node that draws energy pulses inwards.
- **No house sensor needed:** the house load is computed from PV, grid and battery. Whatever your listed appliances do not cover is shown as "Other".
- **Energy balance:** production, consumption, grid import and export, self-sufficiency and self-consumption per day, week, month or year. Page into the past with the arrows or by swiping the chart. The section can be switched off.
- **Batteries either way:** one signed power sensor, or separate charge and discharge sensors.
- Click a node to open its Home Assistant detail. English, Czech and German labels, light and dark theme.

Not yet available: visual config editor, custom colours and icons.

## Smarter control with SolarML (pilot program)

SolarML is an add-on for Home Assistant that plans and controls your battery, inverter, EV charger and water heating from the PV forecast, your household consumption and electricity prices. It has its own view of energy flows and statistics, so it does not need this card; the card is for those who want the same kind of overview on a Home Assistant dashboard. The two are independent, and this card stays fully usable without SolarML.

We're looking for pilot testers with solar PV and Home Assistant. **[Join the pilot →](https://solarml.cz/en/pilot?utm_source=github&utm_medium=readme&utm_campaign=ultimatepower)**

## Installation

### HACS

[![Open this repository in HACS](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=Developer089&repository=UltimatePower-Card&category=plugin)

The button opens the repository in HACS on your Home Assistant. Or add it by hand:

1. HACS → **⋮** → **Custom repositories**.
2. Add `Developer089/UltimatePower-Card`, type **Dashboard** (called *Lovelace* in older HACS).
3. Find **UltimatePower Card**, download it and reload the browser.

### Manual

1. Download `ultimate-power-card.js` from the [latest release](https://github.com/Developer089/UltimatePower-Card/releases).
2. Copy it to `/config/www/ultimate-power-card/`.
3. Add a dashboard resource: `/local/ultimate-power-card/ultimate-power-card.js`, type **JavaScript module**.

## Configuration

The card is configured in YAML. Only `grid_entity` is required.

```yaml
type: custom:ultimate-power-card
name: Energy
grid_entity: sensor.grid_power

pv_strings:
  - { power_entity: sensor.pv_east, name: East }
  - { power_entity: sensor.pv_west, name: West }

batteries:
  # one signed sensor: positive = discharging
  - power_entity: sensor.battery_1_power
    soc_entity: sensor.battery_1_soc
    name: Battery 1
  # or two sensors that are both always positive
  - charge_entity: sensor.battery_2_charge_power
    discharge_entity: sensor.battery_2_discharge_power
    soc_entity: sensor.battery_2_soc
    name: Battery 2

appliances:
  - { power_entity: sensor.wallbox_power, name: Wallbox }
  - { power_entity: sensor.heat_pump_power, name: Heat pump }
  - { power_entity: sensor.boiler_power, name: Boiler }
```

### Sign conventions

- **Grid:** positive = import, negative = export. Use `grid_invert: true` if your meter reports it the other way round, or `grid_export_entity` if import and export are two separate sensors.
- **Battery:** positive = discharging, negative = charging. Use `invert: true` on a battery whose sensor is the other way round.
- **House load** is not read from a sensor. It is `PV + grid + battery`, so it is only right when all three are configured.

Power sensors may be in W or kW.

### Options

| Option | Default | Meaning |
|---|---|---|
| `grid_entity` | required | Grid power. Positive = import, negative = export. |
| `grid_export_entity` | – | Only when import and export are two separate, always-positive sensors. |
| `grid_invert` | `false` | Set when the grid sensor reports export as positive. |
| `pv_strings[]` | – | `power_entity`, optional `name`. |
| `pv_total_entity` | sum of strings | Total PV power, if you have a dedicated sensor. |
| `batteries[]` | – | `soc_entity`, optional `name`, and the power either as one signed sensor `power_entity` (positive = discharging, `invert` flips it) or as two always-positive sensors `charge_entity` + `discharge_entity`. |
| `battery_total_entity`, `battery_invert` | sum of batteries | Total battery power and its sign switch. |
| `battery_charge_entity`, `battery_discharge_entity` | – | Total battery power as two always-positive sensors. |
| `appliances[]` | – | `name`, `power_entity`, optional `on_threshold_w`. With `children` (a list of the same shape) the item becomes a group; `collapsed: true` starts it closed. See [Appliance groups](#appliance-groups). |
| `show_other` | `true` | Show the computed remainder of the house load. |
| `update_interval` | `1` | How often the card redraws live values, in seconds (1–20). Sensors are not read more often than they report. |
| `animation` | `auto` | `auto`: when the system asks for reduced motion, only the small flow dots move (they show the direction of energy) and the large dot and pulsing rings are hidden. `always` animates everything regardless, `off` never animates. |
| `animation_speed` | `1` | Multiplier for the flow speed. |
| `max_power` | `10000` | Power (W) at which the flow reaches full speed. |
| `show_w_not_kw` | `false` | Always show watts. |
| `show_statistics` | `true` | Show the energy balance section. |
| `statistics` | Energy dashboard | Override the energy sensors: `pv`, `grid_import`, `grid_export`, `battery_charge`, `battery_discharge` (one id or a list each). |
| `statistics.max_power_kw` | `100` | Highest power your installation can really reach, for example the main breaker of the house. A statistics row with more energy than that power could deliver in the time it covers is a counter glitch (the meter dropped to zero and came back) and is left out; the card says how many it skipped. |

### Appliance groups

<p align="center">
  <img src="https://raw.githubusercontent.com/Developer089/UltimatePower-Card/main/docs/images/groups-dark-en.png" width="380" alt="Appliances nested in groups below the house">
</p>

Appliances can be nested, for example main meter → flat → its appliances. Give an item `children` and it becomes a group. A click on the group hides or shows its children.

```yaml
appliances:
  - name: Ground floor
    power_entity: sensor.ground_floor_power      # sub-meter of the flat
    children:
      - { name: Washer, power_entity: sensor.gf_washer_power }
      - { name: Dryer, power_entity: sensor.gf_dryer_power }
  - name: First floor
    collapsed: true                               # closed until clicked
    children:                                     # no sub-meter: the group shows the sum
      - { name: Washer, power_entity: sensor.ff_washer_power }
      - { name: Dryer, power_entity: sensor.ff_dryer_power }
  - { name: Heat pump, power_entity: sensor.heat_pump_power }
```

A group with its own `power_entity` shows that sensor; without one it shows the sum of its children. "Other" at the end is the house load minus the top-level items, so children must not be listed a second time at the top level.

### Energy balance

The balance reads Home Assistant long-term statistics, the same data the Energy dashboard uses. By default the card takes the solar, grid and battery sensors configured in the Energy dashboard, so set that up first. To use other sensors, list them under `statistics`; they must be energy sensors (kWh) with `state_class: total_increasing`.

## Development

```bash
npm install
npm run watch     # rebuilds on save into dist/
```

Copy `dist/ultimate-power-card.js` into `/config/www/` of a development Home Assistant.

## License

Apache License 2.0 — see [LICENSE](LICENSE).
