# Getting Started

This section explains the shortest path from opening BESS Decision Studio to starting a study.

## 1. Create an account or sign in

From the public landing page, choose **Get Started** to create an account or **Sign In** if an account already exists.

When creating an account, enter:

- **Display name**
- **Email**
- **Password**
- **Confirm password**

The current registration form requires a password of **8 to 72 characters**. After successful registration, the platform returns to the sign-in form so the new account can be used to enter the workspace.

## 2. Open My Projects

After signing in, go to **My Projects**.

A project is the main study workspace. It keeps the selected dataset, optimization settings, GA results, decision-making state, and saved results associated with that study.

If no project exists, create one before continuing.

## 3. Create or open a project

Choose **New Project** to create a project.

Enter:

- **Project Name** — required
- **Description** — optional

Select **Create**. The project then appears on the My Projects page.

If a project already exists, select **Open Project**.

For the detailed project controls, see **[Projects](projects.md)**.

## 4. Use the Dashboard

After a project is opened, the Dashboard gives a compact summary of the current workspace.

Depending on the project state, the top status cards can show:

- **Dataset**
- **Single Optimization**
- **Comparison Stage 1**
- **AHP**
- **PROMETHEE II**

The Dashboard also provides quick actions for opening the dataset, starting an optimization workflow, configuring AHP, and viewing the final recommendation when those actions are available.

![Dashboard overview](assets/dashboard-overview.webp)

*Figure: Example Dashboard after dataset, optimization, AHP, and PROMETHEE II results are available.*

### Reading the status cards

Common statuses include:

- **Available** — the required project data is available.
- **Completed** — the corresponding optimization has finished.
- **Accepted** — the current AHP weights have been accepted.
- **Current** — the displayed decision result matches the current project state.

The values shown depend on the active project. A new project will not initially show the completed states shown in the example figure.

## 5. Select the next task

For a new study, the usual next step is **Dataset**.

The complete comparison path is:

1. **Dataset** — upload and validate PV/EV data.
2. **Optimization** — choose Battery Comparison.
3. **Battery Comparison** — optimize the enabled fixed battery alternatives.
4. **AHP** — review or customize the pairwise judgments and accept consistent weights.
5. **PROMETHEE II** — rank the GA-optimized alternatives.
6. **Results** — review the final recommendation and detailed results.

If only one battery alternative needs to be optimized, select **Single Battery Optimization** instead. This workflow produces a GA result for one battery and does not continue to AHP or PROMETHEE II.

## 6. Main workspace navigation

The authenticated workspace uses these main navigation areas:

| Navigation item | Use |
|---|---|
| **Dashboard** | View the current project state and quick actions. |
| **My Projects** | Create, open, edit, or delete project workspaces. |
| **Dataset** | Upload, validate, select, and explore PV/EV datasets. |
| **Optimization** | Choose Single Battery Optimization or Battery Comparison. |
| **Decision** | Continue the AHP and PROMETHEE II decision process. |
| **Results** | Review saved single-GA results and final decision results. |
| **Documentation** | Open the user documentation once the application link is connected. |

## Next step

Continue to **[Projects](projects.md)** if you want to understand project workspaces, or go to **[CSV Data Format](csv-format.md)** when preparing input data.
