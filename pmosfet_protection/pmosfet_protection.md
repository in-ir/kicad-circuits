# Exercise 5: P-MOSFET reverse-battery protection (the "ideal diode")

## Goal
In Exercise 4 the Schottky diode protected the board from a backwards battery, but it still ate about **0.17 V** at 3.7 mA and about **0.29 V** at 100 mA. With a LiPo that only goes from 4.2 V down to 3.0 V, that is a lot.

The trick used on almost every battery-powered board: replace the diode with a **P-channel MOSFET** wired so that
- battery the right way round: the MOSFET switches **fully on** and drops only a few **millivolts**,
- battery backwards: the MOSFET stays **off** and blocks, just like the diode.

People call this an **"ideal diode"**, because it behaves like a diode with (almost) no Vf.

In this exercise we build the MOSFET circuit next to the Schottky circuit from Exercise 4, feed both from the same source and compare.

---

## Part 1: The ideas you need first

### Idea 1: What a MOSFET is
A **MOSFET** is a switch controlled by voltage. It has three pins:
- **G (gate):** the control pin. Almost no current flows into it (it's insulated).
- **S (source)** and **D (drain):** the two ends of the switch.

The switch is controlled by **V_GS** = voltage of the gate **minus** voltage of the source.

### Idea 2: P-channel turns on with a *negative* V_GS
There are N-channel and P-channel MOSFETs. We use **P-channel**:
- **V_GS ≈ 0 V:** off (open switch).
- **V_GS more negative than the threshold** (V_th ≈ −0.9 V for our part): on.
- The more negative V_GS, the better it conducts.

So a P-MOSFET turns on when the **gate is lower than the source**. If we tie the gate to GND and the source sits at 3.7 V, then V_GS = 0 − 3.7 = **−3.7 V**: fully on.

### Idea 3: R_DS(on), the "on resistance"
A switched-on MOSFET is not a perfect wire. It behaves like a **tiny resistor**, R_DS(on).

Our part, the **AO3401A** (a very common SOT-23 P-MOSFET), has:
| V_GS | R_DS(on) (datasheet, max) |
|---|---|
| −4.5 V | ≈ 55 mΩ |
| −2.5 V | ≈ 80 mΩ |

At V_GS ≈ −3.7 V we'll use **R_DS(on) ≈ 50 mΩ** (0.05 Ω) as a typical value.

Since it acts like a resistor, the drop follows Ohm's law and is **not** a fixed Vf like a diode:

**V_drop = I × R_DS(on)**

### Idea 4: The body diode
Every power MOSFET has a **built-in diode** between source and drain, the **body diode**. You can't remove it; it comes from how the chip is made. On a P-MOSFET it points **from D to S** (anode at D, cathode at S).

```
           D ──┬───────────┬── S
               │  channel  │
               └────▶|─────┘
                 body diode (A at D, K at S)
                     │
                     G
```

This is the key to the whole trick.

### Idea 5: Why the MOSFET is "the wrong way round"
For protection we put **D on the battery side** and **S on the load side**. That looks backwards (normally current flows S to D in a P-MOSFET), but it is on purpose:

**Battery the right way round:**
1. At the first instant the MOSFET is off, but the **body diode points from battery to load**, so it conducts. The load gets about V_bat − 0.6 V.
2. Now the source is at about 3 V and the gate is at GND, so V_GS ≈ −3 V. The MOSFET **turns on**.
3. The channel (50 mΩ) shorts out the body diode. The load gets V_bat minus a few mV.

**Battery backwards** (V_bat = −3.7 V at the drain):
1. The body diode now points the wrong way: it **blocks**.
2. The source sits at about 0 V, the gate at GND, so V_GS ≈ 0 V. The MOSFET **stays off**.
3. Nothing conducts. The load sees almost exactly **0 V**.

Turn the MOSFET around (S at the battery) and the body diode points the other way: it lets the reversed battery straight through. **Orientation is everything** in this circuit.

### Idea 6: The gate resistor
The gate draws no DC current, so the gate could be tied straight to GND. We still put a **10 kΩ** resistor in between: it limits current into the gate during fast spikes (and later lets you add a zener to protect the gate at higher voltages). It doesn't change any DC number in this exercise.

### Idea 7: Gate voltage limit
The gate insulation is very thin. The AO3401A allows **|V_GS| ≤ 12 V**. A LiPo gives at most 4.2 V, so we're fine. (On a 12 V or 24 V system you'd need a zener from gate to source.)

