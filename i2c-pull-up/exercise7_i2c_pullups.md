# Exercise 7: I2C pull-ups (SDA and SCL)

*(This is "Ex 6: I2C pull-ups" in your own plan. The MOSFET switch took number 6 here, so this one is 7.)*

## Goal
The three modules on the fatigue monitor (**MAX30102**, **MPU-6050**, **SSD1306**) all talk to the Pico W over the same two wires, the **I2C bus**:
- **SDA:** the data line,
- **SCL:** the clock line.

Chips on an I2C bus can only pull a line **down**. Nothing in them drives it up again. Without a **pull-up resistor** on each line, the bus never goes high and no sensor answers.

In this exercise we:
- model a chip's I2C pin with an N-MOSFET (Exercise 6) and the wiring with a capacitor (Exercise 3),
- compare **1 kΩ, 4.7 kΩ and 47 kΩ** pull-ups: rise time, low level, power,
- find out which value to use at **100 kHz** and at **400 kHz**.

---

## Part 1: The ideas you need first

### Idea 1: Open-drain
Inside each chip, SDA and SCL are connected to the **drain** of a small N-MOSFET with its source on GND. That's the low-side switch from Exercise 6, and it's called an **open-drain** output:
- **MOSFET on:** the line is pulled to GND, a **0**.
- **MOSFET off:** the chip lets go. The **pull-up resistor** brings the line to 3.3 V, a **1**.

So a high gate gives a **low** line: the driver inverts.

### Idea 2: Why it's built that way
Several chips share each wire. If one drove 3.3 V while another drove 0 V, they would short the supply. With open-drain, the worst case is two chips both pulling low, which is harmless. It also lets a sensor answer on the same SDA line the Pico uses.

### Idea 3: The bus is a capacitor
Every pin, track and wire adds a little capacitance to GND: up to **10 pF per chip pin**, plus the wiring. Pico + 3 modules + short wires is roughly 50 to 100 pF. We use **C = 100 pF**. The I2C spec allows at most **400 pF**.

### Idea 4: The rising edge is Exercise 3 again
When the MOSFET lets go, the pull-up charges the bus capacitance: **τ = R × C**, the same curve as your RC filter.
- **Falling edge:** fast, the MOSFET pulls hard.
- **Rising edge:** slow, only the resistor pulls.

That's why I2C on an oscilloscope looks like **shark fins**.

### Idea 5: Rise time
I2C thresholds depend on the supply. At 3.3 V:
- below **0.3 × VDD = 0.99 V** counts as **0**,
- above **0.7 × VDD = 2.31 V** counts as **1**.

The **rise time t_r** is the time from 0.99 V to 2.31 V. From the RC formula, that's ln(0.7 / 0.3) = 0.847 time constants:

**t_r = 0.847 × R × C**

| Bus speed | Name | Maximum t_r |
|---|---|---|
| 100 kHz | Standard-mode | **1000 ns** |
| 400 kHz | Fast-mode | **300 ns** |

This sets the **largest** R you may use.

### Idea 6: Sink current
While a line is low, current flows from 3.3 V through the pull-up into the chip. The chip only guarantees a good low (**0.4 V or less**) up to **3 mA**. This sets the **smallest** R:

**R_min = (VDD − 0.4) / 3 mA**

### Idea 7: The trade-off
| | R too small | R too big |
|---|---|---|
| Rising edge | fast | too slow, may never reach 2.31 V |
| Low level | too high, chip overloaded | very low |
| Power | wasted | tiny |

**4.7 kΩ** is the usual middle.

### The circuit
```
  3V3 ───┬───────────────────┬────────────
         │                   │
        ┌┴┐ R1              ┌┴┐ R2
        │ │ 4.7k            │ │ 4.7k
        └┬┘                 └┬┘
  SCL ───┼────┬──────  SDA ──┼────┬───────
         │    │              │    │
         D   ═╪═ C1          D   ═╪═ C2
 G_SCL ─G Q1  │ 100p  G_SDA ─G Q2  │ 100p
         S    │              S    │
         │    │              │    │
  GND ───┴────┴──────────────┴────┴───────

  V1 = 3.3 V supply     V2 drives G_SCL     V3 drives G_SDA
```
On the real board only **R1, R2 and the connectors** exist. Q1, Q2 stand in for the chips, C1, C2 for the wiring.

---

## Part 2: Worked examples (by hand, before the simulator)

Conditions: **VDD = 3.3 V**, **C = 100 pF** per line, driver on-resistance **R_on ≈ 50 Ω**.

### Example A: Smallest allowed pull-up
R_min = (3.3 − 0.4) / 0.003 = **967 Ω**. So 1 kΩ is only just allowed.

### Example B: Largest allowed pull-up
R_max = t_r / (0.847 × C)

