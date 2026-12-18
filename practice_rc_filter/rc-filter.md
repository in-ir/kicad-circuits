# Exercise 3: RC low-pass filter for a jittery signal

## Goal
The battery-divider signal from Exercise 2 goes to the Pico W ADC pin on the fatigue-monitor carrier board (Pico W, MAX30102, MPU-6050, SSD1306, LiPo, TP4056). In real life that line is **jittery**: the charger, the Wi-Fi radio and the sensors all add small fast wiggles to it. The Pico reads those wiggles, so the battery reading jumps around.

The fix: add a **resistor plus a capacitor** (an **RC low-pass filter**). Slow changes, like the battery slowly running down, pass through. Fast wiggles get smoothed away.

In this exercise we don't use the battery. We feed the filter a clean **square wave** (0 V, then 3.3 V, then 0 V again...) and watch how the capacitor turns sharp edges into smooth curves. That shows exactly how fast the filter reacts.

---

## Part 1: The ideas you need first

### Idea 1: What a capacitor is
A **capacitor** is two metal plates very close together, with an insulator in between. It stores electric charge, a bit like a tiny rechargeable bucket.
- Fill it (charge it) and the voltage across it goes up.
- Empty it (discharge it) and the voltage goes down.
- Filling and emptying take **time**, because the current has to flow in or out through something (here, the resistor).

### Idea 2: The farad
Capacitance is measured in **farads (F)**. One farad is huge, so real parts use small units:

| Unit | Meaning | In farads |
|---|---|---|
| µF (microfarad, written `u` in KiCad) | one millionth | 0.000001 F = 10⁻⁶ F |
| nF (nanofarad, `n`) | one billionth | 0.000000001 F = 10⁻⁹ F |
| pF (picofarad, `p`) | one trillionth | 10⁻¹² F |

Handy: **100 nF = 0.1 µF**. 1000 nF = 1 µF.

### Idea 3: The golden rule: a capacitor cannot change its voltage instantly
To change the voltage, charge must flow in or out, and that takes time. So if the input suddenly jumps from 0 V to 3.3 V, the capacitor voltage **does not jump**. It starts at 0 V and climbs smoothly. This one rule explains everything below.

### Idea 4: The time constant τ (tau)
How fast the capacitor charges depends on R and C:

**τ = R × C** (ohms × farads = seconds)

- Bigger R: less current flows, so slower charging.
- Bigger C: a bigger bucket, so slower filling.

### Idea 5: The charging curve
When the input steps from 0 V up to Vin, the output (the capacitor voltage) follows:

**Vout = Vin × (1 − e^(−t/τ))**

- t is the time since the step.
- e is a math constant, about 2.718. Any calculator has an `e^x` button.

You don't need to love the formula. Remember the milestones:

| Time | Charged to | Note |
|---|---|---|
| 1 τ | **63%** | the definition of τ |
| 2 τ | 86% | |
| 3 τ | 95% | |
| 5 τ | **about 99%** | "basically full" |

Discharging (input goes back to 0 V) is the mirror image: after 1 τ it has dropped to 37%, after 5 τ to about 1%.

### Idea 6: What a filter is, and "low-pass"
A **filter** lets some signals through and blocks others, depending on how fast they change (their **frequency**, in hertz, Hz = times per second).
- **Low-pass** = lets **low** (slow) frequencies **pass**, blocks fast ones.
- Why it works: a slow signal gives the capacitor plenty of time to follow it. A fast wiggle is gone before the capacitor can react, so it gets flattened.

### Idea 7: The cutoff frequency
The boundary between "passes" and "blocked" is the **cutoff frequency**:

**fc = 1 / (2 × π × R × C)** = 1 / (2π τ)

- Much slower than fc: passes almost unchanged.
- At fc: the signal is reduced to about 70% (this is where the filter "starts" working).
- Faster than fc: reduced more and more (10× faster ≈ 10× smaller).

### The circuit
```
             R1 = 10k
  Vin ───────/\/\/\───────┬──────────► Vout  (smoothed signal, to the ADC pin)
  (V1 +)                  │
                         ═╪═  C1 = 100n
                          │
  V1 − ───────────────────┴──── GND
```
The resistor feeds the capacitor. Vout is the voltage across the capacitor.

---

## Part 2: Worked examples (by hand, before the simulator)

We use **R = 10 kΩ** and **C = 100 nF**.

### Example A: Time constant
τ = R × C = 10 000 Ω × 0.000 000 1 F = 0.001 s = **1 ms**

### Example B: Cutoff frequency
fc = 1 / (2 × 3.1416 × 0.001) = 1 / 0.006283 ≈ **159 Hz**

So wiggles much faster than 159 Hz get smoothed. The battery voltage changes over hours, which is far, far slower, so it passes untouched.

### Example C: Voltage after a 3.3 V step
Vout = 3.3 × (1 − e^(−t/τ))

| Time | t/τ | e^(−t/τ) | Vout |
|---|---|---|---|
| 0 ms | 0 | 1 | **0 V** (golden rule: no instant jump) |
| 1 ms | 1 | 0.368 | 3.3 × 0.632 ≈ **2.09 V** |
| 2 ms | 2 | 0.135 | 3.3 × 0.865 ≈ 2.85 V |
| 3 ms | 3 | 0.050 | 3.3 × 0.950 ≈ 3.13 V |
| 5 ms | 5 | 0.0067 | 3.3 × 0.993 ≈ **3.28 V** |

