# Exercise 4: Schottky vs silicon diode for reverse-battery protection

## Goal
On the fatigue-monitor carrier board the LiPo plugs in through a 2-pin JST connector. If someone ever plugs a battery in **the wrong way round** (+ and − swapped), current flows backwards through the Pico W, the sensors and the TP4056 and can destroy them in a second.

The simplest protection: put a **diode in series** with the battery +. A diode is a one-way valve for current. Battery the right way round: current flows. Battery backwards: the diode blocks it and nothing gets hurt.

The catch: a diode is not free. When current flows through it, it "eats" a small voltage, the **forward voltage drop (Vf)**. With a battery that only goes from 4.2 V down to 3.0 V, every tenth of a volt counts.

In this exercise we build **two copies** of the same circuit side by side, one with a normal **silicon diode (1N4001)** and one with a **Schottky diode (1N5817)**, feed them from the same source, and compare:
- how much voltage reaches the load,
- how much power the diode wastes as heat,
- what happens when the source is reversed.

---

## Part 1: The ideas you need first

### Idea 1: What a diode is
A **diode** lets current flow in one direction only.
- The two ends are the **anode (A)** and the **cathode (K)**.
- Current flows from **A to K** (in the direction of the arrow in the symbol). That is **forward** direction.
- From K to A it blocks. That is **reverse** direction.
- On the real part, the **stripe (band)** marks the **cathode**.

```
   A ──▶|── K          (symbol: the arrow points the way current is allowed to go,
                        the bar is the cathode = the stripe on the part)
```

### Idea 2: The forward voltage drop (Vf)
A diode doesn't conduct for free. To push current through, you need a small voltage across it, and that voltage is "lost" before the load.

| Diode type | Typical Vf at small current | Typical Vf at 1 A |
|---|---|---|
| **Silicon** (1N4001) | about **0.6 to 0.7 V** | about 1.0 V |
| **Schottky** (1N5817) | about **0.15 to 0.3 V** | about 0.45 V |

Two things to notice:
- Vf is **not fixed**: more current means a bit more Vf.
- A Schottky drops roughly **a third to a half** of what a silicon diode drops.

Why? A silicon diode is a junction of two kinds of silicon (P and N). A Schottky diode is a junction of **metal and silicon**, which needs less voltage to "open". That's the whole difference you'll see.

### Idea 3: The voltage that reaches the load
With the diode in series, Kirchhoff's voltage law (all the drops around the loop add up to the source) gives:

**V_load = V_source − Vf**

and then Ohm's law for the current:

**I = V_load / R_load = (V_source − Vf) / R_load**

### Idea 4: Power lost in the diode
The diode turns its voltage drop times the current into heat (Idea 7 from Exercise 2):

**P_diode = Vf × I**

This is energy taken out of the battery that never reaches the circuit. Less Vf means less waste and longer battery life.

### Idea 5: Reverse direction and leakage
Reversed, a diode blocks, but not perfectly. A tiny **leakage current** still sneaks through.
- Silicon: leakage is **tiny** (nanoamps, nA).
- Schottky: leakage is **much bigger** (microamps, µA), and it grows when the diode gets warm.

That's the trade-off: **Schottky = smaller drop, but more leakage.** For reverse-battery protection a few µA of leakage is harmless, so the Schottky usually wins.

### Idea 6: Reverse voltage rating
Every diode has a maximum reverse voltage before it breaks down and conducts backwards anyway:
- 1N4001: **50 V**
- 1N5817: **20 V**

Our battery is at most 4.2 V, so both are fine.

### The circuit
Two branches fed by the same source V1:

```
               D1 (1N4001, silicon)
   IN ────┬────▶|──────┬──────► OUT_SI
          │            │
          │           ┌┴┐
          │           │ │ R1 = 1k   (load)
          │           └┬┘
          │            │
          │    D2 (1N5817, Schottky)
          ├────▶|──────┬──────► OUT_SCH
          │            │
   (V1 +) │           ┌┴┐
          │           │ │ R2 = 1k   (load)
          │           └┬┘
   V1 −   │            │
   ───────┴────────────┴──── GND
```
(V1 − goes to GND. Both diodes point **away** from V1 +, anode at IN, cathode at the output.)

