# Projects

Projects keep separate BESS studies organized inside the same user account.

Each project has its own workspace state, so the dataset and results from one project should not be treated as the active state of another project.

## My Projects page

The **My Projects** page lists the projects available to the signed-in user.

![My Projects page](assets/my-projects.webp)

*Figure: My Projects page showing a project with an active dataset linked.*

A project card can display:

- project name
- whether a dataset is linked
- whether the project is ready to open
- last-updated date and time
- project actions

## Create a new project

Select **New Project**.

The creation form contains:

- **Project Name** — required
- **Description** — optional

After entering the project information, select **Create**.

The new project is then added to My Projects.

## Open a project

Select **Open Project** on the required project card.

Opening a project makes it the active workspace and allows the project-specific pages such as Dashboard, Dataset, Optimization, Decision, and Results to be used.

The current project name is shown in the workspace header.

## Switch between projects

Use **My Projects** or the project-switch control in the application header to move to another project.

When switching projects, always check the active project name before uploading data or starting an optimization.

Project-specific information is intended to remain separated between projects.

## Rename or edit a project

Select **Rename / Edit** on the project card.

The same project form is opened so the project name and description can be updated.

Select **Save** to keep the changes.

## Delete a project

Select **Delete** on the project card.

The platform displays a confirmation dialog before the delete action is performed.

Use this action carefully when the project contains study data or results that may still be required.

## Dataset status on a project card

A project card can show:

- **Dataset linked** — the project currently references an active dataset.
- **No dataset** — no active dataset is linked to the project.

A project can be opened even when no dataset is linked, but a valid active dataset is required before the main optimization workflows can be performed.

## Recommended project organization

Use separate projects when the study scenario is different. For example:

- Base Case
- High EV Demand
- Alternative Tariff Study
- Future Scenario

This helps prevent settings and results from different studies being mixed.

## Next step

After opening a project, continue to **[CSV Data Format](csv-format.md)** to prepare the input data, then use **[Dataset Management](datasets.md)** to upload it.
