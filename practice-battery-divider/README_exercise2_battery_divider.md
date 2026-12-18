# Exercise 2: Battery voltage divider for the Pico W ADC

## Goal
A single-cell LiPo battery goes from **4.2 V (full)** down to **3.0 V (empty)**. We want the Raspberry Pi Pico W to measure that voltage, so we know how much charge is left.

The problem: the Pico W's ADC (analog-to-digital converter, the pin that "reads" a voltage) only accepts **0 to 3.3 V**. Anything above 3.3 V can damage the pin. 4.2 V is too much.

The fix: two resistors in a row (a **voltage divider**) shrink the battery voltage to a safe size before it reaches the pin. The Pico reads the small voltage, and the code multiplies it back up.

---

## Part 1: The ideas you need first

### Idea 1: Ohm's law
**V = I × R**
- V is voltage in volts (V), the "push".
- I is current in amps (A), how much charge flows.
- R is resistance in ohms (Ω), how hard the part resists the flow.

If you know any two, you get the third: I = V / R, R = V / I.

### Idea 2: Resistors in series add up
"In series" means one after another, in a single line, so the **same current** flows through both.
**R_total = R1 + R2**

### Idea 3: Series resistors share the voltage in proportion to their size
The same current flows through both, so by Ohm's law the bigger resistor gets the bigger share of the voltage. That sharing is the whole trick of a divider.

### Idea 4: The voltage divider formula
```
   Battery +  (Vin)
      │
     ┌┴┐
     │ │ R1 = 100k     ← takes the top share
     └┬┘
      ├──────────► Vout  (to the Pico ADC pin, through J1)
     ┌┴┐
     │ │ R2 = 200k     ← takes the bottom share = Vout
     └┬┘
      │
     GND (Battery −)
```
**Vout = Vin × R2 / (R1 + R2)**

With R1 = 100k and R2 = 200k: R2 / (R1 + R2) = 200 / 300 = **2/3**.
So **Vout is always 2/3 of the battery voltage.**

Why these values? 4.2 V × 2/3 = 2.8 V, safely under 3.3 V. And big resistors (hundreds of kΩ) let only a tiny current through, so the divider barely drains the battery.

### Idea 5: How the ADC turns a voltage into a number
The Pico W ADC is 12-bit: it gives a number from **0 to 4095**, where 0 means 0 V and 4095 means 3.3 V.
**ADC reading = Vpin / 3.3 × 4095**
And back the other way: **Vpin = reading / 4095 × 3.3**

### Idea 6: Getting the battery voltage back
The divider multiplied by 2/3, so undo it by multiplying by 3/2:
**Vbattery = Vpin × 3/2**

### Idea 7: Power (heat) in a part
**P = V × I** (also P = I² × R). Measured in watts (W). It tells you how much energy a part turns into heat, and how much the battery loses.

---

## Part 2: Worked examples (by hand, before the simulator)

### Example A: Output voltage
| Battery | Calculation | Vout |
|---|---|---|
| 4.2 V (full) | 4.2 × 200k / 300k | **2.8 V** |
| 3.0 V (empty) | 3.0 × 200k / 300k | **2.0 V** |

Both are below 3.3 V, so the pin is safe over the whole battery range.

### Example B: Current through the divider (full battery)
I = V / R_total = 4.2 V / 300 kΩ = **14 µA** (0.000014 A).
That is tiny, which is what we want.

### Example C: Power
- R1: P = I² × R = (14 µA)² × 100k = **19.6 µW**
- R2: P = (14 µA)² × 200k = **39.2 µW**
- Total = 58.8 µW. The battery *supplies* this, so the simulator shows the battery's power as **−58.8 µW** (negative = giving power out).

### Example D: ADC readings
| Battery | Pin voltage | ADC reading |
|---|---|---|
| 4.2 V (full) | 2.8 V | 2.8 / 3.3 × 4095 ≈ **3475** |
| 3.0 V (empty) | 2.0 V | 2.0 / 3.3 × 4095 ≈ **2482** |

### Example E: Going backwards (what the code does)
The Pico reads 3000.
1. Vpin = 3000 / 4095 × 3.3 ≈ 2.42 V
2. Vbattery = 2.42 × 3/2 ≈ **3.63 V** (about halfway)

---

## Part 3: The circuit in KiCad

