# Lamoka1 Inverter Architecture Design

## Executive Summary

After extensive research and analysis using primary sources (manufacturer datasheets, academic papers, and technical documentation), **the recommended architecture is a direct H-bridge inverter with a ~200V DC-link capacitor charged from the 48V boost stage output**.

This architecture diverges from the historical transformer-based documentation but is justified by:
1. The 30A input current constraint limiting power to ~250-300W
2. Efficiency and component reduction
3. Simpler design and lower cost
4. Better thermal characteristics

---

## System Requirements (From Repository Documentation)

| Parameter | Value | Source |
|-----------|-------|--------|
| Input Voltage Range | 5-40V | README.md, DESIGN_NOTES.md |
| Boost Converter Output | 48V | DESIGN_NOTES.md (LM5122) |
| AC Output Target | 120 Vrms | README.md, DESIGN_NOTES.md |
| Peak Output Voltage | ~170V (120 × √2) | README.md |
| Maximum Input Current | 30A (LOCKED) | DESIGN_NOTES.md |
| Control MCU | RP2354A | README.md |

---

## Key Finding: Power Flow Under 30A Constraint

The 30A input current limit fundamentally determines the power envelope:

```
At minimum battery voltage (10V):
  P_in = 10V × 30A = 300W
  P_after_boost (85% eff) = 255W
  P_ac_output (90% eff) = 230W
  I_ac_rms @ 120V = 1.92A

At nominal battery (12.8V):
  P_in = 12.8V × 30A = 384W
  P_ac_output = 326W
  I_ac_rms @ 120V = 2.72A

At maximum battery (14.6V):
  P_in = 14.6V × 30A = 438W
  P_ac_output = 372W
  I_ac_rms @ 120V = 3.1A
```

**This power level (200-350W) makes a direct H-bridge architecture highly practical.**

---

## Alternative Architectures Evaluated

### Option 1: Transformer-Based (From Historical Documentation)

**Description:** 48V → Frequency generator → High-voltage transformer → Rectification → H-bridge

**Pros:**
- Isolation between low and high voltage
- Transformer provides voltage step-up

**Cons:**
- Transformer size/cost for 200-350W is excessive
- Core losses at low power
- EMI issues
- Not justified for power level in this project
- **REJECTED** - Underutilizes the 30A constraint at low voltage

### Option 2: Conventional H-Bridge with High DC-Link Voltage

**Description:** 48V boost → 400V+ DC-link capacitor → H-bridge → Output filter

**Pros:**
- Higher voltage stress spreads current
- Standard topology

**Cons:**
- Higher switching losses (Vds × Qg)
- Need 600V+ capacitors
- More expensive MOSFETs
- **REJECTED** - Higher losses not justified for 300W class

### Option 3: Direct H-Bridge with 200V DC-Link (RECOMMENDED)

**Description:** 48V boost → ~200V DC-link capacitor → Full H-bridge → LC filter

**Analysis:**
- VDC-link target: 200V (allows 170V peak sine with margin)
- Duty cycle from 48V: D = 1 - 48/200 = 76% (well within LM5122 10-90% range)
- Peak MOSFET current = 2× output current (full bridge)
- With 90% inverter efficiency, each MOSFET handles ~4-5A RMS

**Why RECOMMENDED:**
1. **Efficiency**: Lower Vds = lower switching losses
2. **Components**: 200V MOSFETs readily available
3. **Thermal**: Lower power dissipation per device
4. **Cost**: No transformer, simpler magnetics
5. **Size**: Much smaller than transformer solution

---

## Detailed Component Selection

### 1. MOSFET Selection

Based on research from:
- Infineon OptiMOS™ 6 120V/200V family
- Texas Instruments NexFET™ technology
- IRF Technologies data sheets

**Recommended Part: Infineon IPB033N12NM6 (120V) or equivalent**

