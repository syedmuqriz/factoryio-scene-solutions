# Process: Automated Warehouse

## Choices

I took the safer option where the scene did not say it.

- The PLC keeps only the next cell in and the next cell out (first in, first out).
- `Capacity` 6: the rack is filled up to 6 pallets, then emptied. 54 is possible.
- Hold Reset for 3 s while stopped to clear the stock numbers after a reset of the scene.

## Build

- Compile rounds, with the changes from the scene test: 2. Last result: 0 errors, 1 warning (inputs and outputs are simulated, they are not in the hardware configuration).
- Every output has one writer. This was checked by script before the import.
- The logic was tried in a small offline model before the scene test. The model is not a test result.

## To check in the scene

- Fork direction for rack and conveyors.
- Time the crane needs before it reports a movement (0.8 s).

## Scene test

- Changed before the first live run: during a stop the target is set to 0, because the manual says 0 = stop at the current position. Before, the crane would have gone on to its cell after Stop.
- The fork directions and the 0.8 s waiting time were right in the live scene.
- I corrected the text of test 6. After a Reset the pallet on the forks goes out first, not to its cell.
- Some first test results were wrong because my test script missed a very short step. The PLC program was not changed for this.
- Then all 8 tests were done with the final program: PASS.