### The circuit
Two branches fed by the same source V1: the MOSFET branch and, for comparison, the Schottky branch from Exercise 4.

```
                 Q1 (AO3401A, P-MOSFET)
                 D               S
   IN ────┬──────┐     ▲    ┌────┬──────► OUT_FET
          │      └─────┼────┘    │
          │            │ G      ┌┴┐
          │           ┌┴┐       │ │ R1 = 1k  (load)
          │      R3   │ │ 10k   └┬┘
          │           └┬┘        │
          │            │         │
          │           GND       GND
          │
          │    D2 (1N5817, Schottky)
          ├────▶|──────┬──────► OUT_SCH
          │            │
   (V1 +) │           ┌┴┐
          │           │ │ R2 = 1k  (load)
          │           └┬┘
   V1 −   │            │
   ───────┴────────────┴──── GND
```
(Q1: **drain to IN**, **source to OUT_FET**, **gate through R3 to GND**.)

---

## Part 2: Worked examples (by hand, before the simulator)

Same conditions as Exercise 4: **V_source = 3.7 V**, **R_load = 1 kΩ**, **R_DS(on) ≈ 50 mΩ**.

### Example A: MOSFET branch, light load
- The drop is tiny, so I ≈ 3.7 V / 1000 Ω = **3.7 mA**
- V_drop = 0.0037 × 0.05 = **0.19 mV** (0.00019 V!)
- V_load ≈ **3.6998 V**
- P_FET = I² × R = 0.0037² × 0.05 = **0.7 µW**

Compare with the Schottky: 0.17 V drop, 0.6 mW. The MOSFET drops about **900× less**.

### Example B: Real board current, 100 mA
For 100 mA from 3.7 V the load is R = 3.7 / 0.1 = **37 Ω**.
- V_drop = 0.1 × 0.05 = **5 mV**
- P_FET = 0.1² × 0.05 = **0.5 mW**
- Schottky at 100 mA (from Exercise 4): ≈ 0.29 V drop, ≈ **29 mW**

The MOSFET wastes about **50× less** power and gives the board almost **0.3 V more**.

### Example C: Nearly empty battery, 100 mA
At 3.0 V, V_GS is only about −3.0 V, so R_DS(on) goes up a little (≈ 60 mΩ). For 100 mA, R_load = 30 Ω.
- V_drop ≈ 0.1 × 0.06 = **6 mV**

Still nothing. The MOSFET works over the whole LiPo range. (It would get worse only below about 1.5 V, where V_GS gets close to the threshold.)

### Example D: Reversed source (−3.7 V)
- Body diode: reverse biased, blocks. Channel: V_GS ≈ 0, off.
- Leakage is around a nanoamp, so the load sees about **−1 µV**: basically 0.
- Schottky branch for comparison: ≈ **−32 mV** (32 µA leakage, Exercise 4).

### Example E: Very low input (below the threshold)
Below about 0.7 V the gate isn't negative enough to turn the channel on. Only the body diode is left, so the output **lags behind** the input by up to about 0.5 V. Above about 1 V the MOSFET is on and the drop falls under 1 mV. You'll see this "knee" in the DC sweep.

### Summary of predictions
| | MOSFET (AO3401A) | Schottky (1N5817) |
|---|---|---|
| Drop at 3.7 mA | ≈ 0.19 mV | ≈ 0.17 V |
| Drop at 100 mA | ≈ 5 mV | ≈ 0.29 V |
| Power lost at 100 mA | ≈ 0.5 mW | ≈ 29 mW |
| Load voltage at −3.7 V | ≈ 0 V | ≈ −32 mV |

---

## Part 3: The circuit in KiCad

### Parts
| Ref | Symbol | Value | Footprint |
|---|---|---|---|
| V1 | `VDC` (Simulation_SPICE) | 3.7 | `PinHeader_1x02_P2.54mm_Vertical` |
| Q1 | `AO3401A` (Transistor_FET) | AO3401A | `SOT-23` (comes with the symbol) |
| D2 | `1N5817` (Diode) | 1N5817 | `D_DO-41_SOD81_P10.16mm_Horizontal` |
| R1, R2 | `R` | 1k | `R_0603_1608Metric` |
| R3 | `R` | 10k | `R_0603_1608Metric` |
| — | GND, PWR_FLAG | | |

