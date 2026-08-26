# BESS Decision Studio Documentation

Welcome to the official user guide for **BESS Decision Studio**, a web-based workspace for preparing PV and EV datasets, performing battery energy storage system (BESS) optimization, comparing battery alternatives, and producing a final decision using AHP and PROMETHEE II.

This guide is written for users who want to operate the platform without needing to understand its source code.

## What the platform does

BESS Decision Studio keeps the main parts of a study inside one project workspace:

- PV and EV dataset management
- Single-battery GA optimization
- Multi-battery comparison
- AHP criteria weighting
- PROMETHEE II ranking
- Final BESS recommendation
- Saved project results and run recovery

## Overall workflow

The complete comparison workflow is:

**Create or open a project**  
→ **Upload and validate a PV/EV dataset**  
→ **Choose an optimization workflow**  
→ **Run GA optimization**  
→ **Review the battery comparison**  
→ **Accept AHP criteria weights**  
→ **Calculate the PROMETHEE II ranking**  
→ **Review the final recommended BESS**

The platform also provides **Single Battery Optimization** when only one battery alternative needs to be optimized. Single optimization does not continue to AHP or PROMETHEE II.

## Main workspace

After a project is opened, the Dashboard summarizes the current study state. Depending on the work already completed, it can show the active dataset, latest single optimization, comparison progress, AHP status, PROMETHEE II status, and the current recommendation.

![Dashboard overview](assets/dashboard-overview.webp)

*Figure: Dashboard showing the current project, scientific workflow status, recommendation, dataset summary, and quick actions.*

## Documentation sections

| Section | Purpose |
|---|---|
| [Getting Started](getting-started.md) | Sign in, create or open a project, and understand the Dashboard. |
| [Projects](projects.md) | Create, open, rename, edit, and delete project workspaces. |
| [CSV Data Format](csv-format.md) | Prepare PV and EV input data in the accepted format. |
| [Dataset Management](datasets.md) | Upload, select, remove, and manage project datasets. |
| [Data Explorer](data-explorer.md) | Review annual and selected-day PV/EV information. |
| [Optimization Modes](optimization-modes.md) | Choose between Single Battery Optimization and Battery Comparison. |
| [Single Battery Optimization](single-optimization.md) | Configure and run optimization for one battery alternative. |
| [Battery Comparison](battery-comparison.md) | Optimize all enabled battery alternatives and compare the results. |
| [AHP Criteria Weighting](ahp.md) | Calculate and accept the five decision-criterion weights. |
| [PROMETHEE II Ranking](promethee.md) | Rank the GA-optimized alternatives. |
| [Final Recommendation & Detailed Results](final-results.md) | Interpret the final BESS recommendation and saved results. |
| [Saving & Recovery](recovery.md) | Understand saved progress and optimization recovery. |
| [Further Information](further-information.md) | Read additional guidance about important workspace states. |
| [Glossary](glossary.md) | Find definitions of the main technical terms and abbreviations. |

## Start here

If this is your first time using the platform, continue to **[Getting Started](getting-started.md)**.
