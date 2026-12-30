# Process: Elevator (Basic)

## Choices

I took the safer option where the scene did not say it.

- The levels are filled in turn: 0, 1, 2.
- `Unload` of both elevators is not used.

## Build

- Compile rounds, with the changes from the scene test: 1. Last result: 0 errors, 1 warning (inputs and outputs are simulated, they are not in the hardware configuration).
- Every output has one writer. This was checked by script before the import.
- The logic was tried in a small offline model before the scene test. The model is not a test result.

## To check in the scene

- `PlatformTrueIsClear`: meaning of the platform sensors.
- Which target sensor comes first on the way up.

## Scene test

- The scene worked with the first program. No change was needed.
- The platform sensors give TRUE when clear, so PlatformTrueIsClear stays TRUE.
- During a stop between two sensors the output for slow speed can stay on. It only selects the speed. Up and Down are off, so nothing moves.
