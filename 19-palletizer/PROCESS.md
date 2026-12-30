# Process: Palletizer

## Choices

I took the safer option where the scene did not say it.

- The counts of row and layer are kept by Reset, because the boxes still lie on the plate.
- The Counter display was not in the driver map of the template. It is added on `%QD100`.

## Build

- Compile rounds, with the changes from the scene test: 2. Last result: 0 errors, 1 warning (inputs and outputs are simulated, they are not in the hardware configuration).
- Every output has one writer. This was checked by script before the import.
- The logic was tried in a small offline model before the scene test. The model is not a test result.

## To check in the scene

- `BoxesPerRow`, `RowsPerLayer`, `RowTime`: box pattern in the live scene.
- `PalletTrueIsClear`: meaning of the pallet sensor.
- How far the elevator goes down for one layer.

## Scene test

- The pattern was right in the first run: 2 boxes, 3 rows, 3 layers, no turning, row time 2 s. The pallet sensor gives TRUE with a pallet, so PalletTrueIsClear stays FALSE.
- E-stop with an open plate: fault 100 after Start. The plate limit is TRUE at both ends, closed and fully open. The program waited for not closed, and after the stop this never came. Fix: wait for the limit again, after 0.8 s.
- A test with a stuck entry beam: the feeder brought boxes that were not counted, and the pusher jammed after the restart, fault 80. The PLC cannot know this number. So the operator takes the boxes off the load belt, see the fault table.
- Then all 7 tests were done with the final program: PASS.
