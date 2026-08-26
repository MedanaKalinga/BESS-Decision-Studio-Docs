# Further Information

This page collects additional platform behavior that is useful when interpreting saved project state.

It is not an error manual; it explains how important workspace states are intended to behave.

## Dataset Availability

A project can keep dataset metadata even if the underlying uploaded CSV is no longer available to the current backend deployment.

When the raw file is unavailable:

- the dataset can be shown as unavailable/expired;
- historical results can remain saved;
- a new optimization cannot safely use that missing dataset;
- recovery that requires the raw dataset can be blocked.

Select or upload an available dataset before starting a new scientific run.

## Active Dataset Behaviour

A project can have multiple registered datasets, but one is active at a time.

The active dataset is the input used for new calculations.

When you switch the active dataset:

- the previous dataset is not automatically rewritten;
- historical results can remain visible;
- results linked to the previous dataset can become stale;
- comparison/AHP/PROMETHEE currentness is re-evaluated;
- recovery validation can change.

Always check the active dataset before starting a run.

## Current and Stale Results

The application distinguishes historical persistence from current scientific validity.

A result is **current** when it still matches its relevant upstream scientific inputs.

A result can become **stale/outdated** when an upstream dependency changes.

Examples include:

- active dataset changed;
- comparison settings changed;
- battery parameters changed;
- accepted AHP revision changed;
- scientific configuration changed.

A stale result is not automatically deleted. It is retained as history but should not be presented as the current recommendation.

### Scientific configuration version

The current scientific configuration version is **3**.

Current version 3 includes:

- four current battery alternatives;
- five AHP/PROMETHEE criteria;
- current battery catalogue values;
- PROMETHEE `q = 0`;
- PROMETHEE `p = 10%` of observed criterion range.

Legacy decision records can be preserved historically, but incompatible AHP/PROMETHEE records must be recalculated before being considered current.

## Resume Blocked

**Resume blocked** means the system found a saved optimization/checkpoint but could not safely continue it.

Possible reasons include:

- dataset missing;
- dataset changed;
- configuration changed;
- project changed;
- scientific version changed;
- checkpoint invalid.

The purpose of this state is to prevent an old checkpoint from continuing under different scientific inputs.

See [Saving & Recovery](recovery.md) for the full recovery model.

## Persistence Availability

The workspace can display persistence states such as:

### Persistence: Saving…

The application has project state that is currently being saved.

### Persistence: Saved

The latest supported workspace state has been successfully persisted.

### Persistence: Save failed

A persistence operation did not complete successfully.

Do not assume a recently changed draft or state is safely stored until persistence succeeds.

### Persistence: Local

The frontend is operating with local workspace state for the relevant surface instead of confirmed remote persistence.

For important scientific work, prefer confirmed saved project state before closing the application.

## Authentication Session Behaviour

Users sign in with their own account.

The authenticated session remains valid until:

- the user signs out; or
- the server-configured session expires or is invalidated.

If the session is no longer valid, the application returns to the authentication flow before private project data can be accessed.

Project data is scoped to the authenticated owner.

## Project Switching Behaviour

Project switching changes the current project context.

When switching:

- verify the project name in the header;
- verify the active dataset;
- verify the current workflow status;
- do not assume the previous project's recommendation applies to the newly opened project.

The backend uses owner/project scoping so one project's scientific records are not intended to become another project's current workspace state.

## Result-chain dependency

The current comparison decision chain can be understood as:

```text
Active Dataset
      ↓
Battery Comparison
      ↓
Accepted AHP
      ↓
PROMETHEE II
      ↓
Final Recommendation
```

A change near the top of the chain can make downstream results stale.

This is intentional: the platform preserves history while protecting the meaning of the current result.

## Browser state and raw CSV data

The application can persist lightweight workspace metadata and selected workflow state.

The raw uploaded CSV itself is not intended to be copied into browser storage.

When the application needs data again, it requests it from the backend using the saved dataset identity.

## Reference Strategy status

The current scientific optimizer is connected to the **Reference Strategy**.

A Modified Strategy may appear in the interface, but it should not be treated as scientifically available until the application explicitly reports that it is connected.

## Terminology note

The current UI often uses **Type 1**, **Type 2**, **Type 3**, and **Type 4**.

Their current catalogue names are:

- Type 1 — Low-cost
- Type 2 — Medium-low
- Type 3 — Medium
- Type 4 — High

Historical text using the old label `Medium-high` should not be used as the current Type 4 name.
