# Data Explorer

The Data Explorer is part of the Dataset page and helps you inspect the active PV and EV dataset before running an optimization.

## Dataset-level summary

The main dataset summary provides:

- row count;
- date range;
- dataset status;
- PV energy;
- EV energy;
- PV peak;
- EV peak.

The energy calculation uses the 15-minute interval length:

```text
Energy (kWh) = sum of power values (kW) × 0.25 h
```

For a full-year dataset, the cards labelled Annual PV Energy and Annual EV Energy are annual totals. For a partial accepted dataset, those cards represent the total uploaded period.

## Day Explorer

Choose a date contained in the active dataset.

A complete selected day contains **96 intervals** at 15-minute resolution.

The Day Explorer calculates values such as:

- Daily PV energy;
- Daily EV energy;
- Energy surplus;
- Energy deficit;
- PV peak;
- EV peak.

## Daily PV energy

Daily PV energy is calculated from the 96 PV power values:

```text
Daily PV energy = sum(PV power) × 0.25 h
```

## Daily EV energy

Daily EV energy is:

```text
Daily EV energy = sum(EV power) × 0.25 h
```

## Energy surplus

The Day Explorer treats an interval as a PV-surplus interval when PV power is greater than EV demand.

```text
Energy surplus = sum(max(PV - EV, 0)) × 0.25 h
```

This is a descriptive dataset metric; it is not the final optimized BESS dispatch result.

## Energy deficit

An interval has an EV energy deficit relative to PV when EV demand is greater than PV power.

```text
Energy deficit = sum(max(EV - PV, 0)) × 0.25 h
```

Again, this is a pre-optimization data-exploration metric.

## PV and EV profile chart

The selected-day chart plots the 15-minute PV and EV profiles together.

Use it to identify:

- daytime PV production;
- periods of high EV demand;
- periods where PV exceeds EV demand;
- periods where EV demand exceeds PV;
- approximate daily peak timing.

The chart is useful for understanding why the BESS may charge or discharge during later optimization.

## What this page does not show

The Dataset profile is not the same as the optimized operating profile.

Before a completed optimization, the page may indicate that battery profiles are not yet available.

After a completed Single Battery Optimization, operational profiles can include:

- system power profile;
- BESS charge and discharge profile;
- state-of-charge profile.

These are described in [Single Battery Optimization](single-optimization.md#operational-profiles).

## Before optimizing

Use the Data Explorer to confirm that:

- the dataset covers the expected period;
- PV generation follows the expected general pattern;
- EV demand is present and within the expected magnitude;
- the selected date shows 96 intervals;
- there is no obvious column-mapping error.

## Next

When the active dataset is ready, continue to [Optimization Modes](optimization-modes.md).
