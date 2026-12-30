# Process: Pick & Place XYZ

## Choices

I took the safer option where the scene did not say it.

- Z has no taught height. The arm goes down until it stands still, so all box heights work.
- I calculated the first positions from the scene file and then taught them in the live scene.

## Build

- Compile rounds, with the changes from the scene test: 3. Last result: 0 errors, 1 warning (inputs and outputs are simulated, they are not in the hardware configuration).
- Every output has one writer. This was checked by script before the import.
- The logic was tried in a small offline model before the scene test. The model is not a test result.

## To check in the scene

- Taught positions `PickX`, `PickY`, `PlaceX`, `PlaceY1`, `PlaceY2`.
- `Rotate`: must the box turn?

## Scene test

- First test: fault 30. The arm went down in front of the box. The X axis runs the other way round than I calculated: 0 V is at the pallet side.
- I moved the axes by hand and looked at the pictures. Taught positions: PickX 7.7, PickY 5.0, PlaceX 3.2, PlaceY1 3.0, PlaceY2 7.0. Rotate stays FALSE.
- A closer look at the values showed that the arm went on to its target after Stop and after the E-stop, because the set point was still there. Fix: at a stop the real position is moved to the set points one time.
- I made the stop test stricter for this: after 0.8 s the axes must not move, and they must be near the point of the stop.
- Then all 7 tests were done with the final program: PASS.