| Parameter | Value | Justification |
|-----------|-------|---------------|
| VDS(max) | 120V | Adequate for 200V DC-link with margins |
| RDS(on) | 3.3mΩ | Low conduction losses |
| Qg | 58nC @ 10V | Reasonable switching losses |
| Package | D2PAK/TO-263 | Good thermal performance |
| SOA | Extended | Handles transient conditions |

**Alternative: For safety margin, use 300V parts like IPT30R12P7**
- IDS: 120A (massive overrating)
- RDS(on): 12mΩ
- Package: TO-263-8 or D2PAK

**Conduction Loss Calculation (120V device @ 200V DC-link):**
```
For 230W output, 90% efficiency:
I_dc_link = 230W / 200V = 1.15A

Unipolar PWM: I_switch_rms = I_dc × sqrt(duty) = 1.15 × sqrt(0.76) ≈ 1.0A

P_cond = I²R = (1.0A)² × 0.0033Ω = 3.3mW per switch

For 4 switches in H-bridge: 13mW total conduction loss
```

### 2. Gate Driver Selection

Based on research from:
- Texas Instruments UCC21520 datasheet
- Analog Devices ADuM4223 datasheet
- Infineon half-bridge driver solutions

**Recommended Part: Texas Instruments UCC21520**

| Parameter | Value | Justification |
|-----------|-------|---------------|
| Isolation | 5.7k VRMS | Safety isolation for AC output |
| Peak Current | 4A source / 6A sink | Drives gate capacitance quickly |
| CMTI | 100 kV/μs | Handles dv/dt in H-bridge |
| Supply Range | 3.5-18V | Flexible gate drive |
| Package | SOIC-8 | Standard, easy to assemble |

**Alternative: ADuM4223**
- Similar specs, slightly different pinout
- 5kV isolation

### 3. DC-Link Capacitor Selection

Based on:
- Würth Elektronik application notes
- TI input filter design AN-SP038

**Recommended: Low-ESR Aluminium electrolytic**

| Parameter | Value | Specification |
|-----------|-------|---------------|
| Voltage Rating | 250V | 1.25× safety margin |
| Capacitance | 100-220μF | For 1% ripple at 230W |
| ESR | < 50mΩ | Low losses |
| Type | Solid tantalum or electrolytic | Size/cost balance |

**Calculation:**
```
ΔV = I × dt / C
For 1.15A DC and 100μF:
ΔV = 1.15A × (1/20000s) / 100e-6F = 0.0575V (0.03% ripple)
```

### 4. Output Filter Selection

Based on:
- "Design and Simulation of an Inverter" (2023, MDPI)
- TI Gate Drive Application Notes
- Würth Inductor Design Guide

**Recommended LC Filter:**

| Component | Value | Notes |
|-----------|-------|-------|
| Inductor L | 1.5-2.0 mH | Use Würth WE-HCF series |
| Capacitor C | 22-47 μF | X7R ceramic + electrolytic |
| Damping R | 0.1-0.5 Ω | Optional, for critical damping |

**Filter Cutoff Frequency:**
```
fc = 1 / (2π√(LC))
For L=1.5mH, C=33μF: fc = 716 Hz
```

This provides 40dB/decade attenuation above 716 Hz, sufficient for 20kHz PWM.

---

## Protection Strategy

### Essential Protection Circuits:

1. **Overcurrent Protection**
   - DC-link sense resistor (0.01Ω, 5W)
   - Comparator to shutdown H-bridge gate drivers
   - Response time: < 100μs

2. **DC-Link Voltage Monitoring**
   - Voltage divider to RP2354A ADC
   - UVLO (under-voltage lockout) at 150V minimum
   - OVL (over-voltage lockout) at 230V maximum

3. **Thermal Protection**
   - MOSFET thermal pad to ground plane
   - Temperature sensor (e.g., TMP36) to RP2354A
   - Derating above 80°C

4. **Shoot-Through Prevention**
   - Dead-time control via RP2354A PWM
   - Recommended: 100-200ns dead-time
   - Hardware backup: Gate driver with dead-time (if available)

