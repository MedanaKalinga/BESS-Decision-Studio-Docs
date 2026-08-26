# AHP Criteria Weighting

The Analytic Hierarchy Process (AHP) is used in the comparison workflow to calculate the weights applied to the final battery-ranking criteria.

AHP does **not** optimize BESS capacity. The capacities have already been determined by the GA.

## Current five criteria

Scientific configuration version 3 uses exactly five criteria.

| Criterion | Direction | Meaning |
|---|---|---|
| **Annualized total cost** | Minimize | Lower lifecycle-equivalent annual cost is preferred. |
| **Cycle-based life** | Maximize | Longer simulated cycle-based service life is preferred. |
| **Round-trip efficiency** | Maximize | Higher combined charge/discharge efficiency is preferred. |
| **Weight density** | Minimize | Lower kg/kWh is preferred. |
| **Warranty period** | Maximize | Longer manufacturer warranty is preferred. |

Annual O&M remains included in lifecycle economics and can appear in economic results. It is **not** a separate AHP or PROMETHEE II criterion.

## Quick AHP

The AHP page provides the validated default pairwise judgments.

Choose **Use Default AHP Judgments** when you want to use the current reference matrix without manually changing comparisons.

The default matrix is:

```text
                         Cost   Life   RTE   Weight   Warranty
Cost                     1      1      4      3        5
Cycle-based life         1      1      4      2        3
Round-trip efficiency    1/4    1/4    1      1        1
Weight density           1/3    1/2    1      1        2
Warranty period          1/5    1/3    1      1/2      1
```

## Default AHP result

For the current default matrix, the calculated weights are approximately:

| Criterion | Weight |
|---|---:|
| Annualized total cost | 37.28% |
| Cycle-based life | 31.28% |
| Round-trip efficiency | 9.57% |
| Weight density | 13.46% |
| Warranty period | 8.42% |

The corresponding consistency values are approximately:

| Measure | Value |
|---|---:|
| λ max | 5.06928 |
| Consistency Index (CI) | 0.01732 |
| Random Index (RI) | 1.12 |
| Consistency Ratio (CR) | 0.01546 = 1.546% |

This default matrix is therefore within the accepted CR limit.

## Customize AHP

Use **Customize AHP** when you want to change the relative judgments.

With five criteria, there are ten unique upper-triangle pairwise comparisons.

You edit only the forward judgment. The application automatically calculates the reverse reciprocal.

For example:

```text
A / B = 4
B / A = 1/4 = 0.25
```

The diagonal values remain 1.

## Available pairwise values

The current editor offers:

```text
1/9, 1/8, 1/7, 1/6, 1/5, 1/4, 1/3, 1/2,
1,
2, 3, 4, 5, 6, 7, 8, 9
```

Select the value that represents the intended relative judgment for that pair.

## Automatic backend calculation

When a pairwise judgment changes, the backend recalculates:

- normalized matrix;
- criterion weights;
- λ max;
- consistency index;
- random index;
- consistency ratio.

The frontend then displays the updated weights and consistency status.

## Consistency Ratio

The platform requires:

```text
CR ≤ 0.10
```

When the result satisfies this condition, the judgments are considered acceptable for continuing the workflow.

The UI can show:

- **Acceptable / Consistent judgments**
- **Review Required / Judgments require revision**

If `CR > 0.10`, revise the pairwise judgments before continuing.

## AHP calculation method used by the backend

The current backend:

1. validates that the matrix is positive and reciprocal;
2. normalizes each matrix column;
3. calculates each criterion weight from the average of its normalized row;
4. normalizes the resulting weights to sum to 1;
5. calculates λ max;
6. calculates CI;
7. uses `RI = 1.12` for the five-criterion matrix;
8. calculates `CR = CI / RI`.

## Accepting the weights

When the current calculation is acceptable, choose:

**Accept AHP and Calculate Final Ranking**

The accepted AHP state is linked to the current project, dataset, and comparison revision.

The accepted weights are the weights passed to PROMETHEE II.

The application does not silently replace accepted custom weights with the default weights.

## Automatic PROMETHEE transition

After valid AHP acceptance, the application starts the final-ranking process.

The user can see stages such as:

1. Checking feasible alternatives
2. Applying accepted AHP weights
3. Calculating preference flows
4. Determining final ranking

PROMETHEE II is calculated by the backend, not by the frontend.

## Recalculating AHP

The page provides controls such as:

- **Use Default AHP Judgments**
- **Reset to Default Matrix**
- **Recalculate**

Changing an accepted AHP matrix creates a new AHP revision and makes any result linked to the older accepted weights no longer current.

## Scientific-version compatibility

The current AHP model uses scientific configuration version **3** and five criteria.

Legacy six-criterion AHP records can be preserved historically, but they are incompatible with the current five-criterion model and must be recalculated before being used for a current ranking.

## Next

Continue to [PROMETHEE II Ranking](promethee.md).
