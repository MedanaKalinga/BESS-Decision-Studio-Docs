# CSV Data Format

BESS Decision Studio accepts PV and EV time-series data in CSV format and validates the data before it can be used by the optimization workflows.

## File requirements

| Requirement | Current rule |
|---|---|
| File type | `.csv` only |
| Encoding | UTF-8 / UTF-8 with BOM |
| Maximum upload size | 25 MB |
| Time resolution | 15 minutes |
| Intervals per full day | 96 |
| Normal full year | 35,040 rows |
| Leap full year | 35,136 rows |
| Partial dataset | Accepted when it contains complete 96-row days and does not exceed 35,136 rows |

A partial dataset must therefore contain at least one full day and its row count must be divisible by 96.

## Required and optional fields

The application needs:

- a **PV power** column;
- an **EV demand** column.

It can also use:

- a **timestamp** column;
- an optional **tariff** column.

The fields do not have to use one exact header name because the upload screen can automatically detect common headers or allow manual column mapping.

## Recommended CSV structure

A clear format is:

```text
timestamp,pv_kw,ev_kw,tariff_rs_per_kwh
2026-01-01T00:00:00,0.0,420.0,18.0
2026-01-01T00:15:00,0.0,390.0,18.0
2026-01-01T00:30:00,0.0,410.0,18.0
2026-01-01T00:45:00,0.0,405.0,18.0
```

The tariff column is optional.

> **Important:** the tariff values in the downloadable example are illustrative input-format values. In the current Reference Strategy optimization, the backend applies its built-in reference import-tariff schedule. Do not assume an uploaded tariff column replaces that reference schedule unless a future connected strategy explicitly states that it does.

## Common automatically detected column names

The current validator recognizes common alternatives.

### Timestamp examples

- `timestamp`
- `datetime`
- `date_time`
- `time_stamp`
- `time`

### PV examples

- `P_PV_kW`
- `PV_kW`
- `PV_Generation`
- `PV_generation`
- `P_pv`
- `pv`

### EV examples

- `P_EV_kW`
- `EV_kW`
- `EV_Demand`
- `EV_demand`
- `P_ev`
- `ev`

### Tariff examples

- `tariff`
- `Tariff`
- `price`
- `Price`
- `tariff_Rs_per_kWh`
- `price_Rs_per_kWh`
- `Price_Rs_per_kWh`

If your file uses different names, choose the columns manually during upload.

## Timestamp rules

When a timestamp column is supplied:

- every timestamp must be a valid ISO-style date and time;
- timestamps must be exactly 15 minutes apart;
- the first record must start at **00:00**;
- the last record must end at **23:45**;
- duplicate timestamps are not allowed;
- timezone information must be consistent across the whole file.

For example, do not mix timezone-aware timestamps with timezone-free timestamps in the same file.

## Files without timestamps

A timestamp column is optional.

If no timestamp column is detected:

1. the application asks for a **Dataset start date**;
2. you confirm that timestamps should be generated;
3. the backend generates timestamps in the original CSV row order;
4. each generated timestamp advances by 15 minutes.

The start date must use `YYYY-MM-DD` format.

## PV and EV value rules

PV and EV values must:

- be present;
- be numeric;
- be finite;
- be zero or positive.

Negative PV or EV values are rejected.

## Tariff value rules

If a tariff column is mapped, every tariff value must be present, numeric, and finite.

The tariff column is optional; you can leave it unmapped.

## Column-mapping rules

A single CSV column cannot be assigned to more than one role.

For example, the same column cannot simultaneously be mapped as both PV and EV.

The upload is also rejected if normalized duplicate headers create ambiguous column names.

## Full-year and partial datasets

The validator identifies:

- **Normal year** — 35,040 rows / 365 days;
- **Leap year** — 35,136 rows / 366 days;
- **Partial** — one or more complete 96-row days.

The Dataset page uses labels such as **Annual PV energy** and **Annual EV energy**. For a full-year dataset these are annual totals. For an accepted partial dataset, those same summary cards represent the total energy contained in the uploaded period.

## Example file

A synthetic one-day example containing 96 intervals is included with this documentation:

[Download the one-day 15-minute sample CSV](assets/pv_ev_sample_15min.csv)

The file is provided only to demonstrate the supported data structure. It is **not research input data**.

## Data-preparation checklist

Before uploading:

- [ ] save the file as CSV;
- [ ] use UTF-8 encoding;
- [ ] ensure 15-minute resolution;
- [ ] ensure the row count contains complete 96-row days;
- [ ] provide non-negative PV values;
- [ ] provide non-negative EV demand values;
- [ ] remove missing and non-numeric required values;
- [ ] check timestamp order if timestamps are included;
- [ ] make sure the first timestamp is 00:00 and the final timestamp is 23:45;
- [ ] keep column names unique.

## Next

Continue to [Dataset Management](datasets.md) to upload and activate the file.
