# Tests: 4 - Queue of Items (Counters)

Done on 2026-12-30 in Factory I/O 2.5.10 with S7-PLCSIM Advanced. Buttons, and sensors that had to be stuck, were set by a script through the Factory I/O web API, not by hand.

| No | Action | Expected | Result |
|---|---|---|---|
| 1 | Run the scene on an empty conveyor. | Purge for about 10 s, then the first box comes in. | PASS. Purge took 10 s. |
| 2 | Watch the loading. | The buffer moves one box length for each box. Exactly three boxes are loaded, box four waits. | PASS. Count 3, then the entry conveyor stopped. |
| 3 | Watch the unloading. | All three boxes leave, the count goes from 3 to 0, then loading starts again. | PASS |
| 4 | Stop the scene with two boxes inside, then run it again. | The buffer empties first, then a new cycle with three boxes starts. | PASS. Factory I/O removes the boxes at a scene stop. The purge ran again and the next batch had 3 boxes. |
| 5 | Hold a box in the exit beam for more than 5 s. | Both conveyors stop (jam memory on). | PASS. The exit beam was set to blocked by the script. Both conveyors stopped after 5 s. |
| 6 | Remove the box, stop and run the scene. | The jam is cleared and the cycle starts. | PASS |
| 7 | Let five full cycles run. | Always three boxes, no wrong count. | PASS. More than five cycles, always 3 boxes. |
