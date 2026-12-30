# Tests: Sorting by Height (Advanced)

Done on 2026-12-30 in Factory I/O 2.5.10 with S7-PLCSIM Advanced. Buttons, and sensors that had to be stuck, were set by a script through the Factory I/O web API, not by hand.

| No | Action | Expected | Result |
|---|---|---|---|
| 1 | Press Start and watch four low loads. | All go left. | PASS |
| 2 | Watch four high loads. | All go right. | PASS. The loads were compared with the light beams. |
| 3 | Press Stop in the middle of a movement, wait 3 s, press Start. | Everything stops at once and holds its position. After Start the cycle goes on and no part is lost. | PASS. Stopped while the table turned. |
| 4 | Press E-stop, release it, wait 3 s. | The scene stops. Releasing the E-stop does not start anything. Start is needed. | PASS |
| 5 | Stop while the table turns, press Reset, then Start. | The table does not turn on Reset. After Start the pallet leaves the table and work goes on. | PASS |
| 6 | Hold a pallet on the table. | Fault with the number of the waiting step. Reset and Start continue. | PASS. The two side sensors were held off by the script, fault 50. |
| 7 | Block a side exit for 10 s. | Fault 92. Reset and Start continue. | PASS. The left exit sensor was held on by the script, fault 92. |
