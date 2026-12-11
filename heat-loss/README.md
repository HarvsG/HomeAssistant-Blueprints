# Calculate Heat Loss

Estimates your home's heat loss rate in **Watts per Kelvin (`W/K`)** and projected **Heat Pump Peak Design Power (`kW`)** every hour using Home Assistant's `recorder.get_statistics`.

---

## Blueprint

### [`calculate_heat_loss.yaml`](./calculate_heat_loss.yaml)

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FHarvsG%2FHomeAssistant-Blueprints%2Fblob%2Fmain%2Fheat-loss%2Fcalculate_heat_loss.yaml)

**Minimum Home Assistant version:** `2024.10.0`

---

## Outputs

Create `input_number` helpers for whichever outputs you want to track:

| Output | Unit | When It Updates | What It Measures |
| :--- | :---: | :--- | :--- |
| **Actual Heat Loss** | `W/K` | Every valid hourly run | Real-world day-to-day heat loss over the analysis window, including internal gains and any ventilation losses. |
| **Theoretical Fabric Heat Loss** | `W/K` | Clean, steady windows only | Steady-state building envelope Heat Transfer Coefficient (HTC), gated by minimum ΔT, bounded indoor drift, and closed external openings. |
| **Heat Pump Design Heat Loss** | `W/K` | Clean, steady windows only | Net active heating load per Kelvin required from the heating system (excluding continuing background electricity and occupant gains). |
| **Heat Pump Peak Design Power** *(Optional)* | `kW` | Clean, steady windows only | Projected peak heat output required at your configured **Design Outdoor** and **Design Indoor** temperatures. |
