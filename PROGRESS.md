# Progress

All 21 scenes are finished. This page shows the state of each scene.

| No | Scene | Compiles with 0 errors | Live tests | Demo clip |
|---|---|---|---|---|
| 01 | 1 - From A to B | yes | No test list | yes |
| 02 | 2 - From A to B (Set and Reset) | yes | No test list | yes |
| 03 | 3 - Filling Tank (Timers) | yes | 7 passed | yes |
| 04 | 4 - Queue of Items (Counters) | yes | 7 passed | yes |
| 05 | Buffer Station | yes | 7 passed | yes |
| 06 | Converge Station | yes | 7 passed | yes |
| 07 | Separating Station | yes | 7 passed | yes |
| 08 | Sorting by Height (Basic) | yes | 7 passed | yes |
| 09 | Sorting by Weight | yes | 7 passed | yes |
| 10 | Pick & Place (Basic) | yes | 7 passed | yes |
| 11 | Elevator (Basic) | yes | 7 passed | yes |
| 12 | Assembler | yes | 7 passed | yes |
| 13 | Sorting Station | yes | 7 passed | yes |
| 14 | Sorting by Height (Advanced) | yes | 7 passed | yes |
| 15 | Elevator (Advanced) | yes | 7 passed | yes |
| 16 | Pick & Place XYZ | yes | 7 passed | yes |
| 17 | Assembler (Analog) | yes | 7 passed | yes |
| 18 | Level Control | yes | 7 passed | yes |
| 19 | Palletizer | yes | 7 passed | yes |
| 20 | Production Line | yes | 6 passed | yes |
| 21 | Automated Warehouse | yes | 8 passed | yes |

## Choices for all scenes

- One TIA Portal V16 project for each scene. The scenes do not share a PLC program.
- CPU 1516-3 PN/DP, name `PLC_1`, simulated with S7-PLCSIM Advanced.
- Inputs start at `%I50.0`, outputs at `%Q0.0`, analog values at `%ID100` and `%QD100`.
- Factory I/O numbers only scenes 1 to 4. The numbers 05 to 21 are the order of this repo.
- Demo clips are 30 s or shorter. Longer cycles play faster, and the scene README gives the speed.

## Open points

- Scene 02: the comments of the tags `Conveyor` and `FIO_Running` are swapped in the tag table.
- Scene 08: one pallet jam in the first run has no known cause. It did not come back in the later tests.
- Scene 18: fault 30 (error of the PID block) could not be made by a test.
