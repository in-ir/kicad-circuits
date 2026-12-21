# Exercise 6: N-MOSFET switch driven by a Pico W GPIO

## Goal
A Pico W GPIO pin gives **3.3 V** and should only supply a few **mA**. That's fine for an LED, but not for anything that needs real current, like the **vibration motor** that will buzz on the fatigue monitor to alert the wearer (about 80 mA).

The fix: let the GPIO drive the **gate** of an **N-channel MOSFET**, and let the MOSFET switch the load current straight from the battery. The GPIO only charges a tiny gate capacitance; the battery does the heavy lifting.

In this exercise we:
- switch a motor (modelled as a resistor plus an inductor) on and off from a GPIO pulse,
- check how hard a 3.3 V gate turns the MOSFET on,
- see the voltage spike an inductive load makes at turn-off, and how a **flyback diode** kills it.

---

## Part 1: The ideas you need first

### Idea 1: N-channel is the mirror of Exercise 5
In Exercise 5 the P-MOSFET turned on when the gate was **below** the source. An **N-MOSFET** turns on when the gate is **above** the source:
- **V_GS ≈ 0 V:** off.
- **V_GS above the threshold V_th** (≈ 1 V for our part): on.
- The higher V_GS, the lower R_DS(on).

### Idea 2: Low-side switch
Put the MOSFET **between the load and GND**, with the **source on GND**. Then V_GS is simply the gate voltage, so the GPIO controls it directly:

```
   VBAT (3.7 V)
      │
      ├──────────┐
     ┌┴┐         │
     │ │ RM 47Ω  │
     └┬┘    motor ▲ D1 (1N5817, flyback)
     LM 1mH  │    │  cathode at VBAT!
      │      │    │
      ├──────┴────┘  DRAIN
      │
      D
GATE ─G  Q1 (AO3400A, N-MOSFET)
      S
      │
     GND

   GPIO ──[RG 1k]──┬── GATE
                   │
                  ┌┴┐
                  │ │ RPD 100k
                  └┬┘
                  GND
```

This is called a **low-side switch** because it switches the GND side of the load. It's the easiest MOSFET switch to drive from a microcontroller.

### Idea 3: "Logic-level" MOSFET
Many MOSFETs need 10 V on the gate to turn fully on. With a 3.3 V GPIO they'd be only half on, with ohms instead of milliohms. You need a **logic-level** part, whose datasheet gives R_DS(on) at **V_GS = 2.5 V** (or lower).

Our part, the **AO3400A** (the N-channel sibling of the AO3401A from Exercise 5, also SOT-23):
| V_GS | R_DS(on) |
|---|---|
| 4.5 V | ≈ 20 mΩ |
| 3.3 V | ≈ 25 mΩ |
| 2.5 V | ≈ 33 mΩ |
| V_th | 0.65 to 1.45 V (typ ≈ 1 V) |
| V_DS max | **30 V** |

**Rule of thumb:** pick a MOSFET whose R_DS(on) is specified at a V_GS *below* your logic voltage.

### Idea 4: The gate is a capacitor
The gate is insulated, so no DC current flows into it. But it is a small **capacitor** (C_iss ≈ 0.6 nF for our model). Switching = charging and discharging that capacitor through the gate resistor, exactly the RC charging curve from Exercise 3:

**τ_gate = R_G × C_iss**

### Idea 5: The two gate resistors
- **RG = 1 kΩ** (series): limits the GPIO current while it charges the gate: I_peak = 3.3 V / 1 kΩ = 3.3 mA, inside the Pico's default 4 mA drive setting. It slows the edges to about a microsecond, which is no problem for a motor.
- **RPD = 100 kΩ** (pull-down, gate to GND): while the Pico boots, or if the wire falls off, the GPIO is **floating** (high-impedance). A floating gate can pick up charge and turn the MOSFET half on. The pull-down holds the gate at 0 V, so the motor stays **off by default**.

RG and RPD form a divider too: V_gate = 3.3 × 100k / 101k = **3.27 V**. Close enough to 3.3 V.

### Idea 6: Inductors and the flyback diode
A motor is a coil, an **inductor (L)**. The golden rule for an inductor is the mirror of the capacitor rule:

**An inductor cannot change its current instantly.**

