# Final Recommendation and Detailed Results

The Results area combines saved single-GA results with the final comparison decision.

## Final Recommended BESS

When the current comparison, AHP, and PROMETHEE II chain is complete, the Recommendation page highlights the winning battery.

The recommendation is explicitly:

> **Recommended from the GA-optimized feasible alternatives.**

The page can show:

- recommended battery type;
- GA-optimized BESS capacity;
- GA-optimized peak-support percentage;
- PROMETHEE net flow;
- total annual cost;
- cycle-based service life;
- round-trip efficiency;
- warranty;
- feasibility status.

## Important interpretation

The final recommendation combines different stages:

- **GA** optimizes capacity and peak support for each fixed battery;
- **AHP** determines criterion weights;
- **PROMETHEE II** ranks the completed GA alternatives.

PROMETHEE II does not independently resize the winning battery.

## Recommendation actions

The current recommendation workflow can provide actions such as:

- **View Detailed Results**
- **Back to Comparison Summary**
- **Revise AHP**
- **Return to Dashboard**

If you revise AHP, a new accepted AHP revision is required before the previous final ranking can be considered current.

## Project Results page

The project-level **Results** page has two main tabs:

1. **Single GA Runs**
2. **Decision Results**

## Single GA Runs

This tab lists saved Single Battery Optimization runs.

Selecting a completed run can show values such as:

- battery type;
- optimized capacity;
- peak support;
- annualized total cost;
- cycle-based life;
- round-trip efficiency;
- completion date/time.

This tab is separate from the final comparison decision.

## Decision Results

This tab shows the current final decision when one exists.

A current decision summary can show:

- recommended battery;
- optimized capacity;
- peak support;
- net flow.

Choose **Open Detailed Decision Results** to inspect the full decision.

If there is no current decision, the page derives the next required action from the current project decision state.

## Detailed Results tabs

The current Detailed Results page contains six tabs.

### 1. Overview

Provides the high-level final decision and major output values.

Use this first when you only need the final scientific result.

### 2. Battery Ranking

Shows the PROMETHEE II ranking, including:

- rank;
- battery;
- positive flow;
- negative flow;
- net flow;
- linked optimized capacity and related result values.

Use this to understand how the alternatives were ordered.

### 3. GA Comparison

Shows the technical/economic GA result for the enabled comparison alternatives.

Use this to compare the optimized designs before focusing on PROMETHEE II flows.

### 4. AHP Analysis

Shows the AHP criteria, accepted weights, consistency information, and matrix details.

Use this to verify the weighting assumptions that were used by PROMETHEE II.

### 5. PROMETHEE Analysis

Shows the detailed ranking data, such as:

- decision matrix;
- thresholds;
- preference information;
- positive flow;
- negative flow;
- net flow;
- final ranking.

Large technical matrices are intended for detailed inspection rather than the main result summary.

### 6. Excluded Alternatives

This application tab records alternatives that were not included in the final PROMETHEE pairwise ranking and provides the stored status/reason information available for them.

This is part of the Detailed Results interface; it is not a separate documentation workflow.

## Export Results

Detailed Results provides **Export Results**.

The current export is a JSON file named:

```text
bess-comparison-promethee-results.json
```

It can include:

- calculation timestamp;
- ranking;
- criteria;
- directions;
- weights;
- decision matrix;
- excluded alternatives.

The export is useful when you want to preserve or inspect the detailed decision output outside the UI.

## Current versus stale results

A result marked current matches the active scientific chain.

A stale result is retained historically but should not be presented as the current decision.

A result can become stale after changes to upstream inputs such as:

- active dataset;
- comparison configuration;
- battery configuration;
- accepted AHP state;
- scientific configuration version.

See [Further Information](further-information.md#current-and-stale-results).

## Reading cost and life values

### Annualized total cost

This is the lifecycle-equivalent annual cost used by the current scientific model and the cost criterion used by AHP/PROMETHEE II.

### Cycle-based life

This is calculated from the battery's rated cycle-life basis and simulated annual rainflow-equivalent cycling.

It is not the same as the manufacturer warranty.

### Round-trip efficiency

This is derived from the battery charge and discharge efficiencies.

### Warranty

This is manufacturer/catalogue information and is used as a separate maximize criterion in the current AHP/PROMETHEE II model.

## Returning to previous stages

Use the available page actions if you need to:

- revise AHP;
- return to comparison;
- start a new comparison;
- return to Dashboard.

Changing a scientific input should be treated as a new revision rather than an edit to the meaning of an already completed result.

## Next

See [Saving & Recovery](recovery.md) to understand how long-running optimization state is preserved.
