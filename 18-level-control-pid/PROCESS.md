# Process: Level Control

## Choices

I took the safer option where the scene did not say it.

- The discharge valve has a fixed opening of 5 V, so the PID always has something to do.
- PID settings come from the DB: gain 10, Ti 12 s, Td 0.
- The flow meter is not used.

## Build

- Compile rounds, with the changes from the scene test: 5. Last result: 0 errors, 1 warning (inputs and outputs are simulated, they are not in the hardware configuration).
- Every output has one writer. This was checked by script before the import.
- The logic was tried in a small offline model before the scene test. The model is not a test result.

## To check in the scene

- Range of the level meter.
- PID settings on the real tank.

## Scene test

- First test: the PID held the valve at 100 % with the level above the set point. The values of the block online showed `Config.InputPerOn` = TRUE. So the block read the open input `Input_PER`, always 0. Fix: the program switches it off.
- Tuning on the real tank: gain 3 and Ti 30 s was slow, gain 8 and Ti 30 s needed more than 75 s for the last 4 %. Gain 10 and Ti 12 s is good.
- A test with a wrong level value filled the tank completely. After that nobody could start again, because fault 20 closed the discharge valve too. Fix: after fault 20 the tank empties to 90 %.
- Also tested: fault 10 and fault 20. Fault 30 (error of the PID block) could not be made by a test.
- The potentiometer and the level were set by the script for the tests.
- Tests 1 to 4 were done before the change for fault 20. After this change tests 5 to 7, both faults and a run to 50 and 70 % were done again: PASS.
