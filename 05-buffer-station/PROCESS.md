# Process: Buffer Station

## Choices

I took the safer option where the scene did not say it.

- Potentiometer 0 to 10 V becomes 1 to 5 V, so the conveyor never stands still in run.
- Release runs with a fixed slow speed of 2 V, so the box gap does not depend on the potentiometer.
- After a reset the exit conveyor runs for 8 s before the first release, because a box could still be on it.

## Build

- Compile rounds, with the changes from the scene test: 3. Last result: 0 errors, 1 warning (inputs and outputs are simulated, they are not in the hardware configuration).
- Every output has one writer. This was checked by script before the import.
- The logic was tried in a small offline model before the scene test. The model is not a test result.

## To check in the scene

- `PassTime` 250 ms: the blade must come up between two boxes. Tune it live.

## Scene test

- First test: after fault 10 and Reset, the next box was released 0.8 s after the first. Two boxes were on the exit conveyor.
- Fix: the exit conveyor now runs for 8 s after a reset before the first release. Then all 7 tests were repeated: PASS.
- `PassTime` 250 ms works: always one box for each release.
