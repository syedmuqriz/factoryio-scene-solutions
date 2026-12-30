# Tests: Palletizer

Done on 2026-12-30 in Factory I/O 2.5.10 with S7-PLCSIM Advanced. Buttons, and sensors that had to be stuck, were set by a script through the Factory I/O web API, not by hand.

| No | Action | Expected | Result |
|---|---|---|---|
| 1 | Press Start on an empty scene. | A pallet comes in and goes up. | PASS |
| 2 | Watch the first layer. | All rows are pushed on the plate, then the layer falls on the pallet in one piece. | PASS. 3 rows with 2 boxes. |
| 3 | Watch a full pallet. | Three layers, then the pallet goes down and leaves. The counter goes up. | PASS. Two full pallets with 3 layers each. |
| 4 | Press Stop in the middle of a movement, wait 3 s, press Start. | Everything stops at once and holds its position. After Start the cycle goes on and no part is lost. | PASS. Stopped while pushing and while the elevator moved. The elevator finishes its small step. |
| 5 | Press E-stop, release it, wait 3 s. | The scene stops. Releasing the E-stop does not start anything. Start is needed. | PASS. E-stop with the plate open. The pallet after these three stops was looked at: 3 straight layers. |
| 6 | Stop with boxes on the plate, press Reset, then Start. | The plate stays closed. The layer is finished and no box is missing. | PASS |
| 7 | Hold a box in the entry beam for 5 s. | Fault 91. Reset and Start continue. | PASS. The script held the box feeder with a box in the beam, fault 91. |
