# Process: Production Line

## Choices

I took the safer option where the scene did not say it.

- Lids have priority when both parts come together.
- The start signal is held as long as the simulation runs.

## Build

- Compile rounds, with the changes from the scene test: 3. Last result: 0 errors, 1 warning (inputs and outputs are simulated, they are not in the hardware configuration).
- Every output has one writer. This was checked by script before the import.
- The logic was tried in a small offline model before the scene test. The model is not a test result.

## To check in the scene

- Does the center need a pulse or a level at `start`?
- Working time of a center, limit is 60 s.

## Scene test

- A center needs about 35 s for one part, measured live. My first limit of 40 s was too close, now 60 s.
- The start signal can stay on. No pulse is needed.
- Test with a blocked exit: no fault came, and the bases stopped too, because they waited for the lids. Fix: a new fault when a part stays in the exit beam for 10 s, and a lane with a fault does not block the other lane.
- Also tested: fault 10 (busy signal held on by the script) and fault 21 (error signal by the script).
- Then all 6 tests were done with the final program: PASS.
