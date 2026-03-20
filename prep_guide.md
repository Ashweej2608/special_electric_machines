# ⚡ SPECIAL ELECTRICAL MACHINES — COMPLETE EXAM GUIDE
### (10-Mark Answer Format | Based on Your Notes & Slides)

---

# ══════════════════════════════════════════
# 📌 TOPIC 1: SWITCHED RELUCTANCE MOTOR (SRM)
# ══════════════════════════════════════════

---

## 📖 10-MARK ANSWER: Principle of Operation of SRM

### Definition (Write first — 2 marks)
> A Switched Reluctance Motor (SRM) is a doubly-salient, singly-excited variable reluctance machine in which torque is produced due to the tendency of the rotor to align with the excited stator poles so as to minimize the reluctance of the magnetic path.

### Construction (3 marks)
- **Stator:** Has salient poles with concentrated windings. Opposite poles are connected in series to form one phase.
- **Rotor:** Has salient poles made of laminated steel. **No windings, no brushes, no permanent magnets.**
- **Air gap:** Very small at aligned axis, very large at unaligned (interpolar) axis.
- Common configurations: **6/4** (3-phase), **8/6** (4-phase), **10/4** (5-phase), **12/8** (3-phase)

> **Diagram to draw:** Draw stator with 6 salient poles (A, A', B, B', C, C') and rotor with 4 salient poles. Show concentrated winding on stator poles. Label "aligned" and "unaligned" positions.

### Principle of Operation (3 marks)
1. When a stator phase is excited, it creates a magnetic field.
2. The rotor pole nearest to the excited stator pole experiences a **reluctance torque** — it is pulled toward the excited stator pole to **minimize the reluctance** (i.e., maximize inductance).
3. Current pulse must be applied when **dL/dθ is positive** (inductance is increasing — rotor moving toward alignment).
4. As rotor aligns with excited stator poles, the **next phase is energized** before complete alignment.
5. This sequential switching of phases produces **continuous rotation**.

> **Key Rule:** Torque T = ½ i² (dL/dθ)
>
> For **positive torque (motoring):** excite phase when dL/dθ > 0 (inductance rising)
> For **braking/negative torque:** excite phase when dL/dθ < 0 (inductance falling)

### Step Angle Formula (1 mark)
```
Step Angle (β) = 360° / (Ns × Nr)   [for single phase]
             OR = 360° / (q × Nr)    [general]
```
where Ns = stator poles, Nr = rotor poles, q = number of phases

### Torque Equation
```
T = ½ × i² × (dL/dθ)   [Nm]
```
- T depends only on magnitude of current (not polarity) → **unipolar current** is sufficient.

### Advantages
- No rotor windings → simple, robust, low maintenance
- No PM → low cost, high temperature tolerance
- Ventilation simpler (losses mainly in stator)
- No shoot-through faults in converter
- Each phase independently controlled

### Disadvantages
- Torque ripple at high speed → acoustic noise
- Large capacitor needed at high speed to suppress current harmonics
- Stator winding must carry magnetising current (needs higher VA rating)
- Very small aligned air gap needed (precision manufacturing)

### Applications
- Washing machines, vacuum cleaners, fans
- Machine tools: drilling, lathes, planers
- EV drives, wind turbines
- Pumps, compressors, conveyors

---

## 📖 10-MARK ANSWER: Power Converter Circuits for SRM

### Introduction
> The power converter for SRM must be capable of supplying **unidirectional current pulses** to each phase winding in synchronism with the rotor position. Unlike AC machines, the current reversal is **not required** since torque depends on i², not polarity.

---

### 1. Classical (Asymmetric Bridge) Converter — Most Important

**Circuit (per phase):** 2 switches (S1, S2) + 2 diodes (D1, D2) per phase, connected in asymmetric H-bridge.

**Diagram:** Draw: +Vs rail → S1 → Phase Winding → S2 → -Vs rail. Diode D1 from junction of winding-S2 to +Vs. Diode D2 from -Vs to junction S1-winding. Back EMF source Eb in series with winding.

**Modes of Operation:**

| Mode | Switches | Current Path | Voltage Applied |
|------|----------|-------------|-----------------|
| Charging (Magnetisation) | S1 & S2 ON | Source → Winding | +Vs |
| Freewheeling | S1 OFF, S2 ON | Winding → D2 → S2 | 0 V |
| Demagnetisation (Regeneration) | S1 & S2 OFF | Winding → D1 → Source → D2 → Winding | -Vs |

**Working:**
- When S1 & S2 are triggered ON: current flows from source to phase winding (charging)
- When S1 is turned OFF: current freewheels through S2 & D2
- When both OFF: stored energy returns to source through D1 & D2 (regenerative braking) — current quickly reduces to zero

**Advantages:** Each phase independently controlled, regenerative braking possible
**Disadvantage:** Requires **2 switches per phase** → higher device count (e.g., 6 switches for 3-phase)

---

### 2. (N+1) Switch Converter

**Concept:** Phases **share** one common switch to reduce device count.
- Total switches = N + 1 (N = number of phases)
- For 3-phase: 4 switches (T1, T2, T3, T4) + 4 diodes

**Phase A:** Charging → T1 & T2 ON | Discharge → D1 & D2 | Freewheeling → T2 & D1
**Phase B:** Charging → T2 & T3 ON | Discharge → D2 & D3 | Freewheeling → T2 & D3

**Disadvantage:** At high speed, phase currents overlap — **independent control is lost**. Current ratings of shared devices are higher.

---

### 3. (N+2) Switch Converter
- One additional switch and diode compared to (N+1) converter
- **Non-adjacent phases share devices** → each device carries only one phase current at a time
- Independent phase current control retained even at high speed
- Suitable only for **even number of phases**

---

### 4. Alternative (N+1) Switch Converter for 3-Phase SRM
- T1 and D1 are shared by ALL THREE phases (higher current rating needed)
- Phase A: T1 T2 ON | Phase B: T1 T3 ON | Phase C: T1 T4 ON
- Phase currents cannot be independently controlled when they overlap at high speed

---

### 5. C-Dump Converter
**Circuit:** Contains **boost converter + buck converter** combination.
- Boost part: Vdc, phase winding, T1, D1, C1 (dump capacitor)
- Buck part: C1, Tr, Dr, Lr, Vdc

**Working:**
- When T1 ON: Vdc applied to phase winding (current builds up)
- When T1 OFF: current flows through D1, charges capacitor C1 (energy is "dumped" into C1)
- Tr controls voltage across C1; Dr & Lr form the buck converter to return energy to supply

**Advantage:** Allows independent phase control; energy recovery
**Disadvantage:** Complex circuit; extra switch and inductor needed

---

### Comparison Table

| Converter Type | Switches | Diodes | Independent Control | Notes |
|----------------|----------|--------|---------------------|-------|
| Classical (Asymmetric) | 2N | 2N | Yes | Best performance |
| (N+1) Switch | N+1 | N+1 | Only at low speed | Reduced devices |
| (N+2) Switch | N+2 | N+2 | Yes | Even phases only |
| C-Dump | N+1 | N+1+Dr | Yes | Needs extra Lr, Tr |

---

## 📖 10-MARK ANSWER: Low Speed and High Speed Operation of SRM

### Low Speed Operation (Below Base Speed ωb)

**Condition:** Back EMF (Eb) < DC supply voltage (Vs)

**Method: Hysteresis (Current Chopping) Control**

**Working:**
1. Phase is turned ON at **unaligned position** (maximum dL/dθ region)
2. Current rises rapidly (since Eb << Vs)
3. Phase current is regulated between **Imin and Imax** using hysteresis control:
   - When i > Imax: switch OFF → current freewheels through S2 & D2 (drops to Imin)
   - When i < Imin: switch ON again → current rises back to Imax
4. This continues until rotor reaches **aligned position**, then phase is switched OFF

**Result:** Current is maintained at rated value; maximum torque is available.

**Diagram:** Draw L vs θ curve (rising from unaligned to aligned), below it show current waveform with hysteresis band (chopped between Imin and Imax), then current drops to zero at aligned position.

**Key Point:** At low speed, back EMF is negligible, so phase current amplitude can be varied from zero to rated to control torque.

---

### High Speed Operation (Above Base Speed ωb)

**Condition:** Back EMF (Eb) > DC supply voltage (Vs)

**Method: Single-Pulse (Advance Angle) Control**

**Why current drops:** At high speed, back EMF increases → net voltage available to drive current reduces → phase current drops even when switches are ON.

**Solution:** **Advance the turn-ON angle** (excite phase before the unaligned position)
- Phase winding is excited **ahead of the unaligned position**
- Turn-ON position is gradually advanced as rotor speed increases
- This gives more time for current to build up before the rotor reaches aligned position

**Working:**
1. Phase turned ON well before unaligned position
2. Current builds up during the period when Eb < 0 (still before unaligned)
3. At higher speeds, advancing the turn-ON further maintains current
4. Turn-OFF is at or near aligned position

**Limitation:** Maximum turn-ON advance is limited by the position where **dL/dθ becomes negative** (beyond which phase inductance has negative slope → braking torque would be produced).

**Natural Mode:** When rotor speed is very high, if advancing is insufficient, SRM torque drops significantly. This is called the **natural mode** of SRM.

---

### Speed-Torque Characteristic

**Diagram to draw:** 
- X-axis: Speed (ωb to ωo)
- Y-axis: Torque
- Two regions:
  - **Below ωb (Base Speed):** Constant Torque region (Ia = constant, flux = constant)
  - **Above ωb:** Constant Power region (torque falls, speed increases — field weakening equivalent via advance angle control)

**Key Statement:**
- Below base speed: Ia is kept constant by current chopping → Constant Torque
- Above base speed: Advance angle control → flux angle changes → Constant Power operation
- If rotor speed increases further: Torque drops as linear function of reciprocal of speed → **Constant Power**
- Maximum available power depends on turn-ON position of phase

---

## 🧠 CONCEPT SIMPLIFICATION — SRM

Think of SRM like a **relay chasing a metal object**:
- You have a metal piece (rotor pole) near an electromagnet (stator pole).
- You switch ON the electromagnet → it **pulls** the metal piece toward it.
- Just before it reaches → you switch OFF that coil and switch ON the next one.
- The metal chases each activated coil → continuous rotation!

The key insight: **more current = more force**, and direction doesn't matter (F = ½i² × dL/dθ).

---

## ⚠️ EXAM TIPS — SRM

- Always write: **"doubly salient, singly excited"** — 1 mark guaranteed
- Always mention: **T = ½ i² (dL/dθ)** — examiners look for this
- For converter questions: draw the circuit AND describe all 3 modes (charging, freewheeling, demagnetisation)
- Step angle formula: both versions (single phase and general)
- In low speed: say "hysteresis current control" | In high speed: say "advance angle / single pulse control"
- Common mistake: saying SRM needs **bipolar** current — **WRONG!** It needs only unipolar current.

---

## 🧾 MEMORY SHORTCUTS — SRM

- **SRM = No Magnets, No Rotor Windings, No Brushes** → 3 NOs
- **Torque formula:** T = ½ i² dL/dθ — "Half Eye Squared, Dial"
- **Low speed = Chop** | **High speed = Advance**
- **Step angle = 360 / (q × Nr)** — "3-6-0 over Q-N-R"
- **Asymmetric bridge = 2 switches + 2 diodes per phase** — "2 and 2"
- Converter modes: **"Charge → Freewheel → Dump"**

---

## 🔢 SOLVED NUMERICAL PROBLEMS — SRM

### Problem 1 (From your notes, Page 1)
**Q:** Calculate the step angle of a 3-phase SRM having 12 stator poles and 8 rotor poles. What is the commutation frequency if rotor speed = 6000 rpm?

**Solution:**
```
Step angle = 360° / (q × Nr)
           = 360° / (3 × 8) = 360/24 = 15°

Speed N = 6000 rpm
In rps = 6000/60 = 100 rps

Rotor poles = 8
∴ Pulses per second per phase = 100 × 8 = 800 rps (for one phase)

Period T = 1/100 = 10 ms (per revolution)
For 8 poles = 10/8 = 1.25 ms per pole

For each phase T = 10/3 = 3.33 ms
Frequency per phase = 1/1.25×10⁻³ = 800 Hz

Commutation frequency = Nr × rps / q
                     = 8 × 100 / 3 = 266.7 Hz
```
**Answer: Step angle = 15°, Commutation frequency = 266.7 Hz**

---

### Problem 2 (From your notes, Page 2)
**Q:** Consider an 8/6, 4-phase SRM. Find the current pulse (step angle).

**Solution:**
```
Stator poles = 8, Rotor poles = 6, Phases = 4

Step angle = 360° / (q × Nr) = 360° / (4 × 6) = 360/24 = 15°

Current pulse duration = 15° (step angle = current pulse width for forward motoring)
In one revolution of rotor: 6 pulses of positive torque per phase
```
**Answer: Step angle = Current pulse = 15°**

---

### Problem 3 (From your notes, Page 25)
**Q:** Calculate the step angle of a 5-phase SRM with 10 stator poles and 4 rotor poles. Find commutation frequency per phase at 6000 rpm.

**Solution:**
```
Step angle = 360° / (q × Nr) = 360° / (4 × 5) = 18°

N = 6000 rpm → 100 rps
4 rotor poles → 400 rps per revolution (total events)
Period = 1/400 = 2.5 ms

Frequency = 400 Hz (total)
Each phase = 400/5 = 80 Hz
```
**Answer: Step angle = 18°, Per-phase commutation frequency = 80 Hz**

---

### Instantaneous Torque Problem (Page 25 of your notes)
**Q:** SRM with 12 stator poles, 8 rotor poles, stator pole arc = 30°, rotor pole arc = 32°. Aligned inductance = 10.7 mH, unaligned inductance = 1.5 mH. Phase current = 7A. Rotor is 30° before aligned position. Calculate instantaneous torque.

**Solution:**
```
α = stator pole arc = 30°
Lmax = 10.7 mH, Lmin = 1.5 mH
i = 7A

dL/dθ = (Lmax - Lmin) / α (in radians)
       = (10.7 - 1.5) × 10⁻³ / (30 × π/180)
       = 9.2 × 10⁻³ / (π/6)
       = 9.2 × 10⁻³ / 0.5236
       = 0.01757 H/rad

T = ½ × i² × dL/dθ
  = ½ × (7)² × 0.01757
  = ½ × 49 × 0.01757
  = 0.430 N·m
```
**Answer: T = 0.430 N·m** ✓ (Matches your notes!)

---

### Practice Problems (Solve Yourself)

**P1:** A 3-phase SRM has 12 stator poles and 8 rotor poles. Calculate step angle, steps per revolution, and commutation frequency per phase at 3000 rpm.
> Answers: β = 15°, 24 steps/rev, 400 Hz/phase

**P2:** For an 8/6 SRM: Lmax = 15 mH, Lmin = 2 mH, stator pole arc = 22.5°, current = 10A. Find instantaneous torque.
> Answer: T ≈ 1.66 N·m

---

## 🔥 EXPECTED 10-MARK QUESTIONS — SRM

1. Explain the principle of operation of SRM with neat sketches of stator-rotor configuration and inductance profile.
2. Describe the classical (asymmetric bridge) converter for SRM with circuit diagram and explain all three modes of operation.
3. Compare (N+1) switch converter and asymmetric bridge converter for SRM. Draw circuits.
4. Explain low-speed (below base speed) operation of SRM using hysteresis control.
5. Explain high-speed operation of SRM using advance angle control. Draw speed-torque characteristics.
6. Derive the torque equation of SRM. Calculate torque for given parameters.
7. What are the advantages, disadvantages, and applications of SRM?

---
---

# ══════════════════════════════════════════════════════
# 📌 TOPIC 2: SYNCHRONOUS RELUCTANCE MOTOR (SynRM)
# ══════════════════════════════════════════════════════

---

## 📖 10-MARK ANSWER: Synchronous Reluctance Motor

### Definition
> A Synchronous Reluctance Motor (SynRM) is a type of synchronous motor where the rotor has **no windings and no permanent magnets**. Torque is produced due to the difference in reluctance along the d-axis (direct axis — low reluctance) and q-axis (quadrature axis — high reluctance) of the rotor.

---

### Construction

**Stator:**
- Standard 3-phase symmetrical distributed windings (same as induction motor stator)
- Produces a **sinusoidally distributed rotating magnetic field** in the air gap
- Has salient electromagnetic poles

**Rotor (most important part — 3 types):**
1. **Conventional salient-pole type:** Simple cut-away rotor with no material in d-axis path
2. **Transversally Laminated Anisotropy (TLA):** Laminations run transversely (perpendicular to axis). Flux barriers are punched/cut into the rotor. Used for **low-speed design**. Lamination weakens rotor shaft.
3. **Axially Laminated Anisotropy (ALA):** Laminations run along the length of the rotor. Non-magnetic packing material between laminations. Better saliency ratio (Xd/Xq higher). Axial bolts hold laminations → limits mechanical strength → limits max speed.

> **Key Rotor Principle:** The rotor has alternating layers of **ferromagnetic material** (iron — easy path for flux) and **non-magnetic material** (flux barriers). This creates high reluctance along one axis and low reluctance along the other.

> **Diagram to draw:** Draw a rotor cross-section with flux barriers (white regions cut into rotor). Mark d-axis (low reluctance) and q-axis (high reluctance). Show 2-pole and 4-pole configurations.

---

### Working Principle

1. 3-phase supply is given to stator → **rotating magnetic field** created at synchronous speed
2. Rotor tries to align its **d-axis (most magnetically conductive axis / least reluctance axis)** with the rotating stator field
3. This tendency to minimize reluctance (maximize inductance) produces **reluctance torque**
4. Rotor runs at **synchronous speed** (unlike SRM which needs switching)
5. The stator's sinusoidal MMF wave "pulls" the rotor d-axis to track it

**Key difference from normal synchronous motor:** SynRM has **no DC excitation on rotor** — purely reluctance-based torque.

---

### Why Higher SA/IA Ratio?

From your notes: When rotor has non-magnetic material (flux barriers), the **reluctance increases** due to many barriers. If conventional construction is used with same voltage and frequency, **more current is needed** to produce the same MMF → lower power factor (more reactive current needed).

```
If S = √(P² + Q²),  and P is same,
but Q (reactive) increases → total current increases → efficiency drops.
```

---

### Torque Equation

**For Salient Pole Synchronous Motor (with excitation):**
```
T = (3Vt²) / (2ωs × Xd × Xq) × (Xd - Xq) + (3 × Vt × Ef × sin δ) / (ωs × Xd)
```
where:
- Vt = terminal phase voltage
- Ef = excitation EMF
- Xd = d-axis synchronous reactance
- Xq = q-axis synchronous reactance
- δ = torque angle
- ωs = synchronous angular speed

**For Pure Synchronous Reluctance Motor (Ef = 0):**
```
╔══════════════════════════════════════════════╗
║  T = (3Vt²) / (2ωs × Xd × Xq) × (Xd - Xq) ║
║    = (3Vt²(Xd - Xq)) / (2ωs × Xd × Xq)     ║
╚══════════════════════════════════════════════╝
```

**For maximum torque:** Torque angle δ = 45°

**Key Observation:**
- Torque increases as **(Xd - Xq)** increases → need high **saliency ratio (Xd/Xq)**
- Higher the number of flux barriers → higher saliency → higher torque per ampere

---

### Phasor Diagram

**For SynRM (no excitation, Ef = 0):**

Phasor relationships:
- Vt = terminal voltage (reference phasor)
- Ia = armature current (lags Vt by angle φ — power factor angle)
- SynRM operates at **lagging power factor** (needs reactive current to magnetize)
- δ = angle between Vt and d-axis (torque angle)

> **Diagram to draw:**
> Draw Vt horizontally. Draw Ia lagging by φ. Draw d-axis at angle δ from Vt. 
> Decompose Ia into Id (d-axis component) and Iq (q-axis component).
> Vt = Id × Xd (approximately, for no resistance case)

**Power Factor Note (from your notes):**
- More SA/IA ratio → lower power factor → affects efficiency
- The motor ONLY runs at lagging and unity power factor
- SynRM always needs lagging current (acts as inductive load — needs reactive power from supply)

---

### Comparison: SynRM vs Conventional Synchronous Motor

| Feature | SynRM | Conventional Sync Motor |
|---------|-------|------------------------|
| Rotor | No windings, no PM | DC winding or PM |
| Excitation | From stator (reluctance only) | DC supply to rotor |
| Power Factor | Lagging (can't lead) | Controllable (lead/lag/unity) |
| Torque | Reluctance torque only | Reluctance + alignment torque |
| Construction | Simple, robust | Complex (slip rings/brushes) |
| Efficiency | Slightly lower | Higher |

---

## 🧠 CONCEPT SIMPLIFICATION — SynRM

Think of the rotor like a **magnetic bridge**:
- Imagine a bridge with lanes in one direction (d-axis) that magnets can easily cross.
- In the other direction (q-axis), there are walls (flux barriers) blocking the magnet's path.
- The rotating stator field is like a person always trying to cross the bridge the easy way.
- This constant "trying to align" is the torque!

The more barriers you build (the more anisotropic the rotor), the stronger the bridge preference, and the more torque you get.

---

## ⚠️ EXAM TIPS — SynRM

- Always mention: **"no rotor windings, no permanent magnets"**
- Always write the torque equation with (Xd - Xq) — this is the key term
- For construction: mention all 3 rotor types (conventional, TLA, ALA) with differences
- Common mistake: saying SynRM can operate at leading power factor — **WRONG!** It always operates at lagging PF
- Mention that SynRM runs only at **synchronous speed** (unlike SRM)
- Difference between SRM and SynRM: SRM = switched DC, SynRM = 3-phase AC

---

## 🧾 MEMORY SHORTCUTS — SynRM

- **3 rotor types: CAT** → **C**onventional, **A**xially laminated, **T**ransversally laminated
- **Torque = 3V²(Xd-Xq)/(2ωsXdXq)** — remember: "difference divided by product"
- **Max torque at δ = 45°**
- **SynRM always lagging PF** — needs reactive current (like an induction motor stator)
- **ALA = better performance, worse mechanical strength**
- **TLA = weaker rotor, better for low speed**

---

## 🔢 NUMERICAL EXAMPLE — SynRM

**Q:** A 3-phase, 4-pole SynRM has Xd = 5Ω, Xq = 1Ω, supply voltage = 230V (phase). Speed = 1500 rpm. Calculate maximum reluctance torque.

**Solution:**
```
Vt = 230 V (phase)
ωs = 2π × 1500/60 = 50π = 157 rad/s

T = 3Vt²(Xd - Xq) / (2ωs × Xd × Xq)
  = 3 × 230² × (5-1) / (2 × 157 × 5 × 1)
  = 3 × 52900 × 4 / (1570)
  = 634800 / 1570
  = 404.3 N·m
```

---

## 🔥 EXPECTED 10-MARK QUESTIONS — SynRM

1. Explain the construction and working principle of Synchronous Reluctance Motor. Compare TLA and ALA rotor types.
2. Derive the torque equation of SynRM. What is the condition for maximum torque?
3. Draw and explain the phasor diagram of SynRM. Why does it operate at lagging power factor?
4. Compare SRM and SynRM. What are the advantages of SynRM over conventional synchronous motor?

---
---

# ════════════════════════════════════════
# 📌 TOPIC 3: STEPPER MOTOR
# ════════════════════════════════════════

---

## 📖 10-MARK ANSWER: Stepper Motor — Classification & Working

### Definition
> A Stepper Motor is an **electromagnetic actuator** that converts digital input pulses into discrete **mechanical angular displacement**. The shaft rotates by a specific step angle for each input electrical pulse. It can convert digital input to analog output.

**Typical step angles:** 0.9°, 1.8°, 2°, 3.6°, 5°, 7.5°, 15°, 30°

---

### Types of Stepper Motors

```
STEPPER MOTOR
│
├── 1. Variable Reluctance (VR) Stepper Motor
│       ├── Single Stack
│       └── Multi-Stack
│
├── 2. Permanent Magnet (PM) Stepper Motor
│
└── 3. Hybrid Stepper Motor (PM + VR)
```

---

### 1. Variable Reluctance (VR) Stepper Motor

**Construction:**
- Stator: Salient poles with wound coils (3 or 4 phases)
- Rotor: Soft iron with salient teeth (NO winding, NO magnet)
- Number of rotor teeth ≠ stator poles

**Working:**
- Stator phases are excited by DC sequence
- Resultant air-gap field is set up
- Rotor aligns along the field axis (minimum reluctance position)
- When excitation is transferred to next phase → rotor moves by one step

**Step angle formula:**
```
β = 360° / (q × Nr)
```
where q = phases, Nr = rotor teeth

**Example (from your notes):** 3-phase, 14 rotor teeth
- β = 360° / (3 × 14) = 8.57°
- Steps per revolution = 360/8.57 = 42

**For 4-phase motor:**
- β = 360° / (4 × Nr)

---

### Single Stack vs Multi-Stack VR Stepper Motor

**Single Stack:** One set of stator and rotor laminations
**Multi-Stack (from your notes):** 
- Rotor is divided along axial length into **magnetically isolated sections (stacks)**
- Each stack has its own stator winding excited separately
- Stator and rotor teeth are eliminated to reduce eddy current losses
- Each stack is **offset** by (1/number of stacks) of rotor tooth pitch

> **Diagram for multi-stack:** Draw 3 stacks (Stack 1, Stack 2, Stack 3) side by side. Each stack has its own stator and rotor section. Show axial arrangement. The rotor teeth in each stack are slightly offset from each other.

---

### 2. Permanent Magnet (PM) Stepper Motor

**Construction:**
- Stator: Salient poles with windings (phases A, A', B, B')
- Rotor: **Permanent magnet** with N and S poles (cylindrical)
- Even when no current: rotor stays in position (**detent torque**)

**Working:**
- Coils A & A' excited → rotor at 0° position
- Coils B & B' excited → rotor moves 90° (direction depends on current polarity)

**Key Property:** Produces **detent torque** (holds position even without energization) — advantage over VR type.

> **Diagram:** Draw circular stator with 4 poles (A, A', B, B'). Draw cylindrical PM rotor with N and S poles inside. Show stator coil arrangements.

---

### 3. Hybrid Stepper Motor (Most Common in Industry)

**Construction:**
- Two identical soft-iron armatures (stacks) with teeth, mounted on same shaft
- A **permanent magnet** is sandwiched between the two armatures
- PM creates an axial magnetic field → N poles on armature 1, S poles on armature 2
- Stator coils A1 & A2 connected in series; B1 & B2 connected in series
- **Salient poles of the two armatures are offset** from each other

**Working:**
- When A1 & A2 excited: rotor at 0° position
- When B1 & B2 excited: rotor moves by step angle (18° for a 20-pole PM)

**Key Properties:**
- High step resolution (small step angles — e.g., 1.8°)
- Has both reluctance torque (variable reluctance part) AND detent torque (PM part)
- Rotor holds position even when coils are not excited (due to PM)
- Initial rotor position is 0° when A1 & A2 are excited; moves 18° when B1 & B2 excited

> **Diagram:** Draw axial cross-section showing two stacks with PM between them. Show N poles on stack 1, S poles on stack 2. Show stator coils A1, A2, B1, B2.

---

### Step Angle Formula (Multi-Stack)
```
β = 360° / (Number of stacks × Nr)
```

**For Hybrid:**
```
β = 360° / (2 × P × q)
```
where P = pole pairs of PM, q = phases

---

## 📖 10-MARK ANSWER: Dynamic Characteristics of Stepper Motor

### 1. Effect of Rotor Inertia

**When a stepper motor coil is excited:**
- Rotor rapidly accelerates and reaches the center line of the next stator pole
- Depending on current polarity, it moves CW or CCW
- **Rotor should come to standstill** before the next pair of coils are excited
- However, at certain speeds, rotor overshoots the center line of the next pole → **oscillation**

**Effect of Inertia:**
- Rotor mounting a **flywheel** increases inertia
- Both time period and amplitude of oscillation increase with inertia
- Both mechanical load and inertia increase stepping time
- For fast stepping response: **rotor inertia should be minimized**
- Time to move from one position to next can be reduced by **increasing current**

---

### 2. Start-Stop Stepping Rate

**Definition:** Maximum stepping rate at which the motor can start and stop without losing steps.

**If pulse rate is too fast:**
- Rotor cannot accurately follow the pulses
- Steps are **lost** (rotor misses positions)

**For synchronism:** Motor should reach steady state before advancing to next step.

**Maximum start-stop rate depends on:** Load torque and inertia (higher = lower max rate)

---

### 3. Pull-In Torque Characteristics

> Refers to the range of frictional load torque at which the motor can **start and stop without losing steps** for various pulse train frequencies.

- At low frequency: higher pull-in torque available
- At high frequency: pull-in torque decreases
- The motor can carry greater load torque at lower stepping rates

---

### 4. Pull-Out Torque Characteristics (Slewing Characteristics)

> Also called **slewing characteristics** — the maximum torque available after the motor is started in self-starting range and pulse frequency is gradually increased.

**Slew Speed:** When motor runs at uniform speed without starting/stopping at every millisecond.

**Diagram (T vs Steps/sec from your notes):**
```
        Pull-Out Torque Char.
Torque |\ (slewing)
       | \
       |  \
       |   \    ← Pull-In Torque Char. (inner curve)
       |    \
       |_____\________
            400 500   Speed (steps/sec)
```

**Key Points from your notes:**
- Motor runs without load torque (Inertia absent) → can carry greater load at slewing
- If stepper motor runs without load at 2N·m max → can drive load at 500 steps/sec
- If motor drives load at higher inertia → permissible start-stop rate goes to 400 steps/sec
- Motor can be made to **slew** and run at uniform speed without starting/stopping at every ms

---

### 5. Current Waveform in Phase Winding (Dynamic Effect)

**Phase winding has Resistance Rw and Inductance Lw:**

```
i(t) = (E/Rw) × [1 - e^(-t/τw)]
```
where τw = Lw/Rw = time constant of phase winding

**Problem:** When switch is turned ON, current doesn't immediately rise to final value.
- Transient current reaches max after **3 time constants**
- Torque developed by stepper is **initially low** (current hasn't risen yet)
- When switch is turned OFF: current circulates through diode (doesn't drop immediately)

**Average time period:** tp + 6τ (from your notes)

**Minimum pulse width = 6τ** (to allow current to reach rated value)

---

## 📖 10-MARK ANSWER: Extra Resistance Method & Converter Circuit

### Problem with Standard RL Circuit
- The time constant τ = L/R is **large** → current rises **slowly**
- At high stepping rates, current doesn't reach rated value before next step → torque loss

### Solution: Extra Resistance Method

**Method:** Add an extra resistance (Re) in series with phase winding

```
New time constant τ' = L / (R + Re) << L/R
```

**Effect:**
- Current rises **faster** (smaller τ')
- Motor can operate at **higher stepping rates**
- To maintain same final current: supply voltage must be increased (E' = E + E×Re/R)

**Diagram:** Draw circuit: DC supply → Extra resistance Re → Switch → Phase winding (R+jωL) → Diode D → back to supply. Show flyback diode for current freewheeling.

### Disadvantages of Extra Resistance
1. **Power loss in Re** → lower efficiency (P = i²Re wasted as heat)
2. **Voltage rating of supply must increase** (to maintain same current)
3. Extra heat generated → thermal management needed
4. Extra component cost and size

### Better Solution: Voltage Source Drive (Bifilar Winding) or PWM control

---

### Converter Circuit for 3-Phase Stepper Motor (from your notes)

**Single Phase Circuit:**
- One switch (transistor) + one diode (freewheeling) + phase winding (20mH) + DC source (10V)

**3-Phase Circuit:**
- 3 identical single-phase circuits connected in parallel
- Each phase has: switch, freewheeling diode, phase winding
- Switches S1, S2, S3 control phases A, B, C respectively

> **Diagram:** Draw three parallel branches, each branch has: +Vs → Switch (Transistor) → top of phase winding → junction with diode cathode. Bottom of winding → -Vs. Freewheeling diode from -Vs to top junction (diode pointing up).

---

## 🧠 CONCEPT SIMPLIFICATION — Stepper Motor

Think of stepper motor like a **spinning clock hand that moves in fixed jumps**:
- Instead of smooth rotation, it moves exactly 1.8° (or whatever step angle) per click
- Each "click" is one electrical pulse to the stator
- The PM version is like a compass needle being pulled by a rotating magnet
- The VR type is like a gear tooth being pulled by an electromagnet
- Hybrid = best of both (compass + gear)

The dynamic characteristics are like a child jumping from stepping stone to stepping stone — if they jump too fast, they fall in the water (lose steps).

---

## ⚠️ EXAM TIPS — Stepper Motor

- **Classification:** 3 types (VR, PM, Hybrid) — always mention all three
- **Step angle formula:** β = 360°/(q × Nr) — write it for every numerical
- **Pull-in vs Pull-out:** Pull-in = start/stop; Pull-out = slewing (running) — many students confuse these
- **Extra resistance disadvantage:** Power loss = i²Re — write this formula
- **Dynamic characteristics:** Mention rotor inertia effect + start-stop rate + slewing
- Common mistake: forgetting that multi-stack motor has offset rotor teeth

---

## 🧾 MEMORY SHORTCUTS — Stepper Motor

- **3 types: VPH** → **V**R, **P**M, **H**ybrid
- **Hybrid = PM + VR** combined → "best of both worlds"
- **Step angle = 360 / (q × Nr)**
- **Pull-IN = start-stop** | **Pull-OUT = slewing** (remember: you pull-in to start, pull-out to run)
- **Extra R = faster current rise BUT power loss**
- **Multi-stack = magnetically isolated + offset teeth**
- **Detent torque = PM stepper holds position without current**

---

## 🔢 SOLVED NUMERICAL PROBLEMS — Stepper Motor

### Problem 1 (From your notes, Page 11)
**Q:** A 3-phase VR stepper motor has 12 stator poles and 8 rotor poles (poles = teeth). Motor driven by 900 pulses/sec. Calculate: step angle, steps per revolution, time required to rotate 90° and 270°.

**Solution:**
```
Step angle β = 360° / (q × Nr) = 360° / (3 × 8) = 15°

Steps per revolution = 360° / 15° = 24 steps

f = 900 pulses/sec
T = 1/f = 1.111 × 10⁻³ sec per step

For 90°:
Steps needed = 90/15 = 6 steps
Time = 6/900 = 6.67 × 10⁻³ sec = 6.67 ms

For 270°:
Steps needed = 270/15 = 18 steps
Time = 18/900 = 0.02 sec = 20 ms
```

---

### Problem 2 (From your notes, Page 11)
**Q:** Hybrid stepper motor with 50 rotor poles and 4 stator phases. Calculate step angle, steps/revolution, speed if pulse frequency = 2000 pulses/sec.

**Solution:**
```
Step angle β = 360° / (Nr × q) = 360° / (50 × 4) = 1.8°

Steps per revolution = 360° / 1.8° = 200 steps

Speed = pulse frequency / steps per revolution
      = 2000 / 200 = 10 rps = 10 × 60 = 600 rpm
```

---

### Problem 3 (From your notes, Pages 12-13)
**Q:** Stepper motor with step angle 25°, motor controller transfers 1500 pulses, pulse rate = 500 pulses/sec. Calculate: (i) Angular displacement (ii) No. of revolutions (iii) Time taken.

**Solution:**
```
β = 25°, pulses = 1500, pulse rate = 500 pulses/sec

(i) Angular displacement:
θ_total = β × No. of pulses = 25° × 1500 = 37,500° = 37,500°

(ii) No. of revolutions:
Rev = Angular displacement / 360° = 37500/360 = 104.17 revolutions

(iii) Time taken:
t = Pulses / Pulse rate = 1500/500 = 3 sec
```

---

### Problem 4 (From your notes — time to rotate 90°, Problem 1 continued)
**Q:** From Problem 1 above (900 pulses/sec, step angle 15°): Time to rotate 90°?

```
Steps for 90° = 90/15 = 6 steps
f = 900 pulses/sec
t = 6/900 = 0.00667 sec = 6.67 ms ✓
```

---

### Problem 5 — Extra Resistance (from your notes)
**Q:** Stepper motor with phase winding: R = 1Ω, L = 20mH, E = 10V. Calculate: minimum pulse width, steps/second, and when R = 10Ω, new minimum pulse width.

**Solution:**
```
Case 1: R = 1Ω, L = 20mH, E = 10V
τ = L/R = 20×10⁻³/1 = 20 ms
Minimum pulse width = 6τ = 6 × 20ms = 120ms
Steps per second = 1/120ms ≈ 8.33 steps/sec

Case 2: R = 10Ω (extra resistance added → total R = 10Ω)
τ' = L/R' = 20×10⁻³/10 = 2ms
Minimum pulse width = 6 × 2ms = 12ms
Steps per second = 1/12ms ≈ 83.33 steps/sec

Improvement factor = 83.33/8.33 ≈ 10× (same as R ratio)
```

---

### Practice Problems

**P1:** A 4-phase VR stepper motor has 6 rotor teeth. Calculate step angle, steps/revolution. If driven at 500 steps/sec, find speed in rpm.
> Answers: β = 15°, 24 steps/rev, 312.5 rpm

**P2:** A stepper motor with step angle 1.8° is given 400 pulses at 200 pulses/sec. Find angular displacement, revolutions, and time taken.
> Answers: θ = 720°, 2 revolutions, t = 2 sec

---

## 🔥 EXPECTED 10-MARK QUESTIONS — Stepper Motor

1. Classify stepper motors. Explain the working of Variable Reluctance (VR) stepper motor with neat diagram.
2. Explain the construction and working of Hybrid Stepper Motor. How does it differ from PM and VR types?
3. Explain the dynamic characteristics of stepper motor. What is the effect of rotor inertia on stepping response?
4. Describe the converter circuit of a stepper motor. What are the disadvantages of using extra resistance in the circuit?
5. Explain Pull-in and Pull-out torque characteristics of stepper motor with T-N curves.
6. Explain multi-stack VR stepper motor with diagram. How does the offset of stacks enable smaller step angles?

---
---

# ══════════════════════════════════════════════════
# 📌 TOPIC 4: ADDITIONAL NUMERICAL REFERENCE SHEET
# ══════════════════════════════════════════════════

## ⚡ All Key Formulas at a Glance

### SRM Formulas
```
Step angle:             β = 360° / (q × Nr)
Commutation freq:       fc = Nr × N(rps) / q
Torque:                 T = ½ × i² × (dL/dθ)
dL/dθ (approx):         (Lmax - Lmin) / α_stator(rad)
```

### SynRM Formulas
```
Torque (pure SynRM):    T = 3Vt²(Xd - Xq) / (2ωs·Xd·Xq)
Max torque angle:       δ = 45°
Synchronous speed:      ωs = 2πNs/60 = 2πf/P
```

### Stepper Motor Formulas
```
Step angle:             β = 360° / (q × Nr)
Steps per revolution:   N_steps = 360 / β
Speed:                  n(rps) = f / N_steps
Angular displacement:   θ = β × (no. of pulses)
Time:                   t = pulses / pulse rate
Phase current (RL):     i(t) = (E/R)[1 - e^(-t/τ)]
Time constant:          τ = L/R
Min pulse width:        = 6τ (for current to reach ≈ 99% of final value)
Steps per second:       = 1 / (min pulse width)
```

---

## 📊 Quick Comparison: SRM vs SynRM vs Stepper

| Feature | SRM | SynRM | Stepper |
|---------|-----|-------|---------|
| Supply | Switched DC | 3-phase AC | Pulsed DC |
| Speed | Variable | Synchronous | Step-by-step |
| Rotor | Salient iron, no winding | Flux barriers, no winding | Salient/PM/both |
| Torque | dL/dθ based | Saliency based | Step-by-step |
| Control | Position-based switching | Inverter/direct | Pulse train |
| Encoder needed | Yes | Yes (for control) | No (open loop) |
| Self-starting | Yes (with converter) | No (needs converter) | Yes |
| Applications | Drives, EV | High-efficiency drives | Printers, CNC, Robotics |

---

## 🏆 MASTER REVISION CHECKLIST

### SRM — Must Know:
- [ ] Definition: doubly salient, singly excited
- [ ] Step angle formula
- [ ] Torque = ½ i² dL/dθ
- [ ] Asymmetric bridge: 3 modes (charge, freewheel, demagnetise)
- [ ] (N+1) converter concept
- [ ] C-dump converter (boost + buck)
- [ ] Low speed: hysteresis control | High speed: advance angle
- [ ] Speed-torque characteristic (constant torque + constant power regions)
- [ ] 3 advantages, 3 disadvantages, 3 applications

### SynRM — Must Know:
- [ ] No rotor winding/magnet
- [ ] TLA vs ALA rotor construction
- [ ] Torque = 3V²(Xd-Xq)/(2ωsXdXq)
- [ ] Always lagging PF
- [ ] d-axis = low reluctance, q-axis = high reluctance

### Stepper Motor — Must Know:
- [ ] 3 types: VR, PM, Hybrid
- [ ] Step angle formula
- [ ] Multi-stack: magnetically isolated + offset
- [ ] PM: detent torque | Hybrid: both PM + reluctance torque
- [ ] Dynamic: inertia effect, overshoot, start-stop rate
- [ ] Pull-in vs Pull-out torque
- [ ] Extra resistance: faster rise but power loss
- [ ] i(t) = E/R(1-e^(-t/τ)), min pulse width = 6τ

---

*Study Guide prepared based on your class notes and lecture slides — EEE, SASTRA Deemed University*
*Special Electrical Machines | Unit 1 & 2 | Exam Preparation*