The 1 kΩ resistors stand in for "the rest of the board" (the load).

---

## Part 2: Worked examples (by hand, before the simulator)

We use **V_source = 3.7 V** (a LiPo at about half charge) and **R_load = 1 kΩ**.

### Example A: Silicon branch (assume Vf ≈ 0.63 V)
- V_load = 3.7 − 0.63 = **3.07 V**
- I = 3.07 V / 1000 Ω = **3.07 mA**
- P_diode = 0.63 × 0.00307 = **1.9 mW**

### Example B: Schottky branch (assume Vf ≈ 0.17 V)
- V_load = 3.7 − 0.17 = **3.53 V**
- I = 3.53 V / 1000 Ω = **3.53 mA**
- P_diode = 0.17 × 0.00353 = **0.60 mW**

### Example C: The comparison
| | Silicon (1N4001) | Schottky (1N5817) |
|---|---|---|
| Vf | ≈ 0.63 V | ≈ 0.17 V |
| Voltage at load | ≈ 3.07 V | ≈ 3.53 V |
| Current | ≈ 3.07 mA | ≈ 3.53 mA |
| Power lost in diode | ≈ 1.9 mW | ≈ 0.6 mW |

The Schottky gives the load about **0.46 V more** and wastes about **3× less** power.

### Example D: Nearly empty battery (3.0 V)
- Silicon: 3.0 − 0.62 ≈ **2.38 V** at the load
- Schottky: 3.0 − 0.16 ≈ **2.84 V** at the load

At the end of the battery's life, the silicon diode is throwing away more than 20% of the voltage. That's why low-voltage battery circuits prefer Schottky.

### Example E: Bigger currents (the real board)
The real carrier board draws closer to **100 mA** (Pico W with Wi-Fi on, plus sensors and the display). Vf grows with current:

| Current | Silicon Vf | Schottky Vf |
|---|---|---|
| 1 mA | ≈ 0.57 V | ≈ 0.12 V |
| 10 mA | ≈ 0.69 V | ≈ 0.20 V |
| 100 mA | ≈ 0.81 V | ≈ 0.29 V |
| 1 A | ≈ 0.97 V | ≈ 0.42 V |

At 100 mA: P = 0.81 × 0.1 = **81 mW** for silicon vs 0.29 × 0.1 = **29 mW** for Schottky.

### Example F: Reversed source (−3.7 V)
Both diodes block, so almost no current flows and the outputs stay at almost **0 V**:
- Silicon: leakage ≈ **14 nA**, so the load sees about 0.000014 V. Basically nothing.
- Schottky: leakage ≈ **32 µA**, so the load sees about **−32 mV**. Still harmless, but about 2000× more than silicon.

Prediction: in the reversed case, the circuit is protected with **either** diode.

---

## Part 3: The circuit in KiCad

### Parts
| Ref | Symbol | Value | Footprint |
|---|---|---|---|
| V1 | `VDC` (Simulation_SPICE library) | 3.7 (DC) | `PinHeader_1x02_P2.54mm_Vertical` (on the real board, the battery plugs in here) |
| D1 | `1N4001` (Diode library) | 1N4001 | `D_DO-41_SOD81_P10.16mm_Horizontal` |
| D2 | `1N5817` (Diode library) | 1N5817 | `D_DO-41_SOD81_P10.16mm_Horizontal` |
| R1 | `R` | 1k | `R_0603_1608Metric` |
| R2 | `R` | 1k | `R_0603_1608Metric` |
| — | GND, PWR_FLAG | | |

