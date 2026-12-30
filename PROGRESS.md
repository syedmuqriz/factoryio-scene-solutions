# Progress

Read this file first in a new session. Continue from the next open step.

**Now:** All scenes 03 to 21 are built, tested, recorded and pushed.
**Next:** nothing open. See the open points below.

| No | Scene | Designed | Built | Compiled | Tested | Recorded | Pushed |
|---|---|---|---|---|---|---|---|
| 01 | 1 - From A to B | yes | yes | not checked in this job | not checked in this job | yes | yes |
| 02 | 2 - From A to B (Set and Reset) | yes | yes | not checked in this job | not checked in this job | yes | yes |
| 03 | 3 - Filling Tank (Timers) | yes | yes | yes | yes | yes | yes |
| 04 | 4 - Queue of Items (Counters) | yes | yes | yes | yes | yes | yes |
| 05 | Buffer Station | yes | yes | yes | yes | yes | yes |
| 06 | Converge Station | yes | yes | yes | yes | yes | yes |
| 07 | Separating Station | yes | yes | yes | yes | yes | yes |
| 08 | Sorting by Height (Basic) | yes | yes | yes | yes | yes | yes |
| 09 | Sorting by Weight | yes | yes | yes | yes | yes | yes |
| 10 | Pick & Place (Basic) | yes | yes | yes | yes | yes | yes |
| 11 | Elevator (Basic) | yes | yes | yes | yes | yes | yes |
| 12 | Assembler | yes | yes | yes | yes | yes | yes |
| 13 | Sorting Station | yes | yes | yes | yes | yes | yes |
| 14 | Sorting by Height (Advanced) | yes | yes | yes | yes | yes | yes |
| 15 | Elevator (Advanced) | yes | yes | yes | yes | yes | yes |
| 16 | Pick & Place XYZ | yes | yes | yes | yes | yes | yes |
| 17 | Assembler (Analog) | yes | yes | yes | yes | yes | yes |
| 18 | Level Control | yes | yes | yes | yes | yes | yes |
| 19 | Palletizer | yes | yes | yes | yes | yes | yes |
| 20 | Production Line | yes | yes | yes | yes | yes | yes |
| 21 | Automated Warehouse | yes | yes | yes | yes | yes | yes |

## Pattern of scenes 01 and 02

1. One TIA V16 project per scene. The scenes do not share a PLC program.
2. CPU 1516-3 PN/DP, firmware V2.8, name `PLC_1`, IP 192.168.0.30. S7-PLCSIM Advanced.
3. All logic is in `Main` [OB1], in LAD. No FB and no DB.
4. One job per network, with a title and a short comment.
5. Tags are in the default tag table. Names follow the scene, with a comment on what TRUE means.
6. Inputs start at `%I50.0`, outputs at `%Q0.0`. The last input is `FIO_Running`.
7. Scene 02 uses S and R on the output. The reset networks come last, so reset wins.
8. Folder: `src/` tag table, `tia/` archive, `docs/demo.gif`, `README.md`. GIF and zap16 use Git LFS.
9. README order: Objective, Difficulty, Software, I/O Map, Logic (as text), Demo, How to Run, Status.
10. No block exports, PROCESS.md or TESTS.md in 01 and 02. These are new from scene 03.

## Choices

- 2026-12-30: The folder numbers of this repo stay (03 to 21). Factory I/O gives no numbers after scene 4.
- 2026-12-30: Tags and driver map were read from the installed template files. The originals were not changed.
- 2026-12-30: Untested scenes go on a local branch `build-scenes`. Only passed scenes go to `main`, because a push of `main` would send every commit on it.

## Open points

- Scene 02 tag table: the comments of `Conveyor` and `FIO_Running` are swapped.
- Scene 08: one pallet jam in the first run has no known cause. Not seen again in the later tests.
- 2026-12-31: Demo GIFs are 30 s or shorter. Longer cycles play faster, the README of the scene gives the speed.
