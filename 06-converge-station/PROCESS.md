# Process: Converge Station

## Choices

I took the safer option where the scene did not say it.

- When both lanes wait, they take turns.
- `Transfer left 1` and `Transfer left 2` move from lane 2 to lane 1. This was read from the positions in the scene file.
- `Unload 1`, `Unload 2`, `Transfer right 1` and `Transfer right 2` are not used.

## Build

- Compile rounds, with the changes from the scene test: 1. Last result: 0 errors, 1 warning (inputs and outputs are simulated, they are not in the hardware configuration).
- Every output has one writer. This was checked by script before the import.
- The logic was tried in a small offline model before the scene test. The model is not a test result.

## To check in the scene

- Direction of the chain transfers.

## Scene test

- 2026-12-30: all 7 tests PASS with the start values. No change was needed after the first download.
- The direction of the chain transfers was right.