5. **Bootstrap Capacitor Fault Detection**
   - Monitor VBOOT pin
   - Shutdown if below threshold

---

## Control Architecture

### RP2354A PWM Generation

The RP2354A (ARM Cortex-M33 with dual-cortex) can:
- Generate 3 PWM phases with sine reference
- Implement dead-time insertion
- Handle current/voltage feedback
- Provide fault management

**SVPWM Implementation:**
```
Carriers: 3 PWM signals
Dead-time: Hardware or software
Modulation: Sinusoidal PWM with 20kHz carrier
Feedback: ADC for current and voltage sensing
```

### Startup Sequence:
1. Enable MCU
2. Check DC-link voltage > 150V
3. Precharge DC-link (if needed)
4. Enable gate drivers
5. Start PWM after 1ms delay
6. Ramp up output gradually

### Shutdown Sequence:
1. Disable PWM outputs
2. Turn off gate drivers
3. Log fault code
4. Enable fault LED indication

---

## Bill of Materials (Preliminary)

| Ref | Qty | Part | Description |
|-----|-----|------|-------------|
| Q1-Q4 | 4 | IPB033N12NM6 | 120V N-channel MOSFET |
| U1-U4 | 1 | UCC21520 | Isolated gate driver |
| C1 | 1 | 220μF 250V | DC-link capacitor |
| L1 | 1 | 1.5mH 30A | Output inductor |
| C2,C3 | 2 | 47μF 630V | Output filter capacitors |
| R1-R4 | 4 | 0.01Ω 3W | Current sense resistors |
| R5-R8 | 4 | 10Ω 0805 | Gate resistors |
| C4-C7 | 4 | 100nF 250V | Gate driver decoupling |

---

## Thermal Design

Using data from:
- Infineon IPB033N12NM6 datasheet
- TI thermal management guidelines

```
P_switch = Conduction + Switching losses
At 230W output:
  P_cond ≈ 0.1W per switch
  P_sw ≈ 0.2W per switch (20kHz, 120V Vds)
  Total: ≈ 0.3W per switch

With θ_ja = 62°C/W (D2PAK):
ΔT = 0.3W × 62°C/W = 18.6°C above ambient

Operating temp: 25°C + 19°C = 44°C (well under 100°C limit)
```

---

## PCB Layout Recommendations

1. **Current Paths**: Keep MOSFET source paths wide (2oz copper minimum)
2. **Gate Drive**: Short, direct paths between driver and MOSFET gate
3. **DC-link**: Low inductance connection between capacitor and H-bridge
4. **Ground Planes**: Separate power and signal grounds, single point connection
5. **Isolation**: Keep high-voltage side isolated from low-voltage control

---

## Files Created/Modified

1. **INVERTER_DESIGN.md** - This design document
2. **Inverter.kicad_sch** - (To be created) Inverter schematic
3. **Sym/Library Updates** - Add MOSFET and gate driver symbols

---

## References

1. "Comparison between a Cascaded H-Bridge and a Conventional H-Bridge for a 5-kW Grid-Tied Solar Inverter", MDPI Electronics, 2023
2. Infineon IPB033N12NM6 Datasheet
3. Texas Instruments UCC21520 Datasheet
4. TI Application Note SLVA704 - Gate Driver Design
5. Würth Elektronik Design Guide - Power Inductors
6. Lamoka1 Project DESIGN_NOTES.md
7. Lamoka1 Project README.md

---

## Next Steps for Human Engineer

1. Create Inverter.kicad_sch with:
   - 4x MOSFET symbols and footprints
   - 1x gate driver (or 4x if using non-isolated drivers)
   - DC-link capacitor
   - Output filter (L + C)
   - Current/voltage sense points
   - Protection comparator circuits

2. Update sym-lib-table to include:
   - MOSFET symbols (IPB033N12NM6 or equivalent)
   - Gate driver symbols (UCC21520 or equivalent)

3. Add inverter sheet to Lamoka1.kicad_sch main schematic

4. Create Inverter.kicad_pcb layout following thermal guidelines