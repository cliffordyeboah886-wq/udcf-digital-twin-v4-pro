# UDCF Digital Twin v4.1 PRO

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24885545.svg)](https://doi.org/10.5281/zenodo.24885545)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

High-Fidelity Cyber-Physical Simulation for Instrumented Pendulum Cutting. 
Developed by Clifford Yeboah (The Yeboah Institute).

## Overview
The **Unified Dimensionless Cutting Framework (UDCF)** Digital Twin v4.1 PRO is a high-precision physics simulation environment designed for the rigorous analysis of target material severance. This version introduces high-granularity systemic controls and shifts the geometric focus to the **Shear-Plane Cross-Section ($A$)**, allowing for more accurate modeling of macroscopic material failure.

## Key Features
- **Dual-Control Precision Inputs:** Synchronized slider and numeric entry for the Recovery Factor ($k_Y$), supporting values from 0.000 to 1.000 with 0.001 precision.
- **Shear-Plane Geometry:** Updated area calculation logic ($A = L_e \cdot d$) to reflect actual shear-plane propagation.
- **Multi-Unit Support:** Integrated unit selectors (dropdowns) for Thickness ($d$) and Contact Length ($L_e$), allowing seamless toggling between millimeters (mm) and meters (m).
- **Zero-Safety Physics Logic:** Advanced handling of zero-recovery scenarios ($k_Y = 0$) to prevent mathematical singularities in $v_{crit}$ calculations.
- **Input Vector Visualization Matrix:** A real-time data grid displaying all active SI-converted parameters.
- **Live Physics Render Engine:** Real-time animation of material separation and energy deficits.

## The Mathematical Framework

The simulation is governed by the refined UDCF equations:

1. **Shear-Plane Area ($A$):**
$$A = L_e(m) \cdot d(m)$$

2. **Impedance Factor ($\Phi$):**
$$\Phi = \exp[\tan(\theta_w/2) + \mu]$$

3. **Separation Index ($\eta$):**
$$\eta = k_Y \left[ \frac{mv^2}{2d\tau_{ult}A\Phi} \right]$$

4. **Critical Velocity ($v_{crit}$):**
$$v_{crit} = \sqrt{ \frac{2d\tau_{ult}A\Phi}{m \cdot k_Y} }$$

*Note: If systemic recovery is absent (k_Y = 0), the critical velocity (v_crit) is mathematically identified as infinite.*

## Installation
No installation is required. Open `index.html` in any modern web browser.

## Author
**Clifford Yeboah**  
*The Yeboah Institute Research Ghana, 2026*
