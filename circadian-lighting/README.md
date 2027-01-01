# Circadian Lighting — Match Outside Colour Temperature

Automatically updates the colour temperature of your lights to match outside daylight based on `sun.sun` elevation — cool daylight during the day, warming gradually around sunset and overnight.

- **Forum Discussion (Blueprint)**: [Automatic circadian lighting - match your lights' color temperature to the sun!](https://community.home-assistant.io/t/automatic-circadian-lighting-match-your-lights-color-temperature-to-the-sun/472105)
- **Forum Discussion (Template Formula)**: [Template entity to guess the outside colour temperature](https://community.home-assistant.io/t/template-entity-to-guess-the-outside-colour-temperature/402510)

---

## Files in This Folder

### 1. [`match-color-temp-kelvin.yaml`](./match-color-temp-kelvin.yaml) *(Recommended — HA 2022.10+)*

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FHarvsG%2FHomeAssistant-Blueprints%2Fblob%2Fmain%2Fcircadian-lighting%2Fmatch-color-temp-kelvin.yaml)

Uses `color_temp_kelvin` (compatible with Home Assistant 2026.1+ after `kelvin` deprecation) and Kelvin `color_temp` sliders (`1500K`–`7000K`). Triggers when a targeted light turns on (`transition: 0`), on `sun.sun` elevation changes, and on a 15-minute fallback timer — with periodic updates debounced to **at most once every 10 minutes**, dynamic `2s`–`60s` transitions, and automatic skipping of bulbs already at the target colour temperature.

### 2. [`match-color-temp-mireds.yaml`](./match-color-temp-mireds.yaml) *(Legacy — Pre-2022.9 Mireds)*

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FHarvsG%2FHomeAssistant-Blueprints%2Fblob%2Fmain%2Fcircadian-lighting%2Fmatch-color-temp-mireds.yaml)

Legacy Mireds (`color_temp`) version preserved for historical reference and older Home Assistant installations.

### 3. [`sun-color-temp-template.yaml`](./sun-color-temp-template.yaml) *(Standalone Template Sensor)*

Standalone `template` sensor (`sensor.sun_colour_temp`) exposing the calculated outside colour temperature derived from `sun.sun` elevation.

For Kelvin output instead of Mireds, adjust `2200` and `4000` to your bulbs' range:

```jinja2
{{ [ [ (4791.67 - 3290.66/(1 + 0.222 * [ [ 0, state_attr('sun.sun', 'elevation') ] | max, 90 ] | min**0.81)) | int, 2200 ] | max, 4000 ] | min }}
```

---

## Zigbee Traffic Reduction & Dynamic Transitions

`match-color-temp-kelvin.yaml` minimises Zigbee radio traffic automatically with no extra configuration knobs:

1. **No-op commands skipped completely**: Before sending any `light.turn_on` call (both on individual bulb turn-on and on periodic updates), the target Kelvin is clamped to each bulb's own `[min_color_temp_kelvin, max_color_temp_kelvin]` and compared in Mireds. Any bulb already within `1 Mired` (`< 0.2 JND`) of its target receives **no command at all** — eliminating 100% of overnight and midday Zigbee packets.
2. **10-minute debounce across `sun.sun` elevation + 15-minute fallback timer**: Both `elevation_change` and `fallback_timer` (`minutes: '/15'`) share a 10-minute trailing cooldown, preventing 2-minute horizon bursts while keeping a regular fallback catch-up if any light falls behind. Individual `single_light_on` triggers still execute immediately in parallel.
3. **Dynamic transition time**:
   - **Bulb turning on (`single_light_on`)**: `transition: 0` so newly switched-on lights snap immediately to the current outside colour temperature.
   - **Periodic updates**: Driven by the bulb requiring the largest Mired shift (`clamp(round(max_ΔMired / 1.5), 2, 60)` seconds — e.g. `2s` for tiny midday drifts, `36s`–`49s` for steep 10-minute twilight shifts of `300`–`420 K`, capped at `60s` so ZHA's `is_transitioning` timer never buffers bound wall-switch `OnOff` reports for minutes at a time) in a single `light.turn_on` call.

---

## Requirements & Notes

1. **Working `sun.sun` integration** (enabled by default in Home Assistant).
2. **Colour-temperature capable bulbs** reporting `color_temp` in `attributes.supported_color_modes`.
3. **Brightness restoration**: On some Zigbee bulbs (e.g. IKEA Tradfri via ZHA), setting colour temperature as a bulb turns on can interrupt turn-on brightness. A configurable `brightness_action` runs 500ms later to restore brightness (only when a colour-temperature change was actually needed).
4. **Light groups**: Avoid targeting a light group if you turn on individual lamps in that room — calling `light.turn_on` on a group turns on every member of the group. (For multi-bulb ceiling fixtures, targeting the group can be desirable.)
