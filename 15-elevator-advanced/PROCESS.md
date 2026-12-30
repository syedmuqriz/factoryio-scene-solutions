# Process: Elevator (Advanced)

## Choices

I took the safer option where the scene did not say it.

- Every box gets one part on each floor.
- `Unload` is not used.

## Build

- Compile rounds, with the changes from the scene test: 2. Last result: 0 errors, 1 warning (inputs and outputs are simulated, they are not in the hardware configuration).
- Every output has one writer. This was checked by script before the import.
- The logic was tried in a small offline model before the scene test. The model is not a test result.

## To check in the scene

- `PlatformTrueIsClear`: meaning of the platform sensors.
- `FallTime` 3 s for the chute.

## Scene test

- First test: the counts were right, but the picture showed parts beside the box. The program carried the box to the exit side of the platform and the chutes drop at the entry side.
- Fix: the box stops when it has passed the entry side sensor. There it stands below the chutes.
- In the middle of the platform no sensor sees the box. So the program remembers that the box has passed a sensor, for loading and for unloading.
- Then all 7 tests were done with the final program: PASS.
