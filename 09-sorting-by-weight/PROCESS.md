# Process: Sorting by Weight

## Choices

I took the safer option where the scene did not say it.

- The input `Weight` and the display `Weight` have the same name in the scene. The display tag is `Weight display`.
- The E-stop was not in the driver map of the template. It is added on `%I51.6`.
- `Send forward` runs the wheels of the sorter. `Send left` and `Send right` only turn them. So `Send forward` is on for all three directions.

## Build

- Compile rounds, with the changes from the scene test: 2. Last result: 0 errors, 1 warning (inputs and outputs are simulated, they are not in the hardware configuration).
- Every output has one writer. This was checked by script before the import.
- The logic was tried in a small offline model before the scene test. The model is not a test result.

## To check in the scene

- Checked: the items weigh 3, 5, 7, 8, 10 and 15 kg. `LimitMedium` 4 kg and `LimitHeavy` 9 kg are between them.
- Checked: 0 to 10 V is 0 to 20 kg.

## Scene test

- First test: a heavy item went forward and the scene stopped with fault 20. Send right was on, but the wheels did not run.
- A test with forced outputs showed how the sorter works: Send forward runs the wheels, Send left and Send right only turn them.
- The items weigh 3, 5, 7, 8, 10 and 15 kg. The first limits, 3 and 8 kg, were exactly on two of these weights. They are now 4 and 9 kg.
- Then all 7 tests were done with the final program: PASS.