### Step by step: the schematic
1. **New project**, e.g. `ex4_schottky_vs_silicon`, in its own folder (and its own git repository, see the Git note).
2. Press **A** (add symbol) and place `VDC`, `1N4001`, `1N5817`, two `R`, and a `GND`.
3. Wire **V1 +** to both diode **anodes**. Wire **V1 −** to GND.
4. Wire **D1 cathode** to the top of R1, **D2 cathode** to the top of R2. Wire the bottoms of R1 and R2 to GND.
5. **Label the nets** (press **L**): `IN` on the V1 + wire, `OUT_SI` between D1 and R1, `OUT_SCH` between D2 and R2. Labels make the simulator plot names readable (`V(/OUT_SI)` instead of `V(Net-(D1-K))`).
6. Add `PWR_FLAG` on the `IN` net and on GND.
7. Set values: V1 = `3.7`, R1 = R2 = `1k`.
8. Run **ERC**. Aim for **0 errors**.

### Step by step: give the diodes a SPICE model
KiCad's diode symbols have **no SPICE model built in**. If you simulate right away you'll get a "missing model" error. Fix:

1. In your project folder, create a plain text file called **`diodes.lib`** with these two lines:
   ```
   .model D1N4001 D(IS=14.11n N=1.984 RS=33.89m IKF=94.81 XTI=3 EG=1.11 CJO=25.89p M=.44 VJ=.3245 FC=.5 BV=75 IBV=10u TT=5.7u)
   .model D1N5817 D(IS=31.7u RS=0.051 N=1.373 CJO=190p M=0.333 VJ=0.3905 BV=20 IBV=1m EG=0.69 XTI=2)
   ```
   These are common published models. `IS` and `N` set the forward drop, `RS` is the small internal resistance, `BV` is the breakdown voltage.
