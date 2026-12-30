# Process: Sorting by Height (Basic)

## Choices

I took the safer option where the scene did not say it.

- After a reset the height of a pallet on the transfer is not known. It goes left.
- `Unload` is not used.

## Build

- Compile rounds, with the changes from the scene test: 1. Last result: 0 errors, 1 warning (inputs and outputs are simulated, they are not in the hardware configuration).
- Every output has one writer. This was checked by script before the import.
- The logic was tried in a small offline model before the scene test. The model is not a test result.

## To check in the scene

- `BeamTrueIsClear`: meaning of the light array signals.
- Left and right of the transfer.

## Scene test

- The light array gives TRUE when a beam is blocked, so BeamTrueIsClear stays FALSE.
- The first round of the sorting and fault tests failed: after 10 good pallets one pallet got stuck in the light array, fault 10. The reason is not known.
- All tests were repeated with the same program: PASS. Then a long run with 38 random stops: 59 pallets, 0 wrong, no fault.
