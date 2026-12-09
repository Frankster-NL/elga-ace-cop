# Changelog

All notable changes to this project. Dates are in the format YYYY-MM-DD.

## [V1.1] – 2026-12-09

### Upgrade notes

- The helpers *Gas calorische waarde*, *Tzerra rendement* and *Stookgrens graaddagen* no longer have an `initial:` value. After updating, set them once under **Settings → Devices & services → Helpers**: 9.77 kWh/m³, your measured boiler efficiency (ours ~0.90) and 18 °C. From then on your values survive a restart.
- `warmtepomp_historie.yaml` is new. Adjust `climate.*`, `sensor.<zone>_*` and `weather.*` to your own entities before loading it.
- Reload template entities (or restart HA) after copying the packages and `custom_templates/warmtepomp.jinja`.

### Added

- `warmtepomp_historie.yaml`: long-term statistics for room temperature, setpoint, heat demand, heating curve, activity temperatures, operating states (% of time), outdoor humidity, and the Elga parameters HP000 and HP030 entered by hand.
- `CHANGELOG.md`.
- `.gitignore` for `secrets.yaml` and `.esphome/`.
- README section *Accuracy and known limitations* (EN and NL), based on several weeks of measurements.
- README section 6.3: check the ΔT offset in the installation (T4 − T1 should be ~0 K when water flows without heating).

### Changed

- **Gas split (`warmtepomp_warmwater.yaml`) v2.** Space heating is now detected from the measured boiler heat (≥ 0.5 kW) instead of the smart plug, which cannot see the boiler burning at low power. If hot water and space heating happen in the same P1 gas step, the space-heating share is the measured boiler heat ÷ (calorific value × boiler efficiency) and the rest is hot water. The old version split mixed steps by burner time, so space-heating gas during tapping went entirely to hot water.
- *Rendement Tzerra deze maand* only shows from 3 m³ space-heating gas a month, and *Rendement Tzerra gisteren* from 1 m³ a day. With less gas, mixed steps make the figure return the configured efficiency.
- Fallback boiler efficiency (used only when the helper has no value) set to 0.90 everywhere, the value measured over the season. It was 0.95 or 0.88, depending on the file.
- README: calibrate the PT1000s at operating temperature as well, for every sensor; calibrate the flow meters up to the flow the installation actually runs at.

### Fixed

- `input_number.elga_ace_hp000` could not hold negative values (range was 0–20 °C; HP000 can be set below zero). Range is now −20 to 20 °C.
- `input_number.elga_ace_hp030` maximum raised from 240 to 600 minutes, the range of the parameter.
- `warmtepomp_remeha.yaml` (2026-11-25): use the `heat_pump_*` sensors of the Remeha integration instead of `heating_energy_*`. The latter include the gas boiler, so COP and electricity were compared wrongly whenever the boiler assisted. README entity table updated.

### Known issues

See the README section *Accuracy and known limitations*. In short:

- After an *unavailable* blip, *Besparing warmtepomp totaal* restarts from the simple formula (totals × current prices).
- The seasonal Remeha comparison counts days on which Remeha reported incomplete figures.
- After every defrost the Elga starts the boiler for 2–3 minutes, even above HP000. This is measured correctly; it is a property of the Elga, not of this project.

## [V1.0] – 2026-11-21

First release: ESPHome config (ESP32, 4× MAX31865 PT1000, 2× YF-B6), Home Assistant packages for COP, comparison with the Remeha cloud, savings, hot-water split and degree days, dashboard, clean-slate script and 3D-printable enclosure.

[V1.1]: https://github.com/Frankster-NL/elga-ace-cop/compare/V1.0...V1.1
[V1.0]: https://github.com/Frankster-NL/elga-ace-cop/releases/tag/V1.0
