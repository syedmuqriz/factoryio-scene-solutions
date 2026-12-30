# Process: Sorting by Height (Advanced)

## Choices

I took the safer option where the scene did not say it.

- The turn output keeps its value during a stop and a reset.

## Build

- Compile rounds, with the changes from the scene test: 2. Last result: 0 errors, 1 warning (inputs and outputs are simulated, they are not in the hardware configuration).
- Every output has one writer. This was checked by script before the import.
- The logic was tried in a small offline model before the scene test. The model is not a test result.

## To check in the scene

- `BeamTrueIsClear`: meaning of the light array signals.
- `LoadIsLeft`: roll direction on the turned table.

## Scene test

- First test: after fault 50 and Reset the scene did not go on, fault 10. The table was turned and empty and a pallet waited in front of it. Step 10 waited for a clear entry for ever. Fix: with a turned table step 10 goes on.
- The light array gives TRUE when a beam is blocked, so BeamTrueIsClear stays FALSE. LoadIsLeft TRUE is right.
- After Start the program first empties the table and the entry conveyor. This takes about 20 s.
- Then all 7 tests were done with the final program: PASS.