When the MOSFET turns off, the motor current (80 mA) wants to keep flowing. With nowhere to go, the inductor raises the drain voltage as high as it takes: tens of volts, until something breaks down (here: the MOSFET itself, rated 30 V).

The **flyback diode** D1, across the motor, gives that current a path: drain > D1 > VBAT > back through the motor. The drain is then clamped to **VBAT + Vf**, and the current dies away with the time constant

**τ_L = L / R**

**Orientation:** the cathode goes to **VBAT**, the anode to the **drain**. In normal operation it is reverse biased and does nothing.

### Idea 7: Why not switch the divider with this?
Tempting: put Q1 under R2 of the Exercise 2 divider to stop its 14 µA when not measuring. But with Q1 off, nothing pulls the ADC node down, so it rises to **VBAT through R1: up to 4.2 V on a 3.3 V pin**. A low-side switch is wrong here. The divider needs a **high-side** switch (a P-MOSFET, as in Exercise 5, driven by an N-MOSFET like this one). That's the next exercise.

---

## Part 2: Worked examples (by hand, before the simulator)

Conditions: **VBAT = 3.7 V**, motor **RM = 47 Ω**, **LM = 1 mH**, GPIO 0 / 3.3 V, **RG = 1 kΩ**, **RPD = 100 kΩ**.

### Example A: GPIO low (motor off)
- V_GS = 0, Q1 off. No current through the motor, so no drop across it.
- **V(DRAIN) = 3.7 V**, motor current ≈ 0 (leakage under 1 nA).

### Example B: GPIO high (motor on)
- V_gate = 3.27 V, so R_DS(on) ≈ 25 mΩ.
- I = 3.7 / (47 + 0.025) ≈ **78.7 mA**
- V_DS = 0.0787 × 0.025 ≈ **2.0 mV**
- P_Q1 = I² × R = 0.0787² × 0.025 ≈ **0.15 mW**. The SOT-23 won't even get warm.
- GPIO current (steady): 3.3 V / 101 kΩ ≈ **33 µA**, all of it through the pull-down.

The GPIO supplies 33 µA to switch 79 mA: about **2400× gain**.

### Example C: How fast the gate charges
- τ_gate = 1 kΩ × 0.6 nF ≈ **0.6 µs**
- The gate passes V_th (1 V) after about 0.35 τ ≈ **0.2 to 0.4 µs**, and reaches 3 V (≈ 92%) after about 2.5 τ ≈ **1.5 µs** (a bit longer in reality, because the gate-drain capacitance has to be charged too).
- Peak GPIO current: 3.3 V / 1 kΩ = **3.3 mA**.

### Example D: How fast the motor current rises
- τ_L = 1 mH / 47 Ω ≈ **21 µs**
- The current reaches 63% (≈ 50 mA) about 21 µs after the edge, and is fully on after about 5τ ≈ **0.1 ms**.

The gate switches in about 1 µs, so the speed is set by the **motor**, not by the MOSFET.

### Example E: Turn-off with the flyback diode
- The inductor keeps 78.7 mA flowing, now through D1.
- 1N5817 at about 80 mA: Vf ≈ 0.28 V (Exercise 4).
- **V(DRAIN)peak ≈ 3.7 + 0.28 ≈ 3.98 V**
- The current dies away with τ ≈ 21 µs (to 37% after ≈ 20 µs).

### Example F: Turn-off without the flyback diode
- No path for the current. The drain flies up until the MOSFET's body diode breaks down (avalanche) at about **30 V**, which is exactly the part's maximum rating.
- The coil's energy, E = ½ L I² = ½ × 1m × 0.0787² ≈ **3 µJ**, is dumped into the MOSFET on every single switch-off. A bigger motor means a dead MOSFET.

### Example G: Where the MOSFET switches
Sweep the GPIO voltage slowly from 0 to 3.3 V:
- below about 0.6 V: off, V(DRAIN) = 3.7 V
- about 0.8 to 1.2 V: the switch-over (the threshold region)
- above about 1.2 V: on, V(DRAIN) only a few mV

So even a 1.8 V logic signal would switch this part. A non-logic-level MOSFET (V_th of 2 to 4 V) would barely turn on at 3.3 V.

