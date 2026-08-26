# Getting Started

This page gives the shortest path from opening BESS Decision Studio to completing a first study.

## 1. Create an account

From the public landing page, choose **Get Started** to create an account.

The registration form asks for:

- **Display name**
- **Email**
- **Password**
- **Confirm password**

The current account rules require a password between **8 and 72 characters**.

After successful registration, the application returns to the sign-in form. Sign in using the email address and password you created.

If you already have an account, choose **Sign In** directly.

## 2. Open My Projects

After signing in, open **My Projects**.

A project is the main study workspace. It keeps project-specific dataset links, optimization settings, scientific results, AHP state, PROMETHEE II state, and saved workflow information separated from other projects.

If you do not yet have a project, create one before continuing.

## 3. Create a project

Choose **New Project** and enter:

- **Project Name** — required;
- **Description** — optional.

Choose **Create**.

The project appears in **My Projects** and can then be opened.

See [Projects](projects.md) for project switching, editing, and project-state behavior.

## 4. Upload a dataset

Open the project, then choose **Dataset**.

For a new study:

1. choose or upload a CSV file;
2. confirm the PV, EV, timestamp, and optional tariff column mapping;
3. validate the data;
4. make sure the required dataset is active.

The platform uses 15-minute data. See [CSV Data Format](csv-format.md) before preparing a new file.

## 5. Choose an optimization path

Open **Optimization**.

The platform offers two paths.

### Single Battery Optimization

Use this when you want to optimize **one selected battery alternative**.

The GA searches for:

- BESS energy capacity;
- peak-support percentage.

The workflow ends with the result for that battery.

### Battery Comparison

Use this when you want to optimize **multiple fixed battery alternatives** and then determine a final recommendation.

The process is:

**Fixed-type GA for each enabled battery**  
→ **AHP criteria weighting**  
→ **PROMETHEE II ranking**  
→ **Final battery recommendation**

See [Optimization Modes](optimization-modes.md) for the full distinction.

## 6. Follow the comparison decision workflow

When Battery Comparison is used, the scientific sequence is:

1. complete the GA comparison;
2. review the Comparison Summary;
3. open AHP;
4. use the default judgments or customize the pairwise judgments;
5. ensure the AHP consistency ratio is acceptable;
6. accept the AHP weights;
7. allow the application to calculate PROMETHEE II;
8. review the final recommended BESS;
9. open Detailed Results if more technical detail is required.

The PROMETHEE II stage ranks the **already GA-optimized alternatives**. It does not calculate a new BESS capacity.

## 7. Use the Dashboard

The Dashboard summarizes the active project.

Depending on what has already been completed, it can show status cards for:

- **Dataset**
- **Single Optimization**
- **Comparison Stage 1**
- **AHP**
- **PROMETHEE II**

It can also show:

- the latest recommendation;
- optimized capacity comparison;
- dataset summary;
- recent results;
- quick actions.

A new project will naturally show fewer completed items than a project with finished scientific results.

## Common workspace status meanings

| Status | Meaning |
|---|---|
| **Available / Ready** | Required project data is currently available. |
| **Completed** | The corresponding optimization stage has completed. |
| **Accepted** | The current AHP judgments and calculated weights have been accepted. |
| **Current** | The result matches the current project inputs and scientific revision. |
| **Stale / Outdated** | An upstream input or configuration has changed, so the saved result should not be treated as current. |
| **Resuming** | A recoverable optimization is being resumed from a saved checkpoint. |
| **Resume blocked** | A saved optimization cannot be safely resumed because a required validation check failed. |

## Main navigation

| Navigation item | What to use it for |
|---|---|
| **Dashboard** | Project overview and quick actions |
| **My Projects** | Project management and switching |
| **Dataset** | Dataset upload, selection, validation, and exploration |
| **Optimization** | Single or comparison workflow selection |
| **Decision** | AHP / PROMETHEE II continuation for the current comparison |
| **Results** | Saved single results and final decision results |
| **Documentation** | User guide |

## Quick-start checklist

Before starting a comparison run, check that:

- [ ] you are signed in;
- [ ] the correct project is open;
- [ ] the correct dataset is active and available;
- [ ] the Reference Strategy is selected;
- [ ] at least two battery alternatives are enabled;
- [ ] search bounds and GA settings are valid;
- [ ] economic settings are reviewed;
- [ ] the Review step shows no blocking validation message.

## Next

Continue with:

- [Projects](projects.md) if you need to organize studies; or
- [CSV Data Format](csv-format.md) if you are preparing input data.
