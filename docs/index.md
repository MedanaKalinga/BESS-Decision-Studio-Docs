# BESS Decision Studio Documentation

**BESS Decision Studio** is a web-based decision workspace for battery energy storage system (BESS) studies using PV and EV demand data. It combines dataset management, genetic-algorithm-based BESS sizing, lifecycle and technical evaluation, AHP criteria weighting, PROMETHEE II ranking, saved project results, and optimization recovery.

This documentation explains how to use the platform from a user's point of view. It follows the current implemented scientific configuration and application workflow.

## Who this guide is for

Use this guide if you want to:

- create and manage BESS study projects;
- upload and validate PV and EV time-series data;
- optimize one battery alternative;
- compare several battery alternatives;
- calculate and accept AHP weights;
- obtain a PROMETHEE II ranking;
- review the final recommended BESS;
- understand saved results and run recovery.

You do not need to know the source code to use the platform.

## Main application workflow

For a complete battery-comparison study, the normal workflow is:

**Create or open a project**  
→ **Upload and activate a PV/EV dataset**  
→ **Choose Battery Comparison**  
→ **Configure and run the GA for each enabled battery**  
→ **Review the Comparison Summary**  
→ **Configure and accept AHP weights**  
→ **Calculate the PROMETHEE II ranking**  
→ **Review the Final Recommended BESS**  
→ **Open Detailed Results**

The platform also provides **Single Battery Optimization**. This optimizes one selected fixed battery alternative and ends with its GA result; it does not continue to AHP or PROMETHEE II.

## Main workspace areas

| Area | Purpose |
|---|---|
| **Dashboard** | Shows the current project state, latest scientific results, and quick actions. |
| **My Projects** | Creates, opens, edits, switches, and removes projects from the active project list. |
| **Dataset** | Uploads, validates, selects, and explores PV/EV datasets. |
| **Optimization** | Chooses Single Battery Optimization or Battery Comparison. |
| **Decision** | Continues the comparison decision process through AHP and PROMETHEE II. |
| **Results** | Shows saved single-GA results and current final-decision results. |
| **Documentation** | Opens this user guide once the main application documentation link is connected. |

## Battery alternatives

The current catalogue contains four battery alternatives. The application commonly displays them as **Type 1** to **Type 4**.

| Application type | Catalogue name |
|---|---|
| **Type 1** | Low-cost |
| **Type 2** | Medium-low |
| **Type 3** | Medium |
| **Type 4** | High |

The battery parameters are described in [Optimization Modes](optimization-modes.md).

## Documentation sections

### Getting Started

- [Quick Start](getting-started.md)
- [Projects](projects.md)

### Input Data

- [CSV Data Format](csv-format.md)
- [Dataset Management](datasets.md)
- [Data Explorer](data-explorer.md)

### Optimization

- [Optimization Modes](optimization-modes.md)
- [Single Battery Optimization](single-optimization.md)
- [Battery Comparison](battery-comparison.md)

### Decision Making

- [AHP Criteria Weighting](ahp.md)
- [PROMETHEE II Ranking](promethee.md)

### Results and continuity

- [Final Recommendation & Detailed Results](final-results.md)
- [Saving & Recovery](recovery.md)
- [Further Information](further-information.md)
- [Glossary](glossary.md)

## Recommended starting point

If this is your first time using the platform, continue to **[Getting Started](getting-started.md)**.
