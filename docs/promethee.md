# PROMETHEE II Ranking

PROMETHEE II ranks the GA-optimized battery alternatives using the AHP weights accepted for the current comparison.

It is a ranking stage, not a sizing stage.

## Inputs to PROMETHEE II

The current ranking uses:

- the completed GA result for each eligible battery alternative;
- the same five criteria used by AHP;
- the accepted AHP weights;
- the criterion direction for each criterion.

The five criteria are:

| Criterion | Direction |
|---|---|
| Annualized total cost | Minimize |
| Cycle-based life | Maximize |
| Round-trip efficiency | Maximize |
| Weight density | Minimize |
| Warranty period | Maximize |

## Which alternatives are ranked?

PROMETHEE II ranks technically eligible alternatives from the current comparison.

At least two eligible alternatives are required to form a normal pairwise ranking.

If the current comparison does not provide enough alternatives for ranking, the application shows the corresponding scientific state instead of inventing a ranking.

## Weight normalization

The backend normalizes the accepted AHP weights so that their total equals 1 before using them in the aggregate preference calculation.

## Preference thresholds

The current scientific configuration uses:

```text
q = 0
p = 0.1 × observed criterion range
```

where the observed range for a criterion is:

```text
maximum observed value - minimum observed value
```

If a criterion has essentially zero observed range, the backend uses a safe fallback:

```text
q = 0
p = 1
```

## Type III V-shape preference

For the directionally improved difference `d`, the current preference function behaves as follows:

```text
d ≤ 0        → preference = 0
0 < d < p    → preference = d / p
d ≥ p        → preference = 1
```

The criterion direction is handled before this preference is calculated.

For a maximize criterion, a larger value can create positive preference.

For a minimize criterion, a lower value can create positive preference.

## Aggregate preference

For every ordered pair of ranked battery alternatives, the backend:

1. calculates the preference for each criterion;
2. multiplies each criterion preference by its accepted AHP weight;
3. sums the weighted criterion preferences.

This produces the aggregated preference matrix.

## Positive flow

Positive flow measures the average outgoing preference of an alternative over the other ranked alternatives.

A larger positive flow generally means the alternative more strongly outranks others.

## Negative flow

Negative flow measures the average incoming preference of other alternatives over that alternative.

A smaller negative flow is generally more favorable.

## Net flow

Net flow is:

```text
Net flow = Positive flow - Negative flow
```

A higher net flow produces a better overall PROMETHEE II position.

## Ranking order

The final ranking is ordered primarily by descending net flow.

When a tie needs to be resolved, the current implementation also considers positive and negative flow values in a deterministic order.

The top-ranked alternative becomes the recommended battery.

## What happens to BESS capacity?

PROMETHEE II does **not** calculate a new capacity.

The final recommended capacity is copied from the winning battery's existing completed GA result.

Therefore:

```text
Final recommended BESS
=
highest-ranked battery type
+
that battery's GA-optimized capacity
+
that battery's GA-optimized peak-support value
```

## Calculation transition

After accepted AHP weights are submitted, the Recommendation page can show the automatic calculation sequence:

1. **Checking feasible alternatives**
2. **Applying accepted AHP weights**
3. **Calculating preference flows**
4. **Determining final ranking**

If calculation fails temporarily, the accepted AHP state is preserved and the final ranking can be retried.

## Current and stale ranking

A PROMETHEE II result is current only when it still matches the relevant:

- project;
- active dataset;
- comparison revision;
- accepted AHP revision;
- scientific configuration.

If an upstream dependency changes, the saved ranking can become stale rather than being silently overwritten.

See [Further Information](further-information.md#current-and-stale-results).

## Technical outputs

Detailed Results can expose:

- raw decision matrix;
- criteria and directions;
- normalized weights;
- observed ranges;
- q thresholds;
- p thresholds;
- criterion preference matrices;
- aggregated preference matrix;
- positive flows;
- negative flows;
- net flows;
- ordered ranking;
- alternatives excluded from the ranking.

These are intended for users who need to inspect the decision calculation in more depth.

## Next

Continue to [Final Recommendation & Detailed Results](final-results.md).
