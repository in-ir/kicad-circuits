# Exercise 1: LED + resistor, simulated in KiCad

## Goal
Build a 3.3 V → resistor → LED → ground circuit, predict its current by hand, then check it in the ngspice simulator.

## Final circuit
- V1: DC source (Simulation library `VDC`), Value = 3.3
- R1: 120 Ω
- D1: LED, anode on top (toward V1 +), cathode at the bottom (toward ground)
- Ground: simulation symbol named `0`
- PWR_FLAG on the ground net

## Results
| Quantity | Hand calculation | Simulator |
|---|---|---|
| Current | (3.3 − 2) / 120 ≈ 10.8 mA | 10.6 mA |
| LED voltage | ~2 V | 2.03 V |

## Rules learned

### Electronics
1. **Ohm's law:** V = I·R. Size the resistor as R = (Vsupply − V_LED) / I_wanted.
2. **Current needs a closed loop.** It leaves the source +, passes through every part, and returns to the source −.
3. **A wire means "same electrical node".** Red circle on a pin = unconnected.
4. **Diodes conduct one way.** Current flows anode → cathode (the way the triangle points; the bar is the cathode). Reversed, about 0 mA flows.
5. **An LED needs a series resistor.** Its current rises exponentially with voltage, so without one it draws far too much.
6. **Diode law:** I = Is·(e^(V/(n·Vt)) − 1), Vt ≈ 26 mV. Solved for voltage: V = n·Vt·ln(I/Is). Silicon diodes drop ~0.65 V, LEDs ~2 V.
7. **A power symbol is a label, not a source.** It says which net a wire is on but creates no voltage. The simulator needs a real source such as `VDC`.
8. **Every circuit needs a ground (0 V reference).** Voltages are measured relative to it.

### KiCad workflow
1. Press **Esc** after placing anything, or the next click places another part.
2. Select tool = plain arrow. Check that you are not still in a placing tool if clicks do nothing.
3. Set Values in the Properties panel (R1 = 120, V1 = 3.3).
4. Save with Cmd+S before running ERC or the simulator.
5. **ERC** (Electrical Rules Check) finds drawing mistakes. "Power input pin not driven" is fixed by placing `PWR_FLAG` on that net.
6. **Simulation model:** each non-trivial part (diode) needs one. Open the symbol's properties, click Simulation Model..., choose Built-in SPICE model → Diode.
7. **Check Pin Assignments.** Symbol pins must map to the right model pins (K→K, A→A). Crossed pins run the diode backwards.
8. LED model values used: `n` = 2, `is` = 1e-19, which gives ~2 V at ~10 mA.

### Simulator
1. **OP (operating point):** one snapshot of all voltages and currents. Results appear in the console, with no plot.
2. **DC Sweep:** vary a source (V1 from 0 to 3.3 V, step 0.05) and plot a signal. Tick Plot next to `I(D1)` to see the curve.
3. Reading the I-V curve: near 0 current until the knee (~1.8 V), then steep rise, then a straight line once R1 limits the current.
4. SPICE current signs: I(V1) is negative because of SPICE's sign convention.

### Debugging checklist
- Simulator says "can't find model": the part has no simulation model.
- Current is about pA: a diode is backwards or the pin mapping is crossed.
- Both ends of the resistor at the same voltage: no current flows, so check the diode.
- Always **predict first**, then run. A mismatch tells you where to look.

## Next ideas
- Change R1 to hit exactly 10 mA.
- Turn this schematic into a PCB.
