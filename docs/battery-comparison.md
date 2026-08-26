# Battery Comparison

Battery Comparison optimizes multiple fixed battery alternatives independently and then passes the resulting designs to the decision-making workflow.

The overall scientific process is:

**Fixed battery alternatives**  
→ **GA optimization for each enabled battery**  
→ **Comparison Summary**  
→ **AHP criteria weighting**  
→ **PROMETHEE II ranking**  
→ **Final recommendation**

## Requirements

Before starting:

- open the correct project;
- select an available active dataset;
- use the Reference Strategy;
- enable at least two battery alternatives;
- make sure another comparison is not already running.

## Workflow stages

The comparison page uses eight stages:

1. **Battery Alternatives**
2. **Search Bounds**
3. **GA Settings**
4. **Economic Settings**
5. **Dispatch and Constraints**
6. **Review**
7. **Run**
8. **Comparison Summary**

Use **Back**, **Save & Continue**, and Edit controls to move through the setup without losing the saved comparison draft.

## 1. Battery Alternatives

The current catalogue contains Type 1, Type 2, Type 3, and Type 4.

All four are enabled by default.

You may disable alternatives, but at least two must remain enabled for a comparison run.

Each enabled battery can be edited.

Editable battery parameters include:

- name;
- price in LKR/kWh;
- rated cycle life;
- charge efficiency;
- discharge efficiency;
- weight density;
- manufacturer warranty.

The warranty is manufacturer information. It is not the same as the cycle-based service life calculated from simulated cycling.

Changing battery configuration changes the scientific input to the comparison and can invalidate downstream AHP/PROMETHEE currentness.

## 2. Search Bounds

Default comparison bounds are:

| Setting | Default |
|---|---:|
| Minimum BESS capacity | 2,500 kWh |
| Maximum BESS capacity | 6,000 kWh |
| Minimum peak support | 20% |
| Maximum peak support | 50% |

Rules include:

- minimum BESS capacity must be greater than zero in Comparison Mode;
- maximum capacity must be greater than minimum;
- maximum capacity cannot exceed 10,000 kWh;
- peak-support bounds must remain between 0% and 100%;
- maximum peak support must be greater than minimum peak support.

## 3. GA Settings

Default settings:

| Setting | Default |
|---|---:|
| Population size | 100 |
| Generations | 50 |
| Mutation probability | 0.15 |
| Elite count | 5 |
| Random seed | 42 |

Each enabled battery is optimized using its fixed battery properties.

The comparison does not use one shared BESS size for every battery; each battery receives its own GA-optimized capacity and peak-support value.

## 4. Economic Settings

Default settings:

| Setting | Default |
|---|---:|
| Project life | 25 years |
| Discount rate | 10% |
| Export tariff | 21 LKR/kWh |
| Annual O&M | 1% of CAPEX/year |
| Replacement cost | 80% of CAPEX |
| Residual value | Disabled |

These assumptions are applied consistently to the enabled alternatives.

## 5. Dispatch and Constraints

Review the current Reference Strategy and dataset status.

The current Modified Strategy is not scientifically connected to the comparison optimizer.

See [Optimization Modes](optimization-modes.md#reference-dispatch-strategy) for the reference dispatch periods.

## 6. Review

The Review stage is the final configuration check before the GA jobs are started.

Review:

- enabled batteries;
- capacity bounds;
- peak-support bounds;
- GA settings;
- economic settings;
- active dataset;
- dispatch strategy.

Use Edit actions to return to an earlier configuration section.

## 7. Run

When the run begins, the comparison optimizes the enabled batteries sequentially.

The run page can show:

- overall progress;
- current battery;
- current generation;
- completed battery count;
- total evaluations;
- current best capacity;
- current best peak support;
- current best fitness;
- partial results for batteries that have already completed.

Partial results are useful because completed battery results can be viewed before the last enabled battery finishes.

### Cancellation

If cancellation is requested:

- the current generation may finish first;
- later batteries are not started after cancellation takes effect;
- the saved state is updated accordingly.

## 8. Comparison Summary

After completion, the Comparison Summary presents the optimized alternatives.

Typical columns include:

- Battery
- Optimized Capacity
- Peak Support
- Annual Cost
- Service Life
- Round-Trip Efficiency
- Equivalent Cycles
- PV Self-Consumption
- Peak-Support Success
- Feasibility

The exact values belong to the current project and active dataset.

## Understanding the comparison result

The GA has already optimized each battery at this point.

For example:

```text
Type 1 → its optimized capacity and support
Type 2 → its optimized capacity and support
Type 3 → its optimized capacity and support
Type 4 → its optimized capacity and support
```

The decision framework does not rerun these batteries to create a different capacity.

Instead:

- **AHP** determines the importance of the decision criteria;
- **PROMETHEE II** ranks the GA-optimized alternatives.

## Next scientific steps

The Comparison Summary shows the continuation of the scientific workflow:

1. **GA Comparison** — completed;
2. **AHP Criteria Weighting**;
3. **PROMETHEE II Ranking**;
4. **Final Recommendation**.

Continue to [AHP Criteria Weighting](ahp.md).

## When an upstream input changes

If you change the active dataset or comparison configuration after results were produced, the existing downstream decision state may become stale.

The application preserves historical results rather than silently rewriting them.

See [Further Information](further-information.md#current-and-stale-results).
