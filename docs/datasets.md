# Dataset Management

The Dataset page is used to upload, validate, select, remove, and activate project datasets.

A project can have multiple registered datasets, but only **one active dataset** is used by new scientific calculations at a time.

## Open the Dataset page

Open the required project, then choose **Dataset** from the sidebar.

The page shows the current active-dataset status and the controls available for that project.

## Upload a dataset

Choose the upload/select workflow and select a CSV file.

The current application accepts CSV files up to 25 MB and validates them before registering the dataset.

The general upload process is:

1. select the CSV file;
2. inspect the detected headers;
3. confirm or change the column mapping;
4. handle the timestamp option;
5. choose **Upload & validate**;
6. review the validation result.

## Automatic column mapping

When standard or recognized header names are used, the platform attempts to identify:

- PV;
- EV;
- timestamp;
- tariff.

Always check the proposed mapping before upload.

## Manual column mapping

If the automatic mapping is not appropriate, choose the correct columns manually.

The required roles are:

- **PV**
- **EV**

Optional roles are:

- **Timestamp**
- **Tariff**

Each role must map to a different CSV column.

## Uploading data without a timestamp column

If no timestamp is available:

1. choose the PV and EV columns;
2. leave timestamp unmapped;
3. select the dataset start date;
4. confirm timestamp generation.

The backend then creates 15-minute timestamps in row order.

## Validation result

A successful upload can show information such as:

- number of rows;
- dataset type;
- date range;
- detected column mapping;
- whether timestamps were uploaded or generated;
- validation status.

Only a valid dataset can be used normally by the optimization workflow.

## Active dataset

The **active dataset** is the project dataset used for new runs.

The Dataset page can show:

- active dataset name;
- row count;
- date range;
- availability status.

The application header can also show a dataset-ready status when the active dataset is available.

## Multiple project datasets

A project can retain multiple dataset records.

Use **Select Dataset** to choose which registered dataset should become active.

Switching the active dataset does not mean that historical results are rewritten. Instead, previous results can become stale because their scientific input no longer matches the active dataset.

## Removing a dataset

Use **Remove Dataset** when a dataset should no longer remain active/available in the project dataset list.

If the removed dataset is currently active, the project no longer has that dataset as its active scientific input.

Before removing a dataset, make sure you no longer need it for a new optimization or recovery operation.

## Dataset availability

The uploaded CSV is stored by the backend for the current deployment. Project metadata and historical results can remain saved even if the underlying uploaded CSV later becomes unavailable.

If the raw dataset is unavailable, the application can mark the dataset as expired/unavailable. A new optimization requires an available active dataset.

See [Further Information](further-information.md#dataset-availability).

## Dataset summary

After validation, the Dataset page provides summary values including:

- PV energy;
- EV energy;
- PV peak power;
- EV peak power;
- date range;
- row count.

For a full-year dataset, the energy cards represent annual energy. For a partial accepted dataset, the same cards summarize the uploaded period.

## Change the selected day

Use **Change Day** or the Day Explorer date control to inspect a date contained in the active dataset.

The selected date must exist in the dataset.

## Returning to the Dataset page

The application is designed to preserve lightweight project/dataset state such as the active dataset and selected date and to refetch the required day data when the page is reopened.

The raw CSV is not intended to be stored in browser storage.

## Effects on downstream results

Changing the active dataset can affect:

- single optimization currentness;
- comparison currentness;
- AHP linkage to the comparison;
- PROMETHEE II currentness;
- final recommendation currentness;
- recovery validation.

Always verify the active dataset before starting a new scientific workflow.

## Next

Continue to [Data Explorer](data-explorer.md) to understand the summary and day-level views.
