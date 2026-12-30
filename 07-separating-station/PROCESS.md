# Process: Separating Station

## Choices

I took the safer option where the scene did not say it.

- Blue parts go to lane 1, green parts to lane 2, with one step branch for each colour.
- Parts wait under the vision sensor. The capacitive sensor is at the joint of the two belts, so a part that waits there is pulled away by the lane belt.
- After a reset, parts that are already past the vision sensor leave straight. Their colour is not known any more.

## Build

- Compile rounds, with the changes from the scene test: 5. Last result: 0 errors, 1 warning (inputs and outputs are simulated, they are not in the hardware configuration).
- Every output has one writer. This was checked by script before the import.
- The logic was tried in a small offline model before the scene test. The model is not a test result.

## To check in the scene

- `T_ToPusher` 100 ms: the part must stop in front of the pusher.

## Scene test

- First test: fault 210. The parts waited at the capacitive sensor, where the vision sensor reads 0.
- The joint of the two belts is exactly at the capacitive sensor. The lane belt pulled waiting parts into the pusher area, and the pusher got stuck (fault 140).
- Fix: parts now wait under the vision sensor. The travel time to the pusher starts when the end of the part has passed the joint.
- Second problem: lane 1 never got a turn, because both lanes were chosen in the same cycle and lane 2 won. Fix: lane 2 is chosen only if the step is still 20.
- Then all 7 tests were done with the final program: PASS.
