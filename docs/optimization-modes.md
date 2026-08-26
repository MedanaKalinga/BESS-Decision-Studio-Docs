# Optimization Modes

The Optimization page lets you choose between two scientifically different workflows:

1. **Single Battery Optimization**
2. **Battery Comparison**

Selecting a mode only prepares the workflow. It does not start the GA immediately.

## Prerequisites

Before either workflow can run, make sure:

- a project is open;
- an active dataset is selected;
- the dataset is available;
- another conflicting optimization is not already running;
- the **Reference Strategy** is selected.

The current **Modified Strategy** is not scientifically connected to the optimization backend and is therefore blocked for scientific runs.

## Single Battery Optimization

Choose this when you want to optimize one selected fixed battery alternative.

The GA searches for:

- **BESS energy capacity**
- **peak-support percentage**

The selected battery's technical and economic properties remain fixed during that run.

This workflow does **not** continue to AHP or PROMETHEE II.

See [Single Battery Optimization](single-optimization.md).

## Battery Comparison

Choose this when you want to evaluate multiple battery alternatives and obtain a final ranking.

Each enabled battery is optimized independently using a fixed-type GA.

The comparison workflow is:

**Battery 1 GA**  
**Battery 2 GA**  
**Battery 3 GA**  
**Battery 4 GA**  
→ **Comparison Summary**  
→ **AHP**  
→ **PROMETHEE II**  
→ **Final Recommendation**

PROMETHEE II ranks the resulting GA-optimized designs. It does not size the batteries.

See [Battery Comparison](battery-comparison.md).

## Current battery catalogue

| Type | Catalogue name | Price (LKR/kWh) | Rated cycle life | Charge efficiency | Discharge efficiency | Weight density (kg/kWh) | Warranty (years) |
|---|---|---:|---:|---:|---:|---:|---:|
| **Type 1** | Low-cost | 45,000 | 5,000 | 0.920 | 0.920 | 10.0 | 10 |
| **Type 2** | Medium-low | 55,000 | 6,500 | 0.935 | 0.935 | 8.5 | 10 |
| **Type 3** | Medium | 65,000 | 8,000 | 0.950 | 0.950 | 8.0 | 12 |
| **Type 4** | High | 75,000 | 9,500 | 0.960 | 0.960 | 8.0 | 15 |

The UI usually displays the alternatives as Type 1 to Type 4.

Round-trip efficiency is derived from charge and discharge efficiency:

```text
RTE = charge efficiency × discharge efficiency
```

## Reference dispatch strategy

The current scientific workflow uses the Reference Strategy.

| Period | Time | Main behavior |
|---|---|---|
| **Off-peak 1** | 00:00–05:30 | EV supplied by BESS then grid; BESS discharge allowed |
| **Day** | 05:30–18:30 | EV supplied by PV then grid; excess PV charges BESS then exports |
| **Peak** | 18:30–22:30 | EV supplied by BESS then grid using peak-share control |
| **Off-peak 2** | 22:30–24:00 | EV supplied by BESS then grid; BESS discharge allowed |

In the current reference implementation, PV is not explicitly dispatched during the off-peak and peak periods. The application warns about this behavior in the dispatch review.

## Core BESS operating assumptions

The reference evaluator uses:

- minimum SOC: **10%**
- maximum SOC: **90%**
- initial SOC: **50%**
- C-rate: **1**

These are scientific reference assumptions rather than normal user-editable fields in the current workflow.

## Technical acceptance thresholds

The current reference evaluation uses these technical thresholds:

- peak-support success: at least **95%**
- PV self-consumption: at least **40%**

These are used when evaluating candidate performance.

## Which mode should I choose?

| Goal | Recommended mode |
|---|---|
| Optimize one known battery | Single Battery Optimization |
| Compare battery technologies | Battery Comparison |
| Use AHP criteria weights | Battery Comparison |
| Obtain PROMETHEE II ranking | Battery Comparison |
| Obtain final recommended battery type | Battery Comparison |
| Inspect one battery's operational profiles | Single Battery Optimization |

## Next

Choose:

- [Single Battery Optimization](single-optimization.md), or
- [Battery Comparison](battery-comparison.md).
