# Tests: Elevator (Basic)

Done on 2026-12-30 in Factory I/O 2.5.10 with S7-PLCSIM Advanced. Buttons, and sensors that had to be stuck, were set by a script through the Factory I/O web API, not by hand.

| No | Action | Expected | Result |
|---|---|---|---|
| 1 | Press Start on an empty scene. | Pallets go to level 0, 1 and 2 in turn. | PASS |
| 2 | Watch the right elevator. | It takes a pallet from every level and brings it to the exit. | PASS |
| 3 | Watch both elevators for 3 minutes. | No pallet stands on an edge while an elevator moves. | PASS. Checked by the script in every scan of the test: no elevator moved while an edge beam was blocked. |
| 4 | Press Stop in the middle of a movement, wait 3 s, press Start. | Everything stops at once and holds its position. After Start the cycle goes on and no part is lost. | PASS. Stopped while the left elevator moved up. |
| 5 | Press E-stop, release it, wait 3 s. | The scene stops. Releasing the E-stop does not start anything. Start is needed. | PASS |
| 6 | Stop with a pallet half on a platform, press Reset, then Start. | The pallet rolls fully on or off before the elevator moves. | PASS. Reset and Start with a pallet half on a level. |
| 7 | Block the exit beam for 15 s. | Fault 90. Reset and Start continue. | PASS. The exit beam was held blocked by the script, fault 90. |
