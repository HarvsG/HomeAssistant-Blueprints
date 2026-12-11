# Calculate Heat Loss

Estimates your home's heat loss rate in **Watts per Kelvin (`W/K`)** and projected **Heat Pump Peak Design Power (`kW`)** every hour using Home Assistant's `recorder.get_statistics` and `recorder.get_history` (HA **2026.12+**).

---

## Blueprint

### [`calculate_heat_loss.yaml`](./calculate_heat_loss.yaml)

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FHarvsG%2FHomeAssistant-Blueprints%2Fblob%2Fmain%2Fheat-loss%2Fcalculate_heat_loss.yaml)

**Minimum Home Assistant version:** `2026.12.0` (uses `recorder.get_history`).

---

## Outputs

Create `input_number` helpers for whichever outputs you want to track:

| Output | Unit | When It Updates | What It Measures |
| :--- | :---: | :--- | :--- |
| **Actual Heat Loss** | `W/K` | Every valid hourly run | Real-world day-to-day heat loss over the analysis window, including internal gains and any ventilation losses. |
| **Theoretical Fabric Heat Loss** | `W/K` | Clean, steady windows only | Steady-state building envelope Heat Transfer Coefficient (HTC), gated by minimum ΔT, bounded indoor drift, and closed external openings. |
| **Heat Pump Design Heat Loss** | `W/K` | Clean, steady windows only | Net active heating load per Kelvin required from the heating system (excluding continuing background electricity and occupant gains). |
| **Heat Pump Peak Design Power** *(Optional)* | `kW` | Clean, steady windows only | Projected peak heat output required at your configured **Design Outdoor** and **Design Indoor** temperatures. |

Every run also fires a `heat_loss_calculated` event carrying the full numeric breakdown (`actual_heat_loss_w_k`, `theoretical_heat_loss_w_k`, `design_heat_loss_w_k`, `design_power_kw`, `design_fabric_worst_case_kw`, `mean_delta_t_k`, `total_gas_kwh`, `heating_gas_kwh`, `excluded_dhw_gas_kwh`, `avg_occupants`, `openings_open_minutes`, `indoor_temp_change_k`, and `is_clean_steady_window`).

---

## Why HA 2026.12's `recorder.get_history` Matters

Prior to Home Assistant 2026.12, `recorder.get_statistics` could only query numeric `state_class: measurement` sensors, forcing users to maintain custom template helpers for boiler activity and window duty. Using a single batched `recorder.get_history` call, this blueprint:

- **Eliminates custom DHW-filtering duty helpers:** Accepts any native `sensor` (e.g. an `hvac_action` sensor reporting `heating`/`idle`), `binary_sensor`, or `switch` directly to exclude domestic hot water (DHW) fuel increments when space heating is idle. *(Note: `climate` entities only record their mode such as `heat`/`off` in state history, not `hvac_action`.)*
- **Fuel exclusion windows:** Accepts any number of `binary_sensor`s (e.g. showering, bathing, or gas cooking with an extractor fan) to exclude fuel consumption during periods when heat is lost outside the thermal envelope.
- **Accurate opening detection across restarts:** Inspects exact historical open/closed segments for all selected windows, doors, and covers across the full window instead of relying on `last_changed`.
- **Time-weighted occupancy:** Calculates the true time-weighted average occupant count over the full analysis window from `zone.home` (or any numeric occupancy entity) at a fixed `80 W` sensible heat per person rather than a single-point snapshot.