### Summary of predictions
| Quantity | Hand calculation |
|---|---|
| V(DRAIN), GPIO low | 3.7 V |
| Motor current, GPIO high | ≈ 78.7 mA |
| V_DS(on) | ≈ 2.0 mV |
| P in Q1 | ≈ 0.15 mW |
| V(GATE), GPIO high | ≈ 3.27 V |
| GPIO current, steady / peak | ≈ 33 µA / 3.3 mA |
| Gate reaches 3 V | ≈ 1.5 µs after the edge |
| Motor current 63% | ≈ 21 µs after the edge |
| V(DRAIN) peak at turn-off, with D1 | ≈ 3.98 V |
| V(DRAIN) peak at turn-off, without D1 | ≈ 30 V |

---

## Part 3: The circuit in KiCad

### Parts
| Ref | Symbol | Value | Footprint | Notes |
|---|---|---|---|---|
| VBAT | `VDC` (Simulation_SPICE) | 3.7 | `PinHeader_1x02_P2.54mm_Vertical` | battery in |
| VGPIO | `VPULSE` (Simulation_SPICE) | settings below | `PinHeader_1x02_P2.54mm_Vertical` | GPIO + GND from the Pico |
| Q1 | `AO3400A` (Transistor_FET) | AO3400A | `SOT-23` (comes with the symbol) | |
| D1 | `1N5817` (Diode) | 1N5817 | `D_DO-41_SOD81_P10.16mm_Horizontal` | flyback |
| RG | `R` | 1k | `R_0603_1608Metric` | |
| RPD | `R` | 100k | `R_0603_1608Metric` | |
| RM | `R` | 47 | none | motor stand-in, **Exclude from board** |
| LM | `L` | 1m | none | motor stand-in, **Exclude from board** |
| J1 | `Conn_01x02` | Motor | `JST_PH_B2B-PH-K` or `PinHeader_1x02_P2.54mm_Vertical` | **Exclude from simulation** |
| — | GND, PWR_FLAG | | | |

If there's no `AO3400A` symbol, use the generic N-MOSFET (`Q_NMOS_GSD` in KiCad 8, `Q_NMOS` with G-S-D order in newer versions) with footprint `Package_TO_SOT_SMD:SOT-23`. Pinout: **1 = G, 2 = S, 3 = D** (same as the AO3401A).

**The motor trick:** RM + LM model the motor in the simulator but don't exist on the board; J1 is the real motor connector but has no model. Wire J1 **in parallel** with the RM + LM chain (pin 1 to VBAT, pin 2 to DRAIN). Then the same schematic works for both simulation and PCB.

### Step by step: the schematic
1. New project `ex6_mosfet_switch`, own folder, own repository.
2. **VBAT +** to the top of RM. RM bottom to LM, LM to **Q1 D**. **Q1 S** to GND. VBAT − to GND.
3. **D1**: anode to Q1 D, **cathode to VBAT +**.
4. J1 pin 1 to VBAT +, pin 2 to Q1 D.
5. **VGPIO +** to RG, RG to **Q1 G**. RPD from Q1 G to GND. VGPIO − to GND.
6. Labels: `VBAT`, `DRAIN`, `GATE`, `GPIO`.
7. `PWR_FLAG` on `VBAT` and GND.
8. RM and LM: Properties > tick **Exclude from board**. J1: tick **Exclude from simulation**.
9. **ERC**: 0 errors.

### VPULSE settings (VGPIO)
| Setting | Value | Meaning |
|---|---|---|
| y1 | 0 | GPIO low |
| y2 | 3.3 | GPIO high |
| td | 100u | wait 100 µs before switching on |
| tr | 10n | rise time (a real GPIO edge is a few ns) |
| tf | 10n | fall time |
| tw | 1m | motor on for 1 ms |
| per | 2m | repeat every 2 ms |

### Step by step: SPICE models (built-in, no model file)
**D1 (Schottky), same as Exercises 4 and 5:**
**Simulation Model...** > **Built-in SPICE model**, Device **D**: `Is = 31.7u`, `N = 1.373`, `Rs = 0.051`.
**Pin Assignments:** symbol **K** (pin 1) to model **cathode**, **A** (pin 2) to **anode**. This is the one that caught you before: check it, and check that K is the end wired to VBAT.

