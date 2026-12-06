# UDCF v4.1 PRO: User Guide & Manual

## 1. Systemic & Kinematic Setup

Configure the systemic environment using the top-left panel:

*   **Recovery Factor ($k_Y$):** This represents the efficiency of energy transfer. 
    *   **Slider:** Use for rapid qualitative exploration.
    *   **Numeric Input:** Type exact values (e.g., `0.340`) for quantitative research.
    *   **Range:** 0.000 (Total energy loss) to 1.000 (Perfect elastic recovery).
*   **Kinematics:** Input the **Mass** (kg) and **Velocity** (m/s) of the tool.

## 2. Tool & Edge Geometry

Define the physical characteristics of the cutting interface:

*   **Thickness ($d$) & Contact Length ($L_e$):** Use the **dropdown menus** to select **mm** or **m**. The system automatically converts these to SI units for the calculation of the **Shear-Plane Cross-Section ($A$)**.
*   **Wedge Angle ($\theta_w$):** Adjust the slider to define the tool's sharpness profile.
*   **Friction ($\mu$):** Define the coefficient of friction between the tool and target.
*   **Manual Overrides:** If you have pre-calculated values for **Impedance ($\Phi$)** or **Area ($A$)** from external sensors, enter them here to bypass the internal geometric engine.

## 3. Running the Simulation

1.  Click **RUN SIMULATION** in the top right.
2.  The **Live Physics Render Engine** will execute the kinematic event.
3.  **Green Overlay / Split Animation:** Successful severance achieved ($\eta \ge 1$).
4.  **Red Overlay / Tool Stalls:** Insufficient energy ($\eta < 1$).

## 4. Interpreting Results

*   **Separation Index ($\eta$):** The primary indicator of success. Values $\ge 1.0$ indicate sufficient energy to overcome the work scale of the material.
*   **Critical Velocity ($v_{crit}$):** The minimum velocity required to achieve severance given the current mass and geometry.
*   **SI Vector Analysis:** 
    *   **Kinematic ($E_k$):** Available energy vector.
    *   **Geometric ($\Phi^{-1}$):** Efficiency of the tool shape.
    *   **Systemic ($k_Y$):** Efficiency of the recovery.
*   **Visualization Matrix:** Located at the bottom of the center column, this matrix shows exactly what values the "math engine" is seeing after unit conversions.

## 5. Data Management & Export

For empirical logging, click **EXPORT RESEARCH DATA**. This generates a CSV file containing:
*   High-precision input parameters.
*   Calculated Impedance and Area.
*   Final Separation Index and Critical Velocity.
*   Timestamped metadata for lab reports.
