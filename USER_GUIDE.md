# UDCF Digital Twin v4.2.1 PRO: User Guide

## 1. Start

Open the HTML file in a web browser (internet needed on first use). The tool opens on scenario A2 of the manuscript (0.5 kg at 3.5 m/s, dermis, d = 2 mm, L_e = 20 mm), where η = 1.16. Use **Reset** to return to it.

## 2. Inputs

- **Measured scenario (Table 2)** and **Material:** fill the inputs from the manuscript. You may edit any value afterwards.
- **Systemic Energy Recovery Factor (k_Y):** the fraction of the available energy that reaches the shear plane, at most 1. Use the slider to explore and the number box for exact values (for example 0.076). k_Y is bracketed by the measurements, not calibrated; the note under the material list gives the bracket.
- **Mass** (kg) and **speed** (m/s) of the tool at impact.
- **Thickness d** and **contact length L_e:** choose mm or m. The shear-plane cross-section is A = L_e · d.
- **Shear strength τ_ult:** in pascals (oak 1.2e7, dermis 2.5e6, mild steel 3e8).
- **Impedance refinement Φ:** off by default (Φ = 1, the validated criterion). When switched on, the wedge-angle and friction sliders set Φ = exp[tan(θ_w/2) + μ]. This is a proposal that has not been tested against measurements.
- **Manual overrides:** a value of A or Φ that you enter replaces the calculated one.

## 3. Reading the results

- **Separation index η:** η = k_Y · Π_E. η ≥ 1 is necessary, not sufficient, for severance.
- **Π_E:** kinetic energy divided by the work scale. If Π_E < 1, severance is impossible whatever k_Y.
- **v_nec:** the speed at which Π_E = 1. **v_crit:** the speed at which η = 1. **Speed for η = 1.20:** the set-point of the control illustration in the manuscript.
- **Status:** Π_E < 1 (impossible); η < 1 (no severance predicted); 1 ≤ η < 1.16 (inside the input-noise margin); η ≥ 1.16 (severance predicted). The 1.16 margin covers input noise only.
- **SI Vector Analysis:** three normalised bars (kinetic, geometric, systemic) for orientation only.
- **Input Vector Visualisation Matrix:** the values the calculation uses after unit conversion.

## 4. Run Simulation

The animation shows the model's prediction. It is not a measurement. Severance is drawn when η ≥ 1.16. Between 1 and 1.16 the tool stalls and says the result is inside the noise margin.

## 5. Export

**Export Data** writes a CSV with the inputs, Φ, Π_E, η, v_nec, v_crit, the η = 1.20 speed, the work scale and a time stamp.