| Bus capacitance | 100 kHz (1000 ns) | 400 kHz (300 ns) |
|---|---|---|
| 50 pF | 23.6 kΩ | 7.1 kΩ |
| **100 pF** | **11.8 kΩ** | **3.5 kΩ** |
| 200 pF | 5.9 kΩ | 1.8 kΩ |

With 100 pF, **4.7 kΩ is fine at 100 kHz but too big for 400 kHz**. There, 2.2 kΩ is the better pick.

### Example C: Rise time
| R | τ = R × C | t_r = 0.847 τ | 100 kHz | 400 kHz |
|---|---|---|---|---|
| 1 kΩ | 100 ns | **85 ns** | ok | ok |
| 2.2 kΩ | 220 ns | **186 ns** | ok | ok |
| 4.7 kΩ | 470 ns | **398 ns** | ok | **too slow** |
| 47 kΩ | 4.7 µs | **3980 ns** | **too slow** | **too slow** |

### Example D: Low level, current and power (one line held low)
R_on and the pull-up form a divider (Exercise 2): V_low = 3.3 × 50 / (R + 50)

| R | I = 3.3 / (R + 50) | V_low | P = 3.3 × I |
|---|---|---|---|
| 1 kΩ | 3.14 mA | 157 mV | **10.4 mW** |
| 4.7 kΩ | 0.69 mA | 35 mV | **2.3 mW** |
| 47 kΩ | 0.070 mA | 3.5 mV | **0.23 mW** |

### Example E: How high does 47 kΩ get?
At 100 kHz the clock is high for 5 µs: 3.3 × (1 − e^(−5 / 4.7)) ≈ **2.16 V**. That is below 2.31 V, so the clock **never counts as a 1**.

At 400 kHz it's high for only 1.25 µs: about **0.77 V**. The bus is dead.

The Pico's **internal pull-ups** are about 50 to 80 kΩ, even weaker than this. That's why you need real resistors.

### Example F: Several modules, several pull-ups
Many breakout modules already carry their own pull-ups, often 4.7 kΩ. On one bus they are all **in parallel**: three modules with 4.7 kΩ give 4.7 / 3 = **1.57 kΩ**.
- Current: (3.3 − 0.4) / 1.57k = **1.8 mA**, still under 3 mA.
- Rise time: 0.847 × 1.57k × 100p = **133 ns**, fine at 400 kHz.

Add another 4.7 kΩ pair on your own board and you're at 1.18 kΩ (2.5 mA), close to the limit. So check the modules **before** fitting your own.

---

## Part 3: The circuit in KiCad

### Parts
| Ref | Symbol | Value | Footprint | Notes |
|---|---|---|---|---|
| R1, R2 | `R` | 4.7k | `R_0603_1608Metric` | pull-ups: R1 on SCL, R2 on SDA |
| V1 | `VDC` (Simulation_SPICE) | 3.3 | none | **Exclude from board** |
| V2, V3 | `VPULSE` (Simulation_SPICE) | settings below | none | **Exclude from board** |
| Q1, Q2 | `AO3400A` (Transistor_FET) | I2C_DRV | none | stand-in for the chips, **Exclude from board** |
| C1, C2 | `C` | 100p | none | stand-in for the wiring, **Exclude from board** |
| J1 | `Conn_01x04` | Pico | `PinHeader_1x04_P2.54mm_Vertical` | **Exclude from simulation** |
| J2 | `Conn_01x04` | Sensor | `PinHeader_1x04_P2.54mm_Vertical` | **Exclude from simulation** |
| — | GND, PWR_FLAG | | | |

We borrow the `AO3400A` symbol because you know its pins, but give it **different model parameters**. A real AO3400A is far stronger than a chip's I2C pin.

**References need a number.** Use R1, Q2, V3. In Exercise 6, `RG` gave "Item not annotated: RG?" in ERC because it had no number. Put the meaning in a net label instead.

### Step by step: the schematic
1. New project `ex7_i2c_pullups`, own folder, own repository.
2. **V1 +** to the tops of R1 and R2. V1 − to GND.
3. **R1** bottom to **Q1 D** and the top of **C1**. **R2** bottom to **Q2 D** and the top of **C2**.
4. **Q1 S**, **Q2 S** and the bottoms of C1, C2 to GND.
5. **V2 +** to **Q1 G**, **V3 +** to **Q2 G**. V2 − and V3 − to GND.
6. J1 and J2: pin 1 = `3V3`, pin 2 = `GND`, pin 3 = `SCL`, pin 4 = `SDA`.
7. Net labels: `3V3`, `SCL`, `SDA`, `G_SCL`, `G_SDA`. With labels, the plot list shows `V(/SCL)` instead of `V(Net-_Q1-D_)`.
8. `PWR_FLAG` on `3V3` and on GND.
9. Tick **Exclude from board** on V1 to V3, Q1, Q2, C1, C2, and **Exclude from simulation** on J1, J2.
10. **ERC**: 0 errors.

