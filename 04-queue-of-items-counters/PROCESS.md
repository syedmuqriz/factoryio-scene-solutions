# Process: 4 - Queue of Items (Counters)

## Choices

I took the safer option where the scene did not say it.

- 10 s purge at the start instead of a remembered count. A wrong count would never correct itself.
- 5 s jam time. Longer than one box needs to pass a beam.

## Build

- Compile rounds, with the changes from the scene test: 1. Last result: 0 errors, 1 warning (inputs and outputs are simulated, they are not in the hardware configuration).
- Every output has one writer. This was checked by script before the import.
- The logic was tried in a small offline model before the scene test. The model is not a test result.

## To check in the scene

- Nothing special.

## Scene test

- 2026-12-30: all 7 tests PASS with the start values. No change was needed after the first download.
