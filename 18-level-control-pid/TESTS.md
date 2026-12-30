# Tests: Level Control

Done on 2026-12-30 in Factory I/O 2.5.10 with S7-PLCSIM Advanced. Buttons, and sensors that had to be stuck, were set by a script through the Factory I/O web API, not by hand.

| No | Action | Expected | Result |
|---|---|---|---|
| 1 | Set 50 % and press Start. | The level goes to 50 % and stays there. | PASS. 49.9 to 50.0 % after 65 s. |
| 2 | Change the set point to 70 %. | The level follows without a big overshoot. | PASS. 70.0 %, highest value 70.3 %. |
| 3 | Change the set point to 30 %. | The level goes down and stays at 30 %. | PASS. 30.0 %. |
| 4 | Turn the set point to 100 %. | The level is held at 90 %, no overflow. | PASS. 90.0 %. |
| 5 | Press Stop at 50 % and wait 5 s. | Both valves close at once and the level stays. | PASS. The level rose 1 % because the fill valve needs time to close, then it stayed. |
| 6 | Release the Stop button and wait. | The valves stay closed. Start is needed. | PASS |
| 7 | Start again after a stop. | The level goes back to the set point without a jump of the valve to an old value. | PASS. After the start the fill valve began at 0 V. The level went down to 46 % and came back to 50 %. |
