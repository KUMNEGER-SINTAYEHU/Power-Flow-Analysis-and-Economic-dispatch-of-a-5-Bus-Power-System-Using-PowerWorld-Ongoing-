# Power-Flow-Analysis-and-Economic-dispatch-of-a-5-Bus-Power-System-Using-PowerWorld-Ongoing-
This project focuses on performing economic dispatch and power flow analysis on a multi-bus power system using PowerWorld Simulator. The objective is to minimize generation cost while satisfying system demand and operational constraints.
## Technical Specifications
The simulation models a 3-generator lossless system serving a total demand of 392 MW. Optimization is driven by quadratic fuel-cost functions for each unit:
*   **Gen 1:** $C_1 = 10P_1 + 0.016P_1^2 \$/hr$
*   **Gen 2:** $C_2 = 8P_2 + 0.018P_2^2 \$/hr$
*   **Gen 4:** $C_4 = 12P_4 + 0.018P_4^2 \$/hr$

### Operational Constraints
Each unit is subject to specific generation limits to ensure grid reliability:
*   $100 \le P_1 \le 400$ MW
*   $150 \le P_2 \le 500$ MW
*   $50 \le P_4 \le 300$ MW

## Key Analysis
*   **Economic Dispatch:** Calculated the optimal power output for each generator to minimize total system operating costs.
*   **Transmission Impact:** how dispatch decisions interact with the transmission system, including bus voltage monitoring and power flow distribution.
*   **Sensitivity Analysis:** Investigated how the physical location of a generator affects system losses and overall dispatch efficiency.

## Tools Used
*   PowerWorld Simulator
