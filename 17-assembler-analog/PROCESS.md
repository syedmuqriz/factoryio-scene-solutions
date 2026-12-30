# Process: Assembler (Analog)

## Choices

I took the safer option where the scene did not say it.

- Z goes down until it stands still, so no height is taught.
- I calculated the first positions from the scene file and then taught them in the live scene.

## Build

- Compile rounds, with the changes from the scene test: 2. Last result: 0 errors, 1 warning (inputs and outputs are simulated, they are not in the hardware configuration).
- Every output has one writer. This was checked by script before the import.
- The logic was tried in a small offline model before the scene test. The model is not a test result.

## To check in the scene

- Taught positions `PickX` and `PlaceX`.
- The blade must come up behind the finished base and before the next one.

## Scene test

- The first positions were already right in the live scene: PickX 1.1 and PlaceX 8.9.
- Changed before the first live run: at a stop the real position is moved to the set points one time, so the arm stands still. Scene 16 had shown this problem.
- The simulation showed that a base close behind a finished part can leave without a lid. Fix: base conveyor 1 stops when the finished part is on conveyor 2.
- Then all 7 tests were done with the final program: PASS.