**Q1 (N-MOSFET):**
1. **Simulation Model...** > **Built-in SPICE model**, Device **NMOS**, Type **VDMOS**.
2. Parameters:

   | Parameter | Value | What it does |
   |---|---|---|
   | `vto` | `1.0` | threshold (**positive** for N-channel) |
   | `kp` | `30` | how strongly it conducts |
   | `rd` | `5m` | drain resistance |
   | `rs` | `5m` | source resistance |
   | `is` | `1p` | body diode saturation current |
   | `n` | `1.2` | body diode emission coefficient |
   | `rb` | `20m` | body diode series resistance |
   | `bv` | `30` | body diode breakdown (the 30 V rating) |
   | `cgs` | `500p` | gate-source capacitance |
   | `cgdmax` | `200p` | gate-drain capacitance, MOSFET on |
   | `cgdmin` | `20p` | gate-drain capacitance, MOSFET off |
   | `a` | `1` | how cgd moves between min and max |
   | `cjo` | `150p` | body diode capacitance |

   This gives R_DS(on) ≈ 33 / 25 / 20 mΩ at V_GS = 2.5 / 3.3 / 4.5 V, close to the AO3400A datasheet.
3. **Pin Assignments:** symbol **D** to model **D**, **G** to **G**, **S** to **S**. The symbol's pin *numbers* are 1 G, 2 S, 3 D, while the model's order is D, G, S, so if KiCad matched by number instead of name you'd get nonsense. Check it.

**LM:** the `L` symbol is simulated automatically (ideal inductor), like R.

### Step by step: simulation
**Check 1: Operating point, GPIO low and high**
1. Temporarily set VGPIO to a `VDC` model of `0` (or simply use `.op`: at t = 0 the pulse is at y1 = 0). Run **OP**.
2. Read `V(/DRAIN)` (≈ 3.7 V) and `I(VBAT)` (≈ 0).
3. Set it to `3.3` and run **OP** again. Read `V(/DRAIN)` (≈ 2 mV, you need the digits), `V(/GATE)`, `I(VBAT)` and `I(VGPIO)`.
4. Put the VPULSE model back afterwards.

**Check 2: Transient, the GPIO pulse**
1. **TRAN**, Time step **10n**, Stop time **4m**.
2. Plot `V(/GPIO)`, `V(/DRAIN)` and `I(LM)` (the motor current).
3. What to look for:
   - `I(LM)` rises along an RC-like curve to about 79 mA, `V(/DRAIN)` drops to almost 0.
   - At 1.1 ms the GPIO goes low: `V(/DRAIN)` jumps to about 3.98 V (VBAT + Vf), then settles at 3.7 V while `I(LM)` decays.
4. **Zoom in** on the turn-on edge (100 µs to 104 µs): plot `V(/GATE)`. It curves up like the Exercise 3 capacitor, with a small flat step (the **Miller plateau**, where the gate-drain capacitance is being charged). Read the time it crosses 3 V.
5. Zoom in on the turn-off (1.1 ms to 1.2 ms) and read when `I(LM)` falls to 29 mA (37%).
6. Plot `I(VGPIO)`: short 3.3 mA spikes at each edge, then the tiny 33 µA.

**Check 3: Remove the flyback diode**
1. D1 > Properties > tick **Exclude from simulation**. Run the transient again.
2. `V(/DRAIN)` now spikes to about **30 V** at turn-off. That's the MOSFET's body diode in avalanche, at its absolute maximum rating.
3. Untick it afterwards.

**Check 4 (optional): DC sweep of the gate**
1. Set VGPIO to `VDC`, then DC Transfer, source **VGPIO**, 0 to 3.3 V, step 0.01.
2. Plot `V(/DRAIN)`: flat at 3.7 V, a steep drop between about 0.8 and 1.2 V, then near 0.

### Results (fill in the simulator column)
| Quantity | Hand calculation | Simulator |
|---|---|---|
| V(DRAIN), GPIO low | 3.7 V | |
| Motor current, GPIO high | ≈ 78.7 mA | |
| V_DS(on) | ≈ 2.0 mV | |
| P in Q1 | ≈ 0.15 mW | |
| V(GATE), GPIO high | ≈ 3.27 V | |
| GPIO current, steady / peak | ≈ 33 µA / 3.3 mA | |
| Gate reaches 3 V after the edge | ≈ 1.5 µs | |
| Motor current 63% after turn-on | ≈ 21 µs | |
| V(DRAIN) peak at turn-off, with D1 | ≈ 3.98 V | |
| Motor current 37% after turn-off | ≈ 21 µs | |
| V(DRAIN) peak, without D1 | ≈ 30 V | |
| ERC | | |
| DRC | | |

