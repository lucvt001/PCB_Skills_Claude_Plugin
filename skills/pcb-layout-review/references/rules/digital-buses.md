# Digital buses (I2C, SPI, UART, QSPI/SDIO, parallel buses, memory)

**Read when:** routing any multi-signal digital interface between ICs.
**Also read:** `differential-pairs-and-impedance.md` for differential buses, `crystals-and-clocks.md` for clock nets.

> Sections marked *(new)* were added in the restructure and are not yet backed by project lessons; review them.

## Placement

- Place source and destination with their pins facing each other so the bus doesn't cross itself; use the circuit review's topology (point-to-point, daisy chain, star, forbidden branches).
- *(new)* I2C pull-ups once per bus, near the master or the connector that leaves the board.
- Series termination resistors go at the driver end (SPI details below; same for QSPI and SDIO CLK).

## Routing (all buses)

- Topology and stub rules from the circuit review's layout handoff; edge rate can set SI risk even when the clock is slow.
- Parallel buses: topology and skew budgets come from timing, not visual symmetry; no needless meanders.
- Keep the bus on one reference plane; layer changes get a GND via per `general-rules.md` section 6.

## Common to UART, I2C and SPI

- **Constant 0.254 mm, end to end:** the signal-trace rule in `board-defaults.md` section 3 (no necking, no widening).
- **At most 2 vias per signal line.**
- **In1.Cu is the GND reference plane:** keep it solid under every bus trace (no voids, splits or slots under the route). Segments on B.Cu reference In2.Cu (also GND), so each layer change gets its GND via as above.

## UART

- **Keep TX and RX together:** route TX and RX as a pair on the same layer, parallel, at ~3 x trace width edge-to-edge spacing (~0.76 mm at 0.254 mm `[COMPUTED]`).
- **Separate from clocks and power:** UART lines near crystal oscillators or switching regulators pick up noise that corrupts data. Keep **5 mm** from crystals/oscillators, their traces, and switching-regulator nodes (SW node, inductor, hot loop).
- **Don't cross other traces.** If a crossing is unavoidable, cross on a different layer at **90°**.

## I2C

The main risk is crosstalk and interference from noisy sources, so SDA and SCL follow the UART rules:

- Route SDA and SCL as a pair on the same layer, parallel, at ~3 x trace width edge-to-edge spacing.
- Keep **5 mm** from crystals/oscillators and switching regulators.
- Don't cross other traces; if unavoidable, cross on a different layer at 90°.

## SPI

- **Length matching for fast SPI:** above **10 MHz** or for traces over **50 mm**, match MOSI and MISO to within **5 mm** of the SCLK length, to keep setup/hold margins.
- **Series resistors at the source:** **33-47 Ohm** on the master's outputs (MOSI, SCLK), within **5 mm** of the pin. They damp ringing on fast edges without slowing the data rate.
- **Short MISO:** MISO (slave driving back to master) is especially prone to ringing; keep it as short as practical, with no stubs.
- **Continuous ground:** SPI traces run over continuous GND; never route them across a plane gap.
- **Tight bundle:** route MOSI, MISO, SCLK parallel and close together. If crosstalk is a concern, run a GND trace between them, stitched to the plane with vias.
- **CS lines are flexible:** they can be longer and less tightly routed than the data lines.

## Verify

- Skew/length recorded only where a budget exists; stubs absent where forbidden.
- UART/I2C/SPI: one width per net end to end, <= 2 vias per signal, In1.Cu solid under the route, 5 mm clearance to crystals and switchers (UART/I2C), SPI length match and series resistor distance where they apply.