If your KiCad has no `AO3401A` symbol, use the generic P-MOSFET from the Device library (`Q_PMOS_GSD` in KiCad 8, or `Q_PMOS` with the G-S-D pin order in newer versions) with footprint `Package_TO_SOT_SMD:SOT-23`. The AO3401A pinout is **1 = G, 2 = S, 3 = D**.

### Step by step: the schematic
1. New project `ex5_pmosfet_protection`, own folder, own git repository.
2. Place `VDC`, `AO3401A`, `1N5817`, three `R`, and `GND`.
3. Wire **V1 +** to **Q1 D** and to **D2 anode**. V1 − to GND.
4. Wire **Q1 S** to the top of R1, **D2 cathode** to the top of R2. Bottoms of R1 and R2 to GND.
5. Wire **Q1 G** to R3, other end of R3 to GND.
6. Labels: `IN` (V1 +), `OUT_FET` (Q1 S / R1), `OUT_SCH` (D2 / R2), `G` (gate).
7. `PWR_FLAG` on `IN` and GND. Values: V1 = `3.7`, R1 = R2 = `1k`, R3 = `10k`.
8. **ERC**: 0 errors.

**Double-check the orientation**: the body-diode arrow inside the MOSFET symbol must point **from IN towards OUT_FET**, the same direction as D2.

### Step by step: SPICE models (built-in, no model file)
Same approach that worked for you in Exercise 4: enter the parameters directly in KiCad, no `.lib` file.

**D2 (Schottky), same as Exercise 4:**
Double-click D2 > **Simulation Model...** > **Built-in SPICE model**, Device **D**, then set `Is = 31.7u`, `N = 1.373`, `Rs = 0.051` (the rest can stay at default).

**Q1 (P-MOSFET):**
1. Double-click Q1 > **Simulation Model...** > **Built-in SPICE model**.
2. Device: **PMOS**. Type: **VDMOS** (the power-MOSFET model; it includes the body diode automatically).
3. On the parameters list, set:

   | Parameter | Value | What it does |
   |---|---|---|
   | `vto` | `-0.9` | threshold voltage (**negative** for P-channel) |
   | `kp` | `12` | how strongly it conducts when on |
   | `rd` | `10m` | drain resistance |
   | `rs` | `10m` | source resistance |
   | `is` | `1p` | body diode saturation current |
   | `n` | `1.2` | body diode emission coefficient |
   | `rb` | `30m` | body diode series resistance |
   | `bv` | `30` | body diode breakdown voltage |

   Together these give R_DS(on) ≈ 50 mΩ at V_GS = −3.7 V and a body diode Vf ≈ 0.68 V at a few mA, close to the AO3401A datasheet.
4. **Pin Assignments** tab: symbol **D** to model **D**, **G** to **G**, **S** to **S**. KiCad usually matches them by name, but check it, as you did with the diode.

(If the VDMOS type isn't in your list, tell me which types you see and I'll give you equivalent values.)

### Step by step: simulation
**Check 1: Operating point (`.op`) at 3.7 V**
1. Simulator > New Analysis > **OP**. Run.
2. Read `V(/IN)`, `V(/OUT_FET)`, `V(/OUT_SCH)`, `V(/G)`.
3. Drops: `V(/IN) − V(/OUT_FET)` and `V(/IN) − V(/OUT_SCH)`. The FET drop is so small you'll need all the digits (look for something like 3.69982).

**Check 2: 100 mA**
1. Change R1 and R2 to `37`. Run `.op` again.
2. FET drop should be about 5 mV, Schottky about 0.29 V.
3. Optional: V1 = `3.0`, R1 = `30`, for the "empty battery" case. Set them back to 3.7 V and 1k afterwards.

