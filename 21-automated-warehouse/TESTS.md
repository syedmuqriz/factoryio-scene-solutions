# Tests: Automated Warehouse

Done on 2026-12-30 in Factory I/O 2.5.10 with S7-PLCSIM Advanced. Buttons, and sensors that had to be stuck, were set by a script through the Factory I/O web API, not by hand.

| No | Action | Expected | Result |
|---|---|---|---|
| 1 | Press Start on an empty rack. | Pallets go to cell 1, 2, 3 and so on up to `Capacity`. | PASS. Pallets went to cell 1, 2, 3, 4, 5, 6. |
| 2 | Watch after the last cell is filled. | The pallets come out in the same order. | PASS. They came out in the same order, 1 to 6. |
| 3 | Watch the forks. | They move out only when the crane stands still. | PASS |
| 4 | Press Stop in the middle of a movement, wait 3 s, press Start. | Everything stops at once and holds its position. After Start the cycle goes on and no part is lost. | PASS. Stopped while the crane, the lift and the forks moved. The heavy crane needs about 1.3 s to brake. A small lift or fork movement is finished. |
| 5 | Press E-stop, release it, wait 3 s. | The scene stops. Releasing the E-stop does not start anything. Start is needed. | PASS |
| 6 | Stop with a pallet on the forks, press Reset, then Start. | Reset does not move crane, forks or lift. After Start this pallet goes out first over the unload conveyor. | PASS |
| 7 | Block the exit beam for 15 s. | Fault 91. Reset and Start continue. | PASS |
| 8 | Reset the scene, hold Reset for 3 s while stopped, then Start. | The stock numbers are 0 and storing starts at cell 1. | PASS |