### Example D: What the square wave will do
The input stays high for **5 ms** (= 5 τ) and low for 5 ms. So in each half:
- Rising half: output climbs from about 0 V to about **3.28 V**.
- Falling half: output drops back down to almost 0 V (about 0.02 V).

Prediction: the output looks like a square wave with **rounded "shark-fin" corners**, reaching nearly full height each time.

---

## Part 3: The circuit in KiCad

### Parts
| Ref | Symbol | Value | Footprint |
|---|---|---|---|
| V1 | `VPULSE` (Simulation_SPICE library) | square wave, settings below | `PinHeader_1x02_P2.54mm_Vertical` (on the real board, the input wire comes in here) |
| R1 | `R` | 10k | `R_0603_1608Metric` |
| C1 | `C` | 100n | `C_0603_1608Metric` |
| — | GND, PWR_FLAG | | |

### VPULSE settings
| Setting | Value | Meaning |
|---|---|---|
| y1 | 0 | low voltage |
| y2 | 3.3 | high voltage |
| td | 0 | delay before the first pulse |
| tr | 1u | rise time (1 µs, practically instant) |
| tf | 1u | fall time |
| tw | 5m | pulse width: stays high for 5 ms |
| per | 10m | period: one full cycle every 10 ms (so 100 Hz) |

### Simulation: Transient analysis
**Transient** = "show me what happens over time" (like an oscilloscope).
- **Stop time:** 20m (20 ms, two full cycles)
- **Time step:** 10u (10 µs between points)

What you see:
- **Blue: input**, a sharp square wave from 0 to 3.3 V.
- **Red: output**, smooth curves rising and falling, reaching about 2.09 V at 1 ms and about 3.28 V at 5 ms. Matches the prediction.

Reading the simulator log:
- The rows of **zeros** at the start are just the **initial state** (at t = 0 the capacitor is empty, by the golden rule). Not an error.
- **2049 rows** is the number of time points the simulator calculated, not a problem count.

### From schematic to PCB
1. **F8** (Update PCB from Schematic) brings V1's header, R1 and C1 onto the board.
2. Route with **X**, following the ratsnest lines.
3. Draw the board outline on **Edge.Cuts** (not F.Cu).
4. Run **DRC** until it shows **0 violations, 0 unconnected items**.
5. **3D viewer: Alt+3.** If the text looks mirrored, you are looking from underneath: use **View > Flip Board**.

### Results
| Check | Hand calculation | Simulator / tool |
|---|---|---|
| τ | 1 ms | curve reaches 63% at 1 ms |
| fc | ≈ 159 Hz | (from τ) |
| Vout at 1 ms | 2.09 V | ≈ 2.09 V |
| Vout at 5 ms | ≈ 3.28 V | ≈ 3.28 V |
| ERC | | **0 errors** |
| DRC | | **no issues found** |

---

## Part 4: Lessons learned in KiCad

### Simulation (SPICE)
1. **A source symbol becomes the signal.** `VPULSE` is both the "signal generator" in the simulator and, with a footprint, a 2-pin header on the real board.
2. **Transient analysis** is the one for anything that changes over time. `.op` would only show one snapshot.
3. **Pin mapping matters.** For V1, pin 1 is **+** and pin 2 is **−**. If they're swapped, the output is upside down (negative).
4. **The log's zeros are the starting state**, not a failure.

### PCB
1. Footprints for small parts: `R_0603_1608Metric`, `C_0603_1608Metric` (0603 = 1.6 × 0.8 mm).
2. Capacitor pads, like resistor pads, are interchangeable for this kind of (ceramic) capacitor. Follow the ratsnest.
3. Edge.Cuts for the outline, and the 3D viewer to sanity-check the result.

---

## Debugging checklist
- **Run does nothing / no plot:** no analysis is defined, so no job runs. Set up **Transient** (stop 20m, step 10u) first.
- **Output is negative or upside down:** check the V1 **pin mapping** (pin 1 = +, pin 2 = −).
- **Simulator complains about a missing model:** a part without a model (e.g. a connector or mounting hole) must have **Exclude from simulation** ticked.
- **Output looks exactly like the input (no rounding):** check C1 is `100n`, not `100p`; check C1 really goes from Vout to GND.
- **Output barely rises:** C or R is too big (e.g. `100u` instead of `100n`); τ is then much longer than 5 ms.
- **Log full of zeros at the start:** that's the initial state. Fine.
- **ERC "power input not driven":** add a `PWR_FLAG` on that net.
- **DRC unconnected items:** route the remaining ratsnest lines. **Board outline missing:** move it to Edge.Cuts.
- **3D text is mirrored:** View > Flip Board.
- Always **predict first** (τ, 63%, 5 τ), then simulate.

---

## Git note
- Give **each KiCad project its own repository** (this one separate from Exercises 1 and 2).
- Add a `.gitignore` with:
  ```
  *-backups/
  *-cache.lib
  .history/
  ```
  These are files KiCad makes automatically; they don't belong in git.

---

## Next exercises
1. **Schottky vs silicon diode:** compare the voltage drop (about 0.3 V vs 0.7 V), e.g. for reverse-battery protection.
2. **MOSFET switch:** let the Pico turn something on and off (or switch the divider off to save battery).
3. **I2C pull-ups:** the resistors every I2C bus needs (MAX30102, MPU-6050 and SSD1306 all use I2C).
4. **Practice board:** combine divider + RC filter + a few parts on one small board.
5. **Carrier board:** the real fatigue-monitor board for the Pico W, using everything above.
