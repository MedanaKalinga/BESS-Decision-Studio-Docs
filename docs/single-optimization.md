# Single Battery Optimization

Single Battery Optimization runs a GA for one selected fixed battery alternative.

The GA optimizes:

- **BESS energy capacity**
- **peak-support percentage**

It does not compare multiple battery types and does not continue to AHP or PROMETHEE II.

## Workflow stages

The current single workflow is presented as eight stages:

1. **Battery**
2. **Bounds**
3. **GA Settings**
4. **Economics**
5. **Dispatch**
6. **Review**
7. **Run**
8. **Result**

Opening the setup pages does not submit an optimization. The backend run begins only after the final review and explicit start action.

## 1. Battery

Choose one of the current catalogue alternatives.

You can review or edit the selected battery parameters.

### GA-active battery parameters

These directly influence investment / simulation / lifecycle calculations:

- Battery price in LKR/kWh
- Rated cycle life
- Charge efficiency
- Discharge efficiency

### Additional battery information

The configuration also includes:

- Weight density in kg/kWh
- Manufacturer warranty in years

In the current Single Battery Optimization, weight density and warranty are reference information and are not separate terms in the single-GA objective. They are important later when battery alternatives are compared through the decision framework.

### Restore catalogue values

Use **Restore Catalogue Values** if you want to discard custom battery edits and return to the current catalogue parameters.

## 2. Search Bounds

The recommended single-run defaults are:

| Setting | Default |
|---|---:|
| Minimum BESS capacity | 0 kWh |
| Maximum BESS capacity | 10,000 kWh |
| Minimum peak support | 20% |
| Maximum peak support | 50% |

### Capacity rules

- minimum capacity must be 0 kWh or greater;
- maximum capacity must be greater than the minimum;
- maximum capacity cannot exceed 10,000 kWh;
- the reference evaluator operates on effective 100 kWh capacity points.

Therefore, the selected capacity bounds must contain at least one valid 100 kWh grid point.

### Peak-support rules

- minimum and maximum must lie between 0% and 100%;
- maximum peak support must be greater than minimum peak support.

## 3. GA Settings

Recommended defaults:

| Setting | Default |
|---|---:|
| Population size | 100 |
| Generations | 50 |
| Mutation probability | 0.15 |
| Elite count | 5 |
| Random seed | 42 |

Validation rules include:

- population size must be a whole number of at least 4;
- generations must be a positive whole number;
- mutation probability must be between 0 and 1;
- elite count must be at least 1 and less than population size;
- random seed must be a whole number.

The random seed helps make equivalent runs reproducible when the other relevant inputs are unchanged.

## 4. Economic Settings

Recommended defaults:

| Setting | Default |
|---|---:|
| Project life | 25 years |
| Discount rate | 10% |
| Export tariff | 21 LKR/kWh |
| Annual O&M | 1% of CAPEX/year |
| Replacement cost | 80% of CAPEX |
| Residual value | Disabled |

Rules include:

- project life must be a positive whole number;
- discount rate must be between 0% and 100%;
- export tariff cannot be negative;
- annual O&M percentage must be between 0% and 100%;
- replacement percentage must be between 0% and 100%.

Annual O&M remains part of the lifecycle economics even though it is not a separate AHP/PROMETHEE criterion in Comparison Mode.

## 5. Dispatch and Constraints

Review the **Reference Strategy** and its dispatch periods.

The current Modified Strategy is not scientifically connected to the optimizer.

The reference strategy behavior is summarized in [Optimization Modes](optimization-modes.md#reference-dispatch-strategy).

## 6. Review

The Review stage summarizes the selected:

- project / dataset;
- battery;
- search bounds;
- GA settings;
- economic settings;
- dispatch strategy.

Use the available Edit/Back controls if a value needs to be changed.

No backend GA request is sent simply by reaching the Review stage.

## 7. Run

Choose the final start action to submit the optimization.

The run can move through states such as:

- Submitting
- Queued
- Running
- Cancelling
- Completed
- Failed
- Cancelled

If polling is temporarily interrupted, the UI can show a reconnecting state while it attempts to reconnect to the backend job.

### Live progress

During the run, the platform can show:

- current generation;
- evaluations completed;
- current best capacity;
- current best peak support;
- current best total annual cost;
- current best fitness;
- current feasibility state;
- convergence history.

### Cancelling a run

A cancellation request is handled safely between generations. The current generation may finish before the cancellation takes effect.

## 8. Result

A completed result can provide:

- optimized BESS capacity;
- optimized peak support;
- total annual cost;
- fitness;
- cycle-based life;
- equivalent cycles per year;
- number of replacements;
- grid import energy;
- PV export energy;
- BESS charging energy;
- BESS discharging energy;
- round-trip efficiency;
- annual lifecycle cost;
- annual O&M;
- annual grid cost;
- export revenue;
- runtime;
- total fitness evaluations.

### Annual cost and fitness

The result distinguishes the calculated annual cost from the GA fitness used during the search.

The GA fitness can include penalties associated with technical constraint performance. Therefore, do not automatically interpret fitness and raw annual cost as identical values.

## Operational profiles

After a completed single optimization, the platform can provide selected-day operational profiles.

These can include:

- **System Power Profile** — PV, EV, grid import, and export;
- **BESS Charge and Discharge**;
- **SOC Profile**;
- daily energy summaries.

The selected profile date must belong to the active dataset and contains 96 15-minute points.

## Starting another single run

You can return to the setup and modify the battery, bounds, GA settings, or economic assumptions before starting a new run.

Changing an input means the new result should be interpreted as a different scientific run.

## Where single results are stored

Open **Results → Single GA Runs** to view saved single-run results for the project.

See [Final Recommendation & Detailed Results](final-results.md#single-ga-runs) for the result workspace.

## Next

If you want a final ranked battery recommendation rather than one battery result, use [Battery Comparison](battery-comparison.md).
