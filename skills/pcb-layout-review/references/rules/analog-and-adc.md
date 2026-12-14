# Analog signals, ADC inputs, references

**Read when:** op-amps, ADC/DAC inputs, voltage references, sensor front-ends, low-level analog signals, current-output sense pins (IMON/IS).
**Also read:** `current-sense-shunt.md` for current sensing.

> *(new)* This category was added in the restructure and is not yet backed by project lessons; review it.

## Placement

- Analog front-end close to the sensor/connector or close to the ADC pin, whichever the datasheet favours; the anti-alias RC filter right at the ADC pin.
- Keep analog parts away from switching regulators, motor stages, clocks, and digital buses.
- Reference and its decoupling at the reference pin.

## Routing

- **Constant 0.254 mm width, end to end, on every layer** (the signal-trace rule in `board-defaults.md` section 3). Don't widen inner-layer segments: signal lines carry almost no current, so their resistance doesn't matter. Only an analog net that carries real current (excitation, reference feeding a load, analog supply) is sized from its IR-drop budget; ask the user before deviating.
- Analog traces short, over continuous GND, not parallel to digital or switching nets.
- Differential/ratiometric sensor lines routed as a pair.
- No digital return currents through the analog area: route digital traces around it rather than splitting the plane.

## Current-output sense (IMON, IS)

For a current-output sense pin (IMON/IS on eFuses, high-side switches, hot-swap controllers) whose resistor turns the current into a voltage that the ADC reads.

- **Sense resistor at the source pin, ground at the source:** put R_SENSE next to the IMON/IS pin. Its GND pad joins the GND pour beside the switch's GND pins (no trace, `board-defaults.md` section 6), with a stitching via close to it and away from load-return current paths.
- **Ground offset is the error term:** the ADC reads against the MCU ground, so any voltage between R_SENSE's GND and the ADC's GND adds directly to the reading. Keep the IMON route and both of its ground ends out of the path between the battery return and the high-current outputs. Record the error as offset / (sense ratio x R_SENSE) in amps `[COMPUTED]`.
- **The long run carries no current:** after R_SENSE the trace only feeds the ADC, so width and layer don't affect accuracy (constant 0.254 mm, any layer; between two GND planes is good shielding).
- **Noise:** route over continuous GND, away from switch nodes and switched outputs, not alongside SPI/clock lines for long stretches; cross them at 90°.
- **Filter and protection at the ADC pin:** series protection R, clamp, then the RC filter at the pin (`Placement` above); the filter capacitor's GND pad on the pour with a stitching via close to it.

## Verify

- Nothing switching or clocked routed through or under the analog area.
- IMON/IS: R_SENSE at the source pin, its GND pad on the pour beside the switch's GND; route clear of high-current return paths; filter at the ADC pin.
