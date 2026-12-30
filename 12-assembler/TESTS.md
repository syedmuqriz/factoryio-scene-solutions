# Tests: Assembler

Done on 2026-12-30 in Factory I/O 2.5.10 with S7-PLCSIM Advanced. Buttons, and sensors that had to be stuck, were set by a script through the Factory I/O web API, not by hand.

| No | Action | Expected | Result |
|---|---|---|---|
| 1 | Press Start and watch five parts. | Every base leaves with one lid, the counter goes to 5. | PASS. Counter 5, five parts at the exit sensor. |
| 2 | Let lids arrive later than bases. | The station waits. No fault. | PASS. The lid emitter was switched off by the script for 15 s and longer. |
| 3 | Press Stop in the middle of a movement, wait 3 s, press Start. | Everything stops at once and holds its position. After Start the cycle goes on and no part is lost. | PASS. Stopped while the arm carried a lid. |
| 4 | Press E-stop, release it, wait 3 s. | The scene stops. Releasing the E-stop does not start anything. Start is needed. | PASS. Stopped after the lid was put on. |
| 5 | Stop while the arm carries a lid, press Reset, then Start. | Arm, clamps and cup do not change on Reset. Work goes on after Start. | PASS |
| 6 | Hold a lid so that its clamp cannot close. | Fault 91. Reset and Start continue. | PASS. The signal of the lid clamp was held off by the script, fault 91. |
| 7 | Take the lid off the arm. | Fault 90. Reset and Start continue. | PASS. The gripper sensor was held off by the script, fault 90. |
