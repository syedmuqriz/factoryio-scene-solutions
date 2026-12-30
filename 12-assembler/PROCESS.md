# Process: Assembler

## Choices

I took the safer option where the scene did not say it.

- After Start the station is emptied first, because half finished parts could be inside.
- `Moving X` was not in the driver map of the template. It is added on `%I50.0`.
- The sensors are before the clamps. A part is at the stop when it has passed the sensor, plus 0.3 s (`ToStop`). Only then the belt stops and the clamp closes.

## Build

- Compile rounds, with the changes from the scene test: 5. Last result: 0 errors, 1 warning (inputs and outputs are simulated, they are not in the hardware configuration).
- Every output has one writer. This was checked by script before the import.
- The logic was tried in a small offline model before the scene test. The model is not a test result.

## To check in the scene

- Nothing special.

## Scene test

- First test: fault 30. The lid stopped at the sensor, but the stop of the clamp is behind the sensor. The gripper came down next to the lid.
- Second try with a fixed time after the sensor: the first part was at the stop too early for the program, a second base came close behind it and left together with it.
- Fix: a part is at the stop when it has passed the sensor, plus 0.3 s. Then the belt stops and the clamp closes.
- The step that empties the station after Start now follows each base from the base sensor to the exit sensor. This was found in the offline model for a Reset while a part leaves.
- Then all 7 tests were done with the final program: PASS.
