# Tests: Sorting Station

Done on 2026-12-30 in Factory I/O 2.5.10 with S7-PLCSIM Advanced. Buttons, and sensors that had to be stuck, were set by a script through the Factory I/O web API, not by hand.

| No | Action | Expected | Result |
|---|---|---|---|
| 1 | Press Start and watch blue parts. | All go to chute 1. | PASS |
| 2 | Watch green parts. | All go to chute 2. | PASS |
| 3 | Watch metal parts. | All go to chute 3. | PASS |
| 4 | Press Stop in the middle of a movement, wait 3 s, press Start. | Everything stops at once and holds its position. After Start the cycle goes on and no part is lost. | PASS. Stopped while the blade was down. |
| 5 | Press E-stop, release it, wait 3 s. | The scene stops. Releasing the E-stop does not start anything. Start is needed. | PASS |
| 6 | Stop with a part in front of a sorter arm, then Start. | The arm keeps its position and the part goes to the right chute. | PASS |
| 7 | Hold a part under the vision sensor during a release. | Fault 10. Reset and Start continue. | PASS. The vision sensor was held on by the script, fault 10. |
