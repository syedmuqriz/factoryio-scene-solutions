# Tests: Pick & Place (Basic)

Done on 2026-12-30 in Factory I/O 2.5.10 with S7-PLCSIM Advanced. Buttons, and sensors that had to be stuck, were set by a script through the Factory I/O web API, not by hand.

| No | Action | Expected | Result |
|---|---|---|---|
| 1 | Press Start and watch five items. | Every item is picked and placed, the counter goes to 5. | PASS. Ten items, counter 10, ten items seen at the exit sensor. |
| 2 | Watch high and low items. | The gripper stops at the top of the item both times. | PASS |
| 3 | Press Stop in the middle of a movement, wait 3 s, press Start. | Everything stops at once and holds its position. After Start the cycle goes on and no part is lost. | PASS. Stopped while the arm carried an item. |
| 4 | Press E-stop, release it, wait 3 s. | The scene stops. Releasing the E-stop does not start anything. Start is needed. | PASS. Also with an item on the arm. |
| 5 | Stop while the arm carries an item, press Reset, then Start. | Reset does not move the arm and does not drop the item. After Start the item is placed first. | PASS |
| 6 | Take the item off the arm. | Fault 90. Reset and Start continue. | PASS. The gripper sensor was held off by the script, fault 90. |
| 7 | Keep the exit place occupied. | The arm waits up. No fault. | PASS. The exit sensor was held on by the script for 20 s. |
