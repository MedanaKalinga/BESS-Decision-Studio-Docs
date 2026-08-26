# Projects

Projects keep separate BESS studies organized under the signed-in user account.

Each project has its own project-scoped datasets, optimization workflow state, comparison results, AHP state, PROMETHEE II state, and saved results.

## My Projects page

Open **My Projects** from the sidebar.

Each project card can show:

- project name;
- dataset-link status;
- project readiness;
- last-updated date and time;
- actions for opening or editing the project.

## Create a project

Choose **New Project**.

Enter:

- **Project Name** — required, up to 120 characters;
- **Description** — optional, up to 500 characters.

Choose **Create**.

The new project is added to the project list.

## Open a project

Choose **Open Project** on the required project card.

Opening the project makes it the current workspace. Project-specific pages such as Dashboard, Dataset, Optimization, Decision, and Results then refer to that project.

Always check the project name shown in the application header before uploading data or starting a new calculation.

## Switch projects

You can switch projects from **My Projects** or the project-switch control in the application header.

When you switch projects:

- the active project changes;
- project-specific dataset and result state changes with it;
- the application should not display Project A's scientific state as the current state of Project B.

See [Further Information](further-information.md#project-switching-behaviour) for more detail.

## Rename or edit a project

Choose **Rename / Edit** on a project card.

Update the project name or description, then choose **Save**.

Editing the project name or description does not itself recalculate scientific results.

## Remove a project from the active list

The current interface presents a **Delete** action with a confirmation dialog.

In the current backend behavior, this action archives the project so that it is removed from the normal active-project list rather than immediately hard-deleting its stored scientific history.

Use this action carefully if the project may still be required later.

## Project and dataset relationship

A project can have multiple registered datasets, but only one dataset is active at a time.

The active dataset is the dataset used by new project calculations.

Changing the active dataset can make existing optimization or decision results no longer current because those results were produced from a different input dataset.

## Recommended project organization

Create different projects when the study scenario is meaningfully different. Examples include:

- Base Case
- High EV Demand
- Future Scenario
- Alternative Tariff Study
- Sensitivity Study

This keeps datasets, settings, and scientific results easier to interpret.

## Before leaving a project

Check the workspace persistence indicator in the application.

Typical persistence states include:

- **Persistence: Saving…**
- **Persistence: Saved**
- **Persistence: Save failed**
- **Persistence: Local**

These are explained in [Further Information](further-information.md#persistence-availability).

## Next

After opening the required project, continue to:

- [CSV Data Format](csv-format.md) to prepare input data;
- [Dataset Management](datasets.md) to upload or select data.
