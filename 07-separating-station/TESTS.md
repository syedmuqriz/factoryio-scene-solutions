# Tests: Separating Station

Done on 2026-12-30 in Factory I/O 2.5.10 with S7-PLCSIM Advanced. Buttons, and sensors that had to be stuck, were set by a script through the Factory I/O web API, not by hand.

| No | Action | Expected | Result |
|---|---|---|---|
| 1 | Press Start and watch four blue parts. | All go to lane 1. | PASS |
| 2 | Watch four green parts. | All go to lane 2. | PASS |
| 3 | Watch mixed parts for 2 minutes. | No part goes to the wrong lane, no part is lost. | PASS. 24 parts in the long run, 0 wrong. |
| 4 | Press Stop in the middle of a movement, wait 3 s, press Start. | Everything stops at once and holds its position. After Start the cycle goes on and no part is lost. | PASS. Stopped while the pusher was out. It held its position. |
| 5 | Press E-stop, release it, wait 3 s. | The scene stops. Releasing the E-stop does not start anything. Start is needed. | PASS |
| 6 | Stop with a part in front of a pusher, press Reset, then Start. | Pushers do not move on Reset. After Start the way is cleared and work goes on. | PASS. Stopped while pusher 2 was out. Reset did not move it. |
| 7 | Hold a part on the way to the pusher. | Fault with the number of the waiting step. Reset and Start continue. | PASS. The front limit of pusher 1 was held off by the script, fault 140. |