(I ran these exact parameters in ngspice 42: 3.7 V with 0.3 nA leakage, 78.71 mA, 1.94 mV, 0.15 mW, 3.267 V, 32.7 µA / 3.27 mA, 1.8 µs, 21.5 µs, 3.98 V, 20 µs and 30.6 V. Your KiCad numbers should match closely.)

### From schematic to PCB
1. **F8**. RM and LM should **not** appear on the board, J1 should. If RM/LM show up, the "Exclude from board" box wasn't ticked.
2. Q1 SOT-23: hover over the pads to confirm 1 G, 2 S, 3 D.
3. Motor current path (J1 > Q1 drain > Q1 source > GND): **0.5 mm** tracks. Gate tracks can stay thin.
4. Place **D1 close to J1**, so the flyback loop is short.
5. Place **RPD close to Q1's gate**.
6. Edge.Cuts outline, route with **X**, **DRC** to 0 violations / 0 unconnected, **Alt+3** for the 3D check (D1 stripe towards VBAT).

---

## Part 4: Things to watch for in KiCad

### Simulation (SPICE)
1. **`vto` is positive for N-channel** (+1.0). A negative value makes a MOSFET that's already on with 0 V on the gate: the motor never turns off.
2. **Time step matters.** The gate edge takes about 1 µs; with a 10 µs step you'd miss it completely. Use 10n for edges, or zoom with a separate short run.
3. **Plot inductor current as `I(LM)`**, not the battery current: the battery current goes to zero instantly at turn-off, the motor current doesn't.
4. **Exclude from simulation / Exclude from board** lets one schematic serve both. Use it for any part that's only a model (RM, LM) or only a connector (J1).

### PCB
1. Keep high-current loops short and wide: battery, motor, MOSFET, GND.
2. Flyback diode right at the motor connector.

### Lessons learned
- A low-side N-MOSFET lets a 3.3 V GPIO switch a big current with only a few µA of steady gate current.
- Use a **logic-level** MOSFET: R_DS(on) must be specified at a V_GS below your logic voltage.
- Always put a **pull-down** on the gate, so the load is off while the GPIO floats.
- Any coil (motor, relay, buzzer, solenoid) needs a **flyback diode**, cathode to the supply.
- The gate is a capacitor; RG sets the switching speed and limits the GPIO current.
- A low-side switch is wrong for anything whose GND side carries a signal (like the ADC divider). That needs a high-side switch.

---

## Debugging checklist
- **Motor never turns on, V(DRAIN) stays 3.7 V:** gate not reaching Q1 (check RG wiring and the `GATE` label), `vto` too high, or G and S swapped in Pin Assignments.
- **Motor never turns off:** `vto` is negative, or D and S are swapped (the body diode then conducts).
- **Huge current (tens of amps) when the GPIO goes high:** D1 is the wrong way round. With the anode at VBAT and the cathode at the drain, D1 plus Q1 short the battery to GND. Check the wiring *and* the K/A pin assignment.
- **Drain spike of about 30 V with D1 in place:** D1 is excluded from simulation, or not actually connected across the motor.
- **V_DS(on) is volts instead of mV:** the MOSFET is only half on. Check V(GATE) (RG and RPD swapped gives only 0.03 V on the gate).
- **Transient looks smooth with no edges:** time step too large.
- **"Missing model":** Q1 or D1 has no Simulation Model, or J1 isn't excluded from simulation.
- **RM/LM appear on the PCB:** tick Exclude from board.
- **ERC "power input not driven":** `PWR_FLAG`.
- Always **predict first** (I = V/R, V_DS = I × R_DS(on), τ = R × C and L / R), then simulate.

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
1. **High-side switch for the battery divider:** a P-MOSFET (Exercise 5) on the top of the divider, driven by an N-MOSFET (this exercise), so the Pico can cut the divider off completely between measurements.
2. **I2C pull-ups:** the resistors every I2C bus needs (MAX30102, MPU-6050 and SSD1306 all use I2C).
3. **Practice board:** divider + RC filter + P-MOSFET protection + motor switch on one small board.
4. **Carrier board:** the real fatigue-monitor board for the Pico W, using everything above.