2. Double-click **D1** > **Simulation Model...**
3. Choose **SPICE model from file**, browse to `diodes.lib`, and pick **D1N4001**.
4. Open the **Pin Assignments** tab and check: symbol pin **A** goes to model pin **anode**, symbol pin **K** goes to model pin **cathode**. (In KiCad's diode symbols, pin 1 is K and pin 2 is A, so this is the one to double-check.)
5. Do the same for **D2** with **D1N5817**.
6. V1 already has a DC model (it's a `VDC`). R1 and R2 are automatic.

### Step by step: simulation
**Check 1: Operating point (`.op`)**, one snapshot at 3.7 V.
1. Inspect > **Simulator**, then **New Analysis** > **OP**. Run.
2. Read `V(/IN)`, `V(/OUT_SI)`, `V(/OUT_SCH)`, `I(D1)`, `I(D2)`.
3. Work out Vf for each diode: `V(/IN) − V(/OUT_SI)` and `V(/IN) − V(/OUT_SCH)`.

**Check 2: DC sweep, 0 to 5 V** ("DC Transfer" in the analysis list).
1. Source: **V1**. Start **0**, Stop **5**, Step **0.05**.
2. Run and plot `V(/IN)`, `V(/OUT_SI)` and `V(/OUT_SCH)` on the same graph.
3. What to look for:
   - From 0 to about 0.4 V, **neither output follows**: the diodes haven't "opened" yet. The Schottky opens first (lower Vf).
   - Above about 1 V, all three are **parallel straight lines**. The gap between `IN` and each output is that diode's Vf.
   - The Schottky line sits about **0.45 V higher** than the silicon line.
4. Optional: plot the drops directly by adding the signals `V(/IN)-V(/OUT_SI)` and `V(/IN)-V(/OUT_SCH)`. They level off near 0.6 V and 0.17 V and creep slowly upwards as the current grows.

**Check 3: Reversed source.**
1. Easiest: change the sweep to Start **−5**, Stop **5** (step 0.05). The left half of the graph is "battery backwards".
2. Or set V1 to `-3.7` and run `.op` again.
3. What to look for: for negative input, both outputs stay at **(almost) 0 V**. Zoom in on `V(/OUT_SCH)` and you'll see about −32 mV: that's the Schottky leakage. `V(/OUT_SI)` is so close to 0 you can't see it.

### Results (fill in the simulator column)
| Quantity | Hand calculation | Simulator |
|---|---|---|
| Vf silicon at 3.7 V | ≈ 0.63 V | |
| Vf Schottky at 3.7 V | ≈ 0.17 V | |
| V(OUT_SI) | ≈ 3.07 V | |
| V(OUT_SCH) | ≈ 3.53 V | |
| I(D1) / I(D2) | ≈ 3.07 / 3.53 mA | |
| P(D1) / P(D2) | ≈ 1.9 / 0.6 mW | |
| V(OUT_SI) at −3.7 V | ≈ 0 V (≈ 14 nA leak) | |
| V(OUT_SCH) at −3.7 V | ≈ −32 mV (≈ 32 µA leak) | |
| ERC | | |
| DRC | | |

(I ran these exact models in ngspice to check the hand numbers, so your KiCad results should land within a few millivolts.)

### From schematic to PCB
1. **F8** (Update PCB from Schematic).
2. The diodes are **through-hole** (DO-41, the leads go through holes in the board). Their pads are on **all copper layers**, so you can route on F.Cu without vias.
3. **Diode pads are NOT interchangeable** (unlike resistors and ceramic capacitors). Pad 1 is the cathode. Look for the **silkscreen stripe** on the footprint and make sure it matches the schematic.
4. Route with **X**, outline on **Edge.Cuts**, run **DRC** until 0 violations and 0 unconnected items.
5. **Alt+3** for the 3D view: check the stripe on each diode is on the output side.

---

## Part 4: Things to watch for in KiCad

### Simulation (SPICE)
1. **Diodes need a model file.** The library symbol only draws the part; `diodes.lib` gives it the physics.
2. **Pin assignments are the #1 diode mistake.** If A and K are swapped in the model mapping, the "protection" works backwards: the output stays at 0 V for a positive input and follows for a negative one.
3. **DC sweep shows the whole story at once.** One sweep from −5 to 5 V shows the blocking region, the "turn-on knee" and the conducting region.
4. **Vf is not a constant.** The sweep shows it creeping up with current. "0.7 V" is a rule of thumb, not a law.

### PCB
1. **Polarity matters.** Diodes (and later electrolytic capacitors, LEDs, ICs) have a pad 1 that must go to the right net. Check the silkscreen marking.
2. Through-hole parts are fine to mix with 0603 SMD parts on the same board.

---

## Debugging checklist
- **"Missing model" / "could not find model D1N4001":** give D1 and D2 a model from `diodes.lib`, and check the model name is spelled exactly as in the file.
- **Output is 0 V for positive input but follows for negative input:** A and K are swapped, either in the wiring or in the Pin Assignments tab.
- **Both outputs equal the input (no drop):** the diode is excluded from simulation or shorted by a stray wire.
- **Run does nothing:** no analysis is set. Add `.op` or DC Transfer first.
- **Plot names look like `Net-(D1-K)`:** add net labels (`IN`, `OUT_SI`, `OUT_SCH`).
- **Current through V1 is negative:** that's the SPICE sign convention (Exercise 2). Not a mistake.
- **ERC "power input not driven":** add a `PWR_FLAG` on that net.
- **DRC unconnected items:** route the remaining ratsnest lines. **Board outline missing:** move it to Edge.Cuts.
- Always **predict first** (V_load = V_source − Vf), then simulate.

---

## Git note
- Give **each KiCad project its own repository** (this one separate from Exercises 1 to 3).
- **Commit `diodes.lib`** together with the project. Without it, the simulation won't run on another computer.
- Add a `.gitignore` with:
  ```
  *-backups/
  *-cache.lib
  .history/
  ```
  These are files KiCad makes automatically; they don't belong in git. (`diodes.lib` is your own file, so it stays.)

---

## Next exercises
1. **P-MOSFET reverse protection:** the "ideal diode" trick, a MOSFET that blocks a reversed battery with almost **no** voltage drop (a few mV instead of 0.2 V).
2. **MOSFET switch:** let the Pico turn something on and off (or switch the divider off to save battery).
3. **I2C pull-ups:** the resistors every I2C bus needs (MAX30102, MPU-6050 and SSD1306 all use I2C).
4. **Practice board:** combine divider + RC filter + protection diode on one small board.
5. **Carrier board:** the real fatigue-monitor board for the Pico W, using everything above.
