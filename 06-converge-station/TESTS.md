# Tests: Converge Station

Done on 2026-12-30 in Factory I/O 2.5.10 with S7-PLCSIM Advanced. Buttons, and sensors that had to be stuck, were set by a script through the Factory I/O web API, not by hand.

| No | Action | Expected | Result |
|---|---|---|---|
| 1 | Press Start with pallets on both lanes. | The lanes take turns. No two pallets are on the transfers together. | PASS. Order was 1, 2, 1, 2, 1, 2. |
| 2 | Let only lane 1 have pallets. | Lane 1 runs again and again without waiting for lane 2. | PASS. The emitter of lane 2 was switched off. |
| 3 | Watch a pallet of lane 2. | Rollers stop, chains lift and carry it to transfer 1, then rollers take it out. | PASS. Rollers and chains of one transfer were never on together. |
| 4 | Press Stop in the middle of a movement, wait 3 s, press Start. | Everything stops at once and holds its position. After Start the cycle goes on and no part is lost. | PASS |
| 5 | Press E-stop, release it, wait 3 s. | The scene stops. Releasing the E-stop does not start anything. Start is needed. | PASS |
| 6 | Stop with a pallet on a transfer, press Reset, then Start. | This pallet leaves first, then normal work. | PASS. The pallet was on the chains. It left first, then normal work. |
| 7 | Hold a pallet on a transfer for more than 20 s. | Fault 10 or 20. Reset and Start continue. | PASS. The exit sensor was set to stuck by the script, fault 10 after 20 s. |
