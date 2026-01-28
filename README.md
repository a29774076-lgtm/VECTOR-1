# Project: Vector-1 (Suborbital Sounding Rocket)

Vector-1 is a custom-designed model rocket engineered to achieve stable suborbital flight up to 400+ meters. The project involves custom propulsion development ("Scalar" series motors), aerodynamic stability analysis using OpenRocket, and telemetry simulation.

## Technical Specifications

### Physical Dimensions
| Parameter | Value | Unit |
| :--- | :--- | :--- |
| Length | 68.5 | cm |
| Max Diameter | 50 | mm |
| Airframe Material | PVC / Reinforced Cardboard | - |
| Lift-off Mass (GLOW) | 212 | g |
| Empty Mass | 142 | g |
| Static Margin (Stability) | 1.79 | cal |

### Propulsion System (Custom)
- Engine Model: Scalar-3 (Experimental)
- Type: Solid Propellant Motor
- Class: E (Mid-Power)
- Dimensions: 24mm x 140mm
- Total Impulse (Est.): ~35 Ns
- Burn Time: ~1.4 s
- Propellant: Sucrose/Sorbitol + KNO3 (KNSB)

### Flight Simulation Data
Simulated using OpenRocket (Launch Site: Fergana, 600m ASL)

- Apogee (Max Altitude): 420 m (AGL)
- Max Velocity: 132 m/s (Mach 0.39)
- Max Acceleration: 229 m/s² (23.3G)
- Recovery Deployment: Apogee Event

## Engineering Challenges & Solutions

1. Stability Optimization: Initial designs showed low stability (<1.0 cal). Added 15g nose weight to shift Center of Gravity (CG) forward, achieving a safe margin of 1.79 cal.
2. Motor Scaling: Scaled the propulsion system from D-class (Scalar-2) to E-class (Scalar-3) by extending the grain length to 140mm and increasing nozzle throat area by factor of 1.4x to maintain safe chamber pressure.
3. Deployment Logic: Corrected "Zipper effect" risk by adjusting ejection delay from 0s to Apogee Detection (simulated 5-6s delay).

---
Developed by Ghosty
