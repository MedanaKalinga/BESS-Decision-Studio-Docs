# Saving and Run Recovery

BESS Decision Studio includes persistence and checkpoint behavior so that long-running GA work is not dependent on keeping one browser page open.

## Browser navigation does not cancel a backend run

Navigating away from a run page or closing the browser does not itself act as a cancel command for the backend optimization.

When you return, the frontend can reconnect to the saved job state.

Use the explicit cancel action only when you intend to stop the optimization.

## Checkpoints

The backend saves optimization checkpoints at completed generation boundaries.

A checkpoint records enough state to validate and continue an eligible optimization.

This design avoids treating every frontend page refresh as a new optimization.

## Single Optimization recovery

For a recoverable single run, the saved state can include:

- completed generation;
- evaluation count;
- current/best solution information;
- convergence history;
- random-number-generator state.

After backend restart, the system validates the checkpoint before resuming.

## Comparison recovery

Comparison Mode also checkpoints comparison progress.

Saved state can include:

- completed battery results;
- current battery index;
- current GA generation state;
- total evaluations;
- random-number-generator state.

This allows a valid comparison to continue without repeating every already completed battery.

## If interruption occurs during a generation

Checkpoints are stored at generation boundaries.

Therefore, if the process stops in the middle of a generation, the last fully completed generation is the safe recovery point.

Work performed only inside the unfinished generation may be repeated after recovery.

## Backend restart

When the backend starts and database persistence is available, the optimization managers inspect active saved jobs and attempt recovery.

A valid job can return in a **Resuming** state and continue from the latest valid checkpoint.

## Recovery validation

A saved job is not resumed blindly.

The backend validates that the checkpoint still belongs to the correct scientific context.

Possible blocked-recovery reasons include:

- `dataset_missing`
- `configuration_changed`
- `dataset_changed`
- `scientific_version_changed`
- `project_changed`
- `checkpoint_invalid`

The UI can summarize this as **Resume blocked** and present the reason.

## Dataset requirements for recovery

The dataset used by the original optimization must still be available and must still match the saved scientific context.

If the raw dataset is missing or a different dataset has become the relevant input, resuming the old run may be unsafe and is therefore blocked.

## Scientific configuration requirements

A saved run belongs to a specific scientific configuration.

If the scientific configuration changes, an older checkpoint can be preserved historically but blocked from being resumed under incompatible rules.

## Cancellation and restart

If a job was in a cancellation process, recovery does not reinterpret that cancellation as permission to continue indefinitely.

The recovered state is handled consistently with the cancellation request.

## Polling interruption versus backend failure

A temporary browser-to-backend polling interruption is not necessarily a failed optimization.

The frontend can show a reconnecting state and retry communication.

If the backend job itself has failed, the job state reports failure separately.

## Expired/missing job records

If a previously referenced job can no longer be found, the frontend can mark that job reference as expired while preserving configuration data that may still be useful for a new run.

## What is preserved

Depending on the workflow and current state, the project persistence layer can preserve:

- project identity;
- active dataset metadata;
- workflow drafts;
- current setup step;
- single optimization job state;
- comparison job state;
- completed results;
- AHP matrix and accepted state;
- PROMETHEE result;
- current/stale scientific state.

## User guidance

When you see **Resuming**:

- allow the backend to complete its validation and recovery process;
- do not immediately submit a duplicate optimization.

When you see **Resume blocked**:

- read the displayed reason;
- verify the project and dataset;
- start a new scientifically valid run if the old checkpoint cannot be reused.

## Related information

See:

- [Further Information → Dataset Availability](further-information.md#dataset-availability)
- [Further Information → Current and Stale Results](further-information.md#current-and-stale-results)
- [Further Information → Resume Blocked](further-information.md#resume-blocked)