**Check 3: DC sweep −5 V to 5 V**
1. DC Transfer, source **V1**, Start **−5**, Stop **5**, Step **0.05**.
2. Plot `V(/IN)`, `V(/OUT_FET)`, `V(/OUT_SCH)` together.
3. What to look for:
   - **Negative side (battery backwards):** both outputs stay flat at 0 V. Zoom in: `OUT_SCH` sits at about −32 mV, `OUT_FET` at about −1 µV.
   - **0 to about 0.7 V:** `OUT_FET` lags behind (only the body diode works, the channel isn't on yet).
   - **Above about 1 V:** `OUT_FET` lies **right on top of** `IN`; you can't tell them apart. `OUT_SCH` runs about 0.15 V below.
4. Plot the drop `V(/IN)-V(/OUT_FET)` on its own: it shoots up to about 0.5 V near 0.5 V input, then falls to under 1 mV above 1 V and settles near 0.18 mV.

### Results (fill in the simulator column)
| Quantity | Hand calculation | Simulator |
|---|---|---|
| FET drop at 3.7 V, 1 kΩ | ≈ 0.19 mV | |
| Schottky drop at 3.7 V, 1 kΩ | ≈ 0.17 V | |
| FET drop at 3.7 V, 37 Ω (100 mA) | ≈ 5 mV | |
| Schottky drop at 3.7 V, 37 Ω | ≈ 0.29 V | |
| FET drop at 3.0 V, 30 Ω | ≈ 6 mV | |
| V(OUT_FET) at −3.7 V | ≈ 0 V | |
| V(OUT_SCH) at −3.7 V | ≈ −32 mV | |
| ERC | | |
| DRC | | |

(I ran these exact parameters in ngspice: 0.18 mV, 0.168 V, 4.97 mV, 0.288 V, 5.96 mV, −0.9 µV and −31.7 mV. Your KiCad numbers should match closely.)

### From schematic to PCB
1. **F8** to update the PCB.
2. Q1 is a **SOT-23**: three small SMD pads on F.Cu. Check the pad numbers against the pinout (1 G, 2 S, 3 D) by hovering over each pad.
3. The 100 mA path (IN > Q1 > OUT_FET) deserves a **wider track**, e.g. 0.5 mm. The gate track can stay thin, since no current flows there.
4. Route with **X**, outline on Edge.Cuts, **DRC** to 0 violations and 0 unconnected.
5. **Alt+3**: check Q1's pin 1 dot matches the footprint marking.

---

## Part 4: Things to watch for in KiCad

### Simulation (SPICE)
1. **The sign of `vto` matters.** For P-channel it must be **negative** (−0.9). With +0.9 the model never turns off properly and part of the reversed battery (about −1 V) reaches the load.
2. **VDMOS includes the body diode.** You don't need to draw an extra diode; it's part of the model.
3. **The FET drop is tiny.** Don't trust the plot alone. Read the numbers in the `.op` results or plot the difference signal.
4. **Built-in parameters live in the schematic**, so there's no extra file to lose (unlike `diodes.lib`).

### PCB
1. SOT-23 parts are small; double-check pin 1 orientation before ordering.
2. Wide tracks for current, thin tracks for signals.

### Lessons learned
- A MOSFET doesn't have a fixed drop like a diode; it acts as a small resistor, so the drop scales with current.
- The protection depends entirely on **orientation**: drain to battery, source to load, gate to GND.
- Once it's on, the MOSFET conducts **both ways**. That's useful on the real board: the TP4056 can charge the battery back through it. (A diode would block the charging current.)

---

## Debugging checklist
- **Drop is about 0.68 V instead of mV:** the channel isn't turning on, only the body diode works. Check the gate goes to GND (not to IN), and that `vto` is negative.
- **Reversed source gives about −3 V at the load:** D and S are swapped (in the wiring or in Pin Assignments). The body diode then points the wrong way.
- **Reversed source gives about −1 V at the load:** `vto` is positive, so the model never fully turns off.
- **"Missing model" error:** Q1 or D2 has no Simulation Model set yet.
- **Simulation doesn't converge near 0 V in the sweep:** use a smaller step (0.01) or start the sweep a bit away from 0.
- **Plot names like `Net-(Q1-S)`:** add the net labels.
- **ERC "power input not driven":** `PWR_FLAG` on that net.
- **DRC unconnected items:** route the remaining ratsnest lines.
- Always **predict first** (V_drop = I × R_DS(on)), then simulate.

---

## Git note
- New repository for this project, as before.
- No model file this time: the parameters are stored in the `.kicad_sch`, so committing the project files is enough.
- Same `.gitignore`:
  ```
  *-backups/
  *-cache.lib
  .history/
  ```

---

## Next exercises
1. **MOSFET switch:** let the Pico turn something on and off (or switch the divider off to save battery). You now know how a MOSFET turns on.
2. **I2C pull-ups:** the resistors every I2C bus needs (MAX30102, MPU-6050 and SSD1306 all use I2C).
3. **Practice board:** combine divider + RC filter + P-MOSFET protection on one small board.
4. **Carrier board:** the real fatigue-monitor board for the Pico W, using everything above.
