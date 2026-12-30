# Tests: Production Line

Done on 2026-12-30 in Factory I/O 2.5.10 with S7-PLCSIM Advanced. Buttons, and sensors that had to be stuck, were set by a script through the Factory I/O web API, not by hand.

| No | Action | Expected | Result |
|---|---|---|---|
| 1 | Run the scene. | Both centers start and take raw parts. | PASS |
| 2 | Look at the parts. | One center makes lids, the other makes bases. | PASS. A lid and a base were seen side by side on the common conveyor. |
| 3 | Watch the common conveyor for 2 minutes. | Lids and bases do not hit each other. | PASS. The script let both parts leave at the same moment. They passed one after the other. |
| 4 | Compare the counters with the parts. | Both displays are right. | PASS. Beam and display: 4 lids, 4 bases. |
| 5 | Stop the scene while both centers work, then run it again. | Work goes on, no center is stuck. | PASS. Run again starts with an empty scene and both centers work. |
| 6 | Block the exit of one center for 10 s. | This center stops with fault 12 or 22. The other goes on. | PASS. Fault 12 and fault 22, both sides tested. |
