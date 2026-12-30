# Process: Sorting Station

## Choices

I took the safer option where the scene did not say it.

- The vision sensor is used as one number (`%ID100`). It was not in the driver map of the template.
- The emitter of the template gives raw material, lids and bases in blue and green, no metal. I changed it to three materials for three chutes: raw material blue, green and metal.
- `At exit` is one beam along all three chutes. It tells that a part slides into a chute.

## Build

- Compile rounds, with the changes from the scene test: 3. Last result: 0 errors, 1 warning (inputs and outputs are simulated, they are not in the hardware configuration).
- Every output has one writer. This was checked by script before the import.
- The logic was tried in a small offline model before the scene test. The model is not a test result.

## To check in the scene

- Nothing special.

## Scene test

- First test: no part was released. I took At exit for a sensor at the blade. The positions in the scene file and a trial with one arm showed that it is a beam along the three chutes.
- The emitter of the template gives no metal parts, so one chute would stay empty. I changed the emitter to three materials for three chutes: raw material blue, green and metal.
- New design: the vision sensor finds the part and gives the colour, the beam confirms the chute. The travel times are not needed any more.
- In an earlier round one short press on Start (0.4 s, by script) was not seen by the PLC. The test was repeated after a check with 20 fast Stop and Start presses.
- Also tested: fault 20 (part does not reach the chute) and fault 30 (beam blocked).
- Then all 7 tests were done with the final program: PASS.
