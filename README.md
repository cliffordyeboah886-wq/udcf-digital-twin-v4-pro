# UDCF Digital Twin v4.2.1 PRO

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25883964.svg)](https://doi.org/10.5281/zenodo.25883964)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0000--9001--2643-brightgreen)](https://orcid.org/0009-0000-9001-2643)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

<!-- After publishing v4.2.1 on Zenodo, replace the DOI above with the new DOI (or the concept DOI). -->

A single-file browser calculator and illustrative animation for the Unified Dimensionless Cutting Framework (UDCF). It is the most detailed of the three UDCF tools: besides the validated separation index it offers an **optional impedance refinement Φ**, which is a proposal and is **not part of the validation** in the manuscript *"Unified Dimensionless Cutting Framework: A Reduced-Order Energy Criterion for Dynamic Material Separation and Real-Time Control"* (under submission).

This is a calculator with an illustrative animation. It is not a finite-element or dynamic simulation.

## The model

With Φ off (the default), the tool evaluates the criterion of the manuscript:

$$A = L_e \cdot d, \qquad \Pi_E = \frac{m v^2}{2\,d\,\tau_{ult}\,A}, \qquad \eta = k_Y\,\Pi_E, \qquad v_{nec} = \sqrt{\frac{2 d \tau_{ult} A}{m}}, \qquad v_{crit} = \frac{v_{nec}}{\sqrt{k_Y}}$$

The tool also gives the speed at which η = 1.20, the set-point used in the control illustration of the manuscript (Fig. 7): v = v_nec · √(1.20 / k_Y).

With the refinement switched on, the work scale is multiplied by an impedance factor Φ, so that η = k_Y · m v² / (2 d τ_ult A Φ). The form used for Φ, Φ = exp[tan(θ_w/2) + μ], with wedge angle θ_w and friction coefficient μ, is a proposal. It has not been tested against measurements. A value of Φ can also be entered by hand.

## Inputs and presets

- Mass, speed, thickness d and contact length L_e (mm or m), ultimate shear strength τ_ult (Pa) and k_Y (slider and number box).
- Presets from the manuscript: six materials (τ_ult and the chosen k_Y) and the seven measured scenarios of Table 2. The tool opens on scenario A2 (η = 1.16).
- Manual override of A (replaces L_e · d) and of Φ.

## Outputs

η, Π_E, v_nec, v_crit, the speed for η = 1.20, the kinetic energy, the work scale W_s, and a graded status:

- **Π_E < 1:** severance is impossible whatever k_Y.
- **η < 1:** no severance predicted.
- **1 ≤ η < 1.16:** inside the input-noise margin.
- **η ≥ 1.16:** severance predicted.

A table of the SI values used and a CSV export are included.

## How to read the result

- η ≥ 1 is necessary, not sufficient, for severance.
- k_Y is bracketed, not calibrated (dermis 0.0653 ≤ k_Y < 0.340; polymer, oak and pine have upper bounds only; the values for steel and aluminium alloy are assumed).
- The 1.16 margin covers input noise only, with k_Y and τ_ult taken as exact.
- Φ is a proposed refinement. Results with Φ on must not be compared with the validation tables.

## Running the tool

Open `UDCF_DIGITAL_TWIN_v4.2.1_PRO.html` in a current web browser. The first time, an internet connection is needed to load Tailwind CSS 3.4.16, Chart.js 4.4.7, Lucide 0.469.0, MathJax 3.2.2 and the Inter and JetBrains Mono fonts from public content-delivery networks; the versions are pinned. The calculation runs locally and no data are sent anywhere.

## Checking the tool

Version 4.2 was tested in a simulated browser. With Φ off, the seven measured scenarios of Table 2 reproduce the tabulated η to four decimal places.

## Changes from v4.2

- The status badge no longer upper-cases symbols (version 4.2 showed "H" for η), and the unit labels (kg, m/s, m, m²) keep their case.

## Changes from v4.1

- The tool now opens with Φ = 1. Version 4.1 applied Φ = 1.457 (wedge 20°, μ = 0.2) by default, so its η did not agree with the manuscript. Φ is now an option that must be switched on.
- The defaults are scenario A2 of the manuscript. Version 4.1 opened with 1.5 kg at 4.6 m/s on oak, with k_Y = 0.95, and its Reset button set a different speed (2.5 m/s).
- The k_Y of 0.95 is replaced by material presets with the brackets of the manuscript. k_Y is described as the Systemic Energy Recovery Factor (at most 1), not as "perfect elastic recovery".
- Π_E, v_nec and the η = 1.20 speed are added, and the status is graded. The wording "STABLE: SEVERANCE" and "CRITICAL: FAILURE" is removed.
- The unpinned libraries and the third-party `polyfill.io` script are removed (that domain has been used to serve malicious code).
- Maths symbols in the labels are no longer upper-cased.

## Related software

- UDCF Profiler: https://doi.org/10.5281/zenodo.25172645
- UDCF IPCR Digital Twin: https://doi.org/10.5281/zenodo.24947743

## Citation

Please cite the software record on Zenodo and, once published, the manuscript. See `CITATION.cff`.

## Licence

MIT Licence for the code.

## Author

Clifford Yeboah, The Yeboah Institute, c/o Senior High Technical School for the Deaf, P.O. Box 27, Mampong-Akuapem, Eastern Region, Ghana. ORCID: 0009-0000-9001-2643.
