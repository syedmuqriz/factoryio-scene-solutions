# Tests: Buffer Station

Done on 2026-12-30 in Factory I/O 2.5.10 with S7-PLCSIM Advanced. Buttons, and sensors that had to be stuck, were set by a script through the Factory I/O web API, not by hand.

| No | Action | Expected | Result |
|---|---|---|---|
| 1 | Press Start. | Boxes run into the buffer and stop at the blade. | PASS |
| 2 | Watch five releases. | One box at a time. The next box goes only when the exit is empty. | PASS. The blade is down for about 1.3 s for each box. |
| 3 | Turn the potentiometer from low to high. | The buffer conveyor gets faster. The release still gives one box. | PASS. 1 V gives 1.4 V on the conveyor, 9 V gives 4.6 V. |
| 4 | Press Stop while a box is over the blade, then Start. | The blade stays down. The box leaves after Start. No box is lifted. | PASS. The blade stayed down, the box left after Start. |
| 5 | Press E-stop, release it, wait 3 s. | The scene stops. Releasing the E-stop does not start anything. Start is needed. | PASS |
| 6 | Turn the selector to Manual, then back to Auto. | The scene stops and stays stopped until Start. | PASS |
| 7 | Hold a box at the blade during a release. | Fault 10, Reset light on, all stops. Reset and Start continue. | PASS. The beam at the blade was set to blocked by the script. |
