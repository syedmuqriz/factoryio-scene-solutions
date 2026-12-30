# Tests: Elevator (Advanced)

Done on 2026-12-30 in Factory I/O 2.5.10 with S7-PLCSIM Advanced. Buttons, and sensors that had to be stuck, were set by a script through the Factory I/O web API, not by hand.

| No | Action | Expected | Result |
|---|---|---|---|
| 1 | Press Start on an empty scene. | A box goes on the platform and up to floor 1, 2 and 3. | PASS |
| 2 | Look into the box at the exit. | Three parts, one from each floor. | PASS. 3 boxes with 3 parts each. For one box I also looked into it with the camera from above. |
| 3 | Let a floor have no part. | The elevator waits at this floor. No fault. | PASS. The part sensor of floor 2 was held by the script. |
| 4 | Press Stop in the middle of a movement, wait 3 s, press Start. | Everything stops at once and holds its position. After Start the cycle goes on and no part is lost. | PASS |
| 5 | Press E-stop, release it, wait 3 s. | The scene stops. Releasing the E-stop does not start anything. Start is needed. | PASS |
| 6 | Stop between two floors, press Reset, then Start. | Reset does not move the elevator. After Start it goes to a safe position first. | PASS |
| 7 | Hold the box half on the platform. | Fault with the number of the waiting step. Reset and Start continue. | PASS. Fault 300. |
