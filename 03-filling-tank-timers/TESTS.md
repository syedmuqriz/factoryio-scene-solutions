# Tests: 3 - Filling Tank (Timers)

Done on 2026-12-30 in Factory I/O 2.5.10 with S7-PLCSIM Advanced. The buttons were pressed by a script through the Factory I/O web API, not by hand.

| No | Action | Expected | Result |
|---|---|---|---|
| 1 | Press Fill once. | Fill valve and Fill light on for 10 s, the display counts, then the valve closes. | PASS |
| 2 | Press Fill again on the full tank. | Nothing happens. | PASS |
| 3 | Press Discharge once. | Discharge valve and light on for 30 s. The tank is empty when the valve closes. | PASS. The tank was empty when the valve closed. |
| 4 | Press Discharge while the tank fills. | Filling goes on. The discharge valve stays closed. | PASS |
| 5 | Press Fill while the tank empties. | Emptying goes on. The fill valve stays closed. | PASS |
| 6 | Hold Fill until one complete fill is done. | Only one fill. No second fill while the button is held. | PASS |
| 7 | Stop the scene while the tank fills, then run it again. | Both valves close. Nothing starts by itself. | PASS |