### VPULSE settings
Gate high = line **low**.

| Setting | V2 (clock), 100 kHz | V3 (data), 100 kHz | V2, 400 kHz | V3, 400 kHz |
|---|---|---|---|---|
| y1 | 0 | 0 | 0 | 0 |
| y2 | **3.3** | **3.3** | 3.3 | 3.3 |
| td | 5u | 7u | 1.25u | 1.75u |
| tr | 10n | 10n | 10n | 10n |
| tf | 10n | 10n | 10n | 10n |
| tw | 5u | 10u | 1.25u | 2.5u |
| per | 10u | 20u | 2.5u | 5u |

SDA changes only while SCL is low, as I2C requires for data bits. It's a simple 0, 1, 0 test pattern, not a full I2C message (no start, address or acknowledge).

### Step by step: SPICE models (built-in, no model file)
**Q1 and Q2 (both the same):**
1. **Simulation Model...** > **Built-in SPICE model**, Device **NMOS**, Type **VDMOS**.
2. Parameters:

   | Parameter | Value | What it does |
   |---|---|---|
   | `vto` | `1.0` | threshold (positive for N-channel) |
   | `kp` | `10m` | weak on purpose: a small chip transistor (Exercise 6 used 30) |
   | `rd` | `3` | drain resistance |
   | `rs` | `3` | source resistance |
   | `is` | `1p` | body diode saturation current |
   | `n` | `1.2` | body diode emission coefficient |
   | `rb` | `1` | body diode series resistance |
   | `bv` | `12` | body diode breakdown |
   | `cgs` | `5p` | gate-source capacitance |
   | `cgdmax` | `2p` | gate-drain capacitance, on |
   | `cgdmin` | `1p` | gate-drain capacitance, off |
   | `a` | `1` | how cgd moves between min and max |
   | `cjo` | `5p` | body diode capacitance |

   This gives R_on ≈ 50 Ω at a 3.3 V gate.
3. **Pin Assignments:** symbol **D** to model **D**, **G** to **G**, **S** to **S**. Check it on **both** transistors: the symbol's numbers are 1 G, 2 S, 3 D, the model's order is D, G, S.

R and C are simulated automatically.

### Step by step: simulation
**Check 1: 100 kHz with 4.7 kΩ**
1. **TRAN**, Time step **5n**, Stop time **40u**.
2. Plot `V(/SCL)` and `V(/SDA)`. Both start at 3.3 V (idle bus = high), fall sharply and rise with a small curve.
3. Zoom in on the rising SCL edge at 10 µs. Put cursors at **0.99 V** and **2.31 V**: the time between them is t_r, about 0.4 µs.
4. Read `V(/SCL)` at 9 µs (V_low) and `I(R1)` at 9 µs. Ignore the sign.

**Check 2: change the pull-ups**
1. Set R1 = R2 = `1k`, run, read the same values. Edges look almost square.
2. Set R1 = R2 = `47k`, run. SCL is now a shark fin that peaks at about **2.1 V**: never a valid 1.
3. For the 47 kΩ rise time use **SDA** (rising edge at 17 µs). It stays high for 10 µs, long enough to cross 2.31 V.

**Check 3: 400 kHz**
1. Put the 400 kHz values into V2 and V3, Stop time **10u**.
2. Run with `4.7k`, `2.2k` and `47k`.
3. At 4.7 kΩ the signal still *looks* fine (it peaks at 3.05 V), but t_r is over 300 ns. It may work on the bench, but it's out of spec.

**Check 4 (optional): a shorter bus**
Set C1 = C2 = `50p`, R = `4.7k`, 400 kHz. t_r drops to about 0.2 µs: back in spec. Set everything back to 100p and 4.7k afterwards.

### Results (fill in the simulator column)
| Quantity | Hand calculation | Simulator |
|---|---|---|
| t_r, 1 kΩ | 85 ns | |
| t_r, 2.2 kΩ | 186 ns | |
| t_r, 4.7 kΩ | 398 ns | |
| t_r, 47 kΩ (on SDA, 100 kHz) | 3980 ns | |
| t_r, 4.7 kΩ with 50 pF | 199 ns | |
| V_low, 1 kΩ / 4.7 kΩ / 47 kΩ | 157 / 35 / 3.5 mV | |
| Current when low, 1 kΩ / 4.7 kΩ / 47 kΩ | 3.14 / 0.69 / 0.070 mA | |
| Power when low, 1 kΩ / 4.7 kΩ / 47 kΩ | 10.4 / 2.3 / 0.23 mW | |
| SCL peak, 47 kΩ, 100 kHz | 2.16 V | |
| SCL peak, 47 kΩ, 400 kHz | 0.77 V | |
| ERC | | |
| DRC | | |

