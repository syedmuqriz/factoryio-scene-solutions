# Tests: Sorting by Height (Basic)

Done on 2026-12-30 in Factory I/O 2.5.10 with S7-PLCSIM Advanced. Buttons, and sensors that had to be stuck, were set by a script through the Factory I/O web API, not by hand.

| No | Action | Expected | Result |
|---|---|---|---|
| 1 | Press Start and watch four low loads. | All go left. | PASS |
| 2 | Watch four high loads. | All go right. | PASS |
| 3 | Press Stop in the middle of a movement, wait 3 s, press Start. | Everything stops at once and holds its position. After Start the cycle goes on and no part is lost. | PASS. Stopped while the chains moved a pallet. |
| 4 | Press E-stop, release it, wait 3 s. | The scene stops. Releasing the E-stop does not start anything. Start is needed. | PASS. Also tested with the selector away from Auto. |
| 5 | Stop with a pallet on the transfer, press Reset, then Start. | The pallet goes left, then normal work. | PASS |
| 6 | Hold a pallet on the transfer. | Fault 20. Reset and Start continue. | PASS. Both side sensors were held off by the script, fault 20. |
| 7 | Watch ten pallets. | The counter is the same as the real number. | PASS. 14 pallets (4 low, 10 high), counter 14. |

Known problem:

- In the first test round one pallet got stuck in the light array. The scene stopped with fault 10, as it should. I did not find the reason. It did not come back in the repeat (14 pallets, all tests PASS) or in a long run of 7 minutes (59 pallets, 38 stops, 0 wrong). If it happens: remove the pallet, Reset, Start.
