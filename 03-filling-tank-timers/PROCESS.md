# Process: 3 - Filling Tank (Timers)

## Choices

I took the safer option where the scene did not say it.

- Fill time 10 s, about one third of the tank. Discharge time 30 s, because the tank empties slower than it fills. The empty time was measured in the scene: about 27 s.
- The Discharge button is NC in the scene file, so the network reads it as FALSE when pressed.
- No fault code. There is no sensor that could show a stuck valve.
- The Timer display is extra. It was not in the driver map of the template.

## Build

- Compile rounds, with the changes from the scene test: 2. Last result: 0 errors, 1 warning (inputs and outputs are simulated, they are not in the hardware configuration).
- Every output has one writer. This was checked by script before the import.
- The logic was tried in a small offline model before the scene test. The model is not a test result.

## To check in the scene

- Nothing special.

## Scene test

- First version had 10 s for both timers. The valves worked, but the clip showed that water stayed in the tank. It would build up from cycle to cycle.
- I measured the emptying in the scene (about 27 s) and set `DischargeTime` to 30 s. Then all 7 tests were repeated: PASS.
- The clip shows one cycle. It ends a few seconds before the discharge valve closes.