### Parts
| Ref | Symbol | Value | Footprint |
|---|---|---|---|
| BT1 | `Battery_Cell` | LiPo, 3.0 to 4.2 V | `JST_PH_B2B-PH-K` (the common LiPo plug) |
| R1 | `R` | 100k | `R_0603_1608Metric` |
| R2 | `R` | 200k | `R_0603_1608Metric` |
| J1 | `Conn_01x01` | ADC tap (wire to the Pico ADC pin) | `PinHeader_1x01_P2.54mm_Vertical` |
| — | GND, PWR_FLAG | | |

### Results
| Quantity | Hand calculation | Simulator |
|---|---|---|
| Vout at 4.2 V | 2.8 V | 2.8 V |
| Vout at 3.0 V | 2.0 V | 2.0 V |
| Current | 14 µA | 14 µA (shown negative on the battery) |
| P(R1) / P(R2) | 19.6 / 39.2 µW | 19.6 / 39.2 µW |
| P(battery) | −58.8 µW | −58.8 µW |

**DC sweep**, battery from 3.0 to 4.2 V in steps of 0.05 V: Vout is a **straight line** from 2.0 to 2.8 V. A straight line means the divider is linear: every volt in gives exactly 2/3 volt out.

---

## Part 4: Lessons learned in KiCad

### Schematic and ERC
1. **ERC** (Electrical Rules Check) finds drawing mistakes. "Power input pin not driven" is fixed by putting a `PWR_FLAG` on that net (on GND and on the battery + net). It tells KiCad "this net really is powered".

### Simulation (SPICE)
1. **Every part needs a model**, or must be left out.
   - R1, R2: ideal resistor (KiCad does this automatically for `R`).
   - BT1: give it a **DC voltage source** model (e.g. 4.2 V).
   - J1: a connector has no model, so tick **Exclude from simulation** in its properties.
2. **Pick an analysis before pressing Run.** The Run button does nothing until you set one up: `.op` (operating point, one snapshot) or **DC sweep** (vary the battery and plot).
3. **Negative current is normal.** SPICE measures current going *into* the + pin of a source. A battery pushes current *out*, so its current and power show as negative.

### From schematic to PCB
1. **Footprints** are the real copper shape of each part. Assign them in the symbol properties (table above).
2. **Update PCB from Schematic (F8)** copies parts and connections to the board.
3. **Ratsnest** = the thin straight lines showing which pads must be connected. They are a to-do list, not real copper.
4. **Route with X** to draw real copper tracks along the ratsnest.
5. **Resistor pads are interchangeable.** Pad 1 and pad 2 of a resistor are the same, so don't worry which is which. Follow the ratsnest and net names instead.
6. **Board outline goes on Edge.Cuts**, not on F.Cu. F.Cu is copper; Edge.Cuts tells the factory where to cut.
7. **DRC** (Design Rules Check) checks the board. Fix both lists: **violations** (things too close, wrong shapes) and **unconnected items** (ratsnest lines you haven't routed yet).

---

## Debugging checklist
- **ERC "power input not driven":** add a `PWR_FLAG` on that net.
- **Simulator complains about a missing model:** find the part (often J1) and give it a model or exclude it.
- **Run does nothing:** no analysis is set. Choose `.op` or DC sweep first.
- **Current is negative:** that's the SPICE sign convention, not a mistake.
- **Vout is not 2/3 of Vin:** check R1 and R2 values, and that J1 is on the middle node.
- **PCB has no parts or no lines:** press F8 (Update PCB from Schematic).
- **DRC says board outline missing:** the outline is on the wrong layer; move it to Edge.Cuts.
- **DRC unconnected items:** route the remaining ratsnest lines.
- Always **predict first**, then simulate. A mismatch tells you where to look.

---

## Git note
- Give **each KiCad project its own repository**, so exercises don't get mixed up.
- Add a `.gitignore` with:
  ```
  *-backups/
  *-cache.lib
  .history/
  ```
  These are files KiCad makes automatically; they change all the time and don't belong in git.

---

## Next exercises
1. **RC filter:** a resistor plus a capacitor to smooth out noise (e.g. on this ADC pin).
2. **Schottky diode:** reverse-battery protection with a small voltage drop.
3. **MOSFET switch:** let the Pico turn something on and off (or switch the divider off to save battery).
4. **I2C pull-ups:** the resistors every I2C sensor bus needs.
