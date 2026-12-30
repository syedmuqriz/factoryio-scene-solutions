# Tests: Assembler (Analog)

Done on 2026-12-30 in Factory I/O 2.5.10 with S7-PLCSIM Advanced. Buttons, and sensors that had to be stuck, were set by a script through the Factory I/O web API, not by hand.

| No | Action | Expected | Result |
|---|---|---|---|
| 1 | Press Start and watch five parts. | Every base leaves with one lid. | PASS |
| 2 | Let lids arrive later than bases. | The station waits. No fault. | PASS. The lid sensor was held off by the script. |
| 3 | Press Stop in the middle of a movement, wait 3 s, press Start. | Everything stops at once and holds its position. After Start the cycle goes on and no part is lost. | PASS. The arm swings about 0.5 V past the point and then stands still. |
| 4 | Press E-stop, release it, wait 3 s. | The scene stops. Releasing the E-stop does not start anything. Start is needed. | PASS |
| 5 | Stop while the arm carries a lid, press Reset, then Start. | Reset does not move an axis and does not drop the lid. | PASS |
| 6 | Take the lid off the arm. | Fault 91. Reset and Start continue. | PASS. The gripper sensor was held off by the script, fault 91. |
| 7 | Hold a finished base over the blade. | Fault with the number of the waiting step. Reset and Start continue. | PASS. The exit sensor was held on by the script, fault 140. |