(I ran these exact parameters in ngspice 42: t_r = 88, 194, 414, 4143 and 215 ns; V_low = 160 / 34.6 / 3.5 mV; 3.14 / 0.695 / 0.070 mA; 10.4 / 2.3 / 0.23 mW; peaks 2.10 V and 0.70 V. Rise times come out about 4% longer than by hand, 8% at 50 pF, because the MOSFET adds a few pF of its own. Your KiCad numbers should match closely.)

### What to use on the fatigue monitor
- **100 kHz:** 4.7 kΩ.
- **400 kHz:** 2.2 kΩ, or 4.7 kΩ if the bus is short (under about 75 pF).
- **Only one set in total.** Measure first: with the modules connected and **power off**, measure from SDA to the 3.3 V pin with a multimeter. A few kΩ means the pull-ups are already there.
- **Check where each module's pull-ups go.** Some MAX30102 modules have a solder pad that selects 1.8 V or 3.3 V. For the Pico you want **3.3 V**: at 1.8 V the line stays below the 2.31 V needed for a 1.

### From schematic to PCB
1. **F8**. Only **R1, R2, J1, J2** should appear.
2. Put R1 and R2 next to each other, close to J1.
3. Keep SDA and SCL **short**: longer tracks mean more capacitance. 0.25 mm wide is plenty, the current is under 1 mA.
4. Put a **GND zone** on B.Cu.
5. Write `3V3 GND SCL SDA` on the silkscreen at both headers. Module pin orders **differ** (some start with GND, some with VCC), so compare with your module before plugging it in.
6. Edge.Cuts outline, route with **X**, **DRC** to 0 violations / 0 unconnected, **Alt+3** for the 3D check.

---

## Part 4: Things to watch for in KiCad

### Simulation (SPICE)
1. **VPULSE defaults to y2 = 1.** With a threshold of 1.0 V, a 1 V gate never turns the driver on properly. Set y2 to 3.3 on **both** sources.
2. **`100p`, not `100n`.** One letter makes the bus 1000 times slower.
3. **Change R1 and R2 together**, or you compare two different buses.
4. **Time step 5n.** The falling edges take only a few ns.

### PCB
1. Pull-ups go to **3.3 V**, never to 5 V (VBUS): the Pico's pins are 3.3 V only.
2. One pair of pull-ups per bus, not one per sensor.

### Lessons learned
- I2C lines are **open-drain**: chips pull low, the resistor pulls high.
- Rise time is just Exercise 3: t_r = 0.847 × R × C.
- **Sink current** sets the smallest R (about 1 kΩ at 3.3 V), **rise time** sets the largest.
- Faster bus or longer wires: use a smaller pull-up.
- Module pull-ups add up in parallel, so count them before adding your own.

---

## Debugging checklist
**In the simulator**
- **"Item not annotated":** a reference has no number. Use R1, not `RG`.
- **SCL and SDA stay near 3.3 V:** the MOSFET never turns on. y2 is still 1, or the gate label is missing.
- **A line never gets above about 0.66 V:** D and S are swapped, so the body diode holds the line down. Check Pin Assignments and wiring.
- **A line stays at 0 V:** the pull-up isn't connected to `3V3`.
- **Slow triangles instead of pulses, even with 4.7k:** C is `100n` instead of `100p`.
- **"Missing model":** J1 or J2 isn't excluded from simulation.
- **Q, C or V parts appear on the PCB:** tick Exclude from board.
- **ERC "power input not driven":** `PWR_FLAG` on `3V3` and GND.

**On the real board**
- **No device found in an I2C scan:** measure SDA and SCL while idle. Both should be about 3.3 V. If one is 0 V, a pull-up is missing or the line is shorted.
- **Still nothing, both lines at 3.3 V:** SDA and SCL are swapped, or the sensor has no power or GND.
- **Works at 100 kHz, fails at 400 kHz:** rise time. Use smaller pull-ups or shorter wires.
- **Works with one sensor, fails with all three:** too many pull-ups in parallel, or two devices with the same address.
- Always **predict first** (t_r = 0.847 × R × C, I = V / R), then simulate.

---

## Git note
- New repository for this project, as before.
- Models are parameters stored in the `.kicad_sch`, so committing the project files is enough.
- Same `.gitignore`:
  ```
  *-backups/
  *-cache.lib
  .history/
  ```

---

## Next exercises
1. **High-side switch for the battery divider:** a P-MOSFET (Exercise 5) on top of the divider, driven by an N-MOSFET (Exercise 6), so the Pico can cut the divider off between measurements.
2. **Practice board:** divider + RC filter + P-MOSFET protection + motor switch + I2C pull-ups on one small board.
3. **Carrier board:** the real fatigue-monitor board for the Pico W, using everything above.
