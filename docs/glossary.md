# Glossary

This glossary defines the main terms and abbreviations used in BESS Decision Studio.

| Term | Meaning |
|---|---|
| **Active dataset** | The project dataset currently selected as the input for new calculations. |
| **AHP** | Analytic Hierarchy Process; the method used to calculate the relative weights of the five decision criteria. |
| **Annualized total cost** | Lifecycle-equivalent annual cost used as the cost criterion in the current decision model. |
| **BESS** | Battery Energy Storage System. |
| **CAPEX** | Capital expenditure; the initial investment cost of the BESS. |
| **Checkpoint** | Saved optimization state at a safe generation boundary that can be validated for recovery. |
| **CI** | Consistency Index used in the AHP consistency calculation. |
| **Comparison Mode** | Workflow that runs a fixed-type GA for multiple battery alternatives before AHP and PROMETHEE II ranking. |
| **CR** | Consistency Ratio in AHP. The current workflow requires CR ≤ 0.10 before the weights can be accepted. |
| **Cycle-based life** | Estimated service life derived from rated cycle life and simulated annual equivalent cycling. |
| **Decision matrix** | Table of criterion values for alternatives used by PROMETHEE II. |
| **Dispatch strategy** | Rules that determine how PV, BESS, grid import, and export are used during simulation. |
| **EFC / equivalent cycles** | Equivalent battery cycling measure calculated from the battery operating profile. |
| **EV** | Electric Vehicle. In dataset pages, EV usually refers to EV charging demand. |
| **Export tariff** | Revenue rate applied to exported electrical energy in the economic model. |
| **GA** | Genetic Algorithm; the optimization method used to search BESS capacity and peak-support percentage. |
| **Grid import** | Electrical energy or power supplied from the grid to the system. |
| **High** | Current catalogue name of Type 4. |
| **kW** | Kilowatt; unit of power. |
| **kWh** | Kilowatt-hour; unit of energy. |
| **LKR** | Sri Lankan Rupee, used for cost values in the application. |
| **Negative flow** | PROMETHEE II incoming preference flow; how strongly other ranked alternatives outrank an alternative on average. |
| **Net flow** | PROMETHEE II score calculated as positive flow minus negative flow. Higher net flow gives a better rank. |
| **O&M** | Operation and Maintenance. Annual O&M remains part of lifecycle economics but is not a separate current AHP/PROMETHEE criterion. |
| **Peak support** | Percentage control variable describing the targeted BESS contribution during the defined peak-support period. |
| **Positive flow** | PROMETHEE II outgoing preference flow; how strongly an alternative outranks the others on average. |
| **Project** | User-owned study workspace containing project-specific datasets, optimization state, and results. |
| **PROMETHEE II** | Preference Ranking Organization Method for Enrichment Evaluations II; the outranking method used to rank the GA-optimized battery alternatives. |
| **PV** | Photovoltaic generation. |
| **PV self-consumption** | Portion of PV generation used within the system rather than exported, according to the model's calculation. |
| **RI** | Random Index used in the AHP consistency ratio calculation. The current five-criterion model uses RI = 1.12. |
| **Round-trip efficiency (RTE)** | Combined battery charge and discharge efficiency. In the current catalogue, RTE = eta_ch × eta_dis. |
| **Single Battery Optimization** | Workflow that optimizes one selected fixed battery and ends with its GA result. |
| **SOC** | State of Charge; stored battery energy expressed as a percentage of battery capacity. |
| **Stale result** | Saved result that no longer matches the current upstream dataset/configuration/revision and should not be treated as the current decision. |
| **Type 1** | Low-cost battery alternative in the current catalogue. |
| **Type 2** | Medium-low battery alternative in the current catalogue. |
| **Type 3** | Medium battery alternative in the current catalogue. |
| **Type 4** | High battery alternative in the current catalogue. |
| **Warranty** | Manufacturer/catalogue warranty period. It is not the same as calculated cycle-based life. |
