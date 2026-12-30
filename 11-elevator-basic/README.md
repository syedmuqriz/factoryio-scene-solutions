# Elevator (Basic)

## Objective

Move pallets over three levels with two elevators.

Lesson: Two step sequences that work at the same time.

## Difficulty

Intermediate

## Software

- TIA Portal V16
- SIMATIC S7-1500 (software controller target in simulation)
- S7-PLCSIM Advanced, over the Siemens PLCSIM Virtual Ethernet Adapter
- Factory I/O
- Factory I/O driver: Siemens S7-1200/1500

## I/O Map

| Tag | Address | Type | Description |
|---|---|---|---|
| At entry | `%I50.0` | Input | Retroreflective sensor. TRUE when beam clear, FALSE when item detected. |
| At entry left | `%I50.1` | Input | Platform sensor of the left elevator, entry side. Meaning of TRUE is set by PlatformTrueIsClear in the DB. |
| At exit left | `%I50.2` | Input | Platform sensor of the left elevator, exit side. Meaning of TRUE is set by PlatformTrueIsClear in the DB. |
| At entry 0 | `%I50.3` | Input | Retroreflective sensor. TRUE when beam clear, FALSE when item detected. |
| At exit 0 | `%I50.4` | Input | Retroreflective sensor. TRUE when beam clear, FALSE when item detected. |
| At entry right | `%I50.5` | Input | Platform sensor of the right elevator, entry side. Meaning of TRUE is set by PlatformTrueIsClear in the DB. |
| At exit right | `%I50.6` | Input | Platform sensor of the right elevator, exit side. Meaning of TRUE is set by PlatformTrueIsClear in the DB. |
| At exit | `%I50.7` | Input | Retroreflective sensor. TRUE when beam clear, FALSE when item detected. |
| At entry 1 | `%I51.0` | Input | Retroreflective sensor. TRUE when beam clear, FALSE when item detected. |
| At exit 1 | `%I51.1` | Input | Retroreflective sensor. TRUE when beam clear, FALSE when item detected. |
| At entry 2 | `%I51.2` | Input | Retroreflective sensor. TRUE when beam clear, FALSE when item detected. |
| At exit 2 | `%I51.3` | Input | Retroreflective sensor. TRUE when beam clear, FALSE when item detected. |
| At left low 0 | `%I51.4` | Input | Inductive sensor. TRUE when the elevator platform is in front of it. |
| At left high 0 | `%I51.5` | Input | Inductive sensor. TRUE when the elevator platform is in front of it. |
| At left low 1 | `%I51.6` | Input | Inductive sensor. TRUE when the elevator platform is in front of it. |
| At left high 1 | `%I51.7` | Input | Inductive sensor. TRUE when the elevator platform is in front of it. |
| At left low 2 | `%I52.0` | Input | Inductive sensor. TRUE when the elevator platform is in front of it. |
| At left high 2 | `%I52.1` | Input | Inductive sensor. TRUE when the elevator platform is in front of it. |
| At right low 0 | `%I52.2` | Input | Inductive sensor. TRUE when the elevator platform is in front of it. |
| At right high 0 | `%I52.3` | Input | Inductive sensor. TRUE when the elevator platform is in front of it. |
| At right low 1 | `%I52.4` | Input | Inductive sensor. TRUE when the elevator platform is in front of it. |
| At right high 1 | `%I52.5` | Input | Inductive sensor. TRUE when the elevator platform is in front of it. |
| At right low 2 | `%I52.6` | Input | Inductive sensor. TRUE when the elevator platform is in front of it. |
| At right high 2 | `%I52.7` | Input | Inductive sensor. TRUE when the elevator platform is in front of it. |
| Start | `%I53.0` | Input | Push button, NO. TRUE while pressed. |
| Reset | `%I53.1` | Input | Push button, NO. TRUE while pressed. |
| Stop | `%I53.2` | Input | Push button, NC. TRUE when not pressed, FALSE when pressed. |
| Emergency stop | `%I53.3` | Input | Emergency stop, NC. TRUE when not pressed, FALSE when pressed. |
| Auto | `%I53.4` | Input | Selector. TRUE in position Auto. |
| FIO_Running | `%I53.5` | Input | Factory I/O status. TRUE while the simulation runs. |
| Entry conveyor | `%Q0.0` | Output | Conveyor motor. TRUE runs the conveyor. |
| Unload left | `%Q0.1` | Output | Rollers of the left elevator backward. Not used. |
| Load left | `%Q0.2` | Output | Rollers of the left elevator forward, in and out. |
| Conveyor 0 | `%Q0.3` | Output | Conveyor motor. TRUE runs the conveyor. |
| Unload right | `%Q0.4` | Output | Rollers of the right elevator backward. Not used. |
| Load right | `%Q0.5` | Output | Rollers of the right elevator forward, in and out. |
| Exit conveyor | `%Q0.6` | Output | Conveyor motor. TRUE runs the conveyor. |
| Left up | `%Q0.7` | Output | Left elevator up. |
| Left slow | `%Q1.0` | Output | Left elevator slow speed, 20 percent. |
| Left down | `%Q1.1` | Output | Left elevator down. |
| Right up | `%Q1.2` | Output | Right elevator up. |
| Right slow | `%Q1.3` | Output | Right elevator slow speed, 20 percent. |
| Right down | `%Q1.4` | Output | Right elevator down. |
| Conveyor 1 | `%Q1.5` | Output | Conveyor motor. TRUE runs the conveyor. |
| Conveyor 2 | `%Q1.6` | Output | Conveyor motor. TRUE runs the conveyor. |
| Left warning | `%Q1.7` | Output | Light. TRUE switches it on. |
| Right warning | `%Q2.0` | Output | Light. TRUE switches it on. |
| Green 0 | `%Q2.1` | Output | Stack light level 0, green = free. |
| Yellow 0 | `%Q2.2` | Output | Stack light level 0, yellow = pallet on the level. |
| Red 0 | `%Q2.3` | Output | Stack light level 0, red = fault. |
| B green | `%Q2.4` | Output | Stack light level 1, green = free. |
| B yellow | `%Q2.5` | Output | Stack light level 1, yellow = pallet on the level. |
| B red | `%Q2.6` | Output | Stack light level 1, red = fault. |
| C green | `%Q2.7` | Output | Stack light level 2, green = free. |
| C yellow | `%Q3.0` | Output | Stack light level 2, yellow = pallet on the level. |
| C red | `%Q3.1` | Output | Stack light level 2, red = fault. |
| Start light | `%Q3.2` | Output | Button light. TRUE switches it on. |
| Reset light | `%Q3.3` | Output | Button light. TRUE switches it on. |
| Stop light | `%Q3.4` | Output | Button light. TRUE switches it on. |

Full tag table: [`src/PLC_Tags.xlsx`](src/PLC_Tags.xlsx).

## Sequence

Left elevator:

| Step | Name | What happens | Next |
|---|---|---|---|
| 0 | Wait for Start | Scene is running. | Go to step 10. |
| 10 | Clear the levels | The level conveyors run for 11 s. A pallet between platform and level rolls onto the level. | Go to step 15 when no entry beam is blocked. |
| 15 | Down to level 0 | The left elevator moves down. | Go to step 20 at the lower sensor of level 0. |
| 20 | Wait for a pallet | A pallet is on the platform: go to step 40. A pallet waits at the entry: go to step 30. | The entry beam is NC, blocked is FALSE. |
| 30 | Load the platform | Entry conveyor and platform rollers run. | Go to step 40 when the pallet is at the exit side for 0.3 s. |
| 40 | Choose a free level | Look at one level in each cycle. | Free: take it and go to step 50. In use: look at the next one. |
| 50 | Up to the level | The elevator moves up, slow after the lower sensor. | Go to step 60 at the upper sensor. Level 0 needs no movement. |
| 60 | Pallet to the level | Platform rollers and level conveyor run. | Go to step 65 when the entry beam of the level is blocked. |
| 65 | Pallet leaves the edge | Platform rollers and level conveyor run. | Go to step 70 when platform and edge are clear for 0.5 s. |
| 70 | Down to level 0 | The elevator moves down, slow after the upper sensor. | Go to step 20 at the lower sensor of level 0. |

Right elevator:

| Step | Name | What happens | Next |
|---|---|---|---|
| 0 | Wait for Start | Scene is running. | Go to step 10. |
| 10 | Clear the edge | A pallet is only at the entry side: roll it fully onto the platform. | Go to step 15 when it is at the exit side, or nothing is at the entry side. |
| 15 | Down to level 0 | The right elevator moves down. | Go to step 20 at the lower sensor of level 0. |
| 20 | Look for a pallet | A pallet is on the platform: go to step 60. Else look at one level in each cycle. | A pallet waits there: take the level and go to step 30. |
| 30 | Up to the level | The elevator moves up, slow after the lower sensor. | Go to step 40 at the upper sensor. Level 0 needs no movement. |
| 40 | Pallet to the platform | Level conveyor and platform rollers run. | Go to step 50 when the pallet is at the exit side and the level exit is clear for 0.5 s. |
| 50 | Down to level 0 | The elevator moves down, slow after the upper sensor. | Go to step 60 at the lower sensor of level 0. |
| 60 | Pallet to the exit | Platform rollers and exit conveyor run. | Go to step 20 when the platform is clear for 0.5 s. |

## Interlocks

- An elevator moves only when no pallet is on the edge of the platform.
- The end sensor also stops the motor direct.
- A pallet waits on its level until the right elevator is there.

## Faults

| Code | Cause | What to do |
|---|---|---|
| 100 + step | A movement of the left elevator took too long | Free the pallet, Reset, Start |
| 200 + step | A movement of the right elevator took too long | Free the pallet, Reset, Start |
| 90 | The exit beam is blocked for 15 s | Free the exit, Reset, Start |

## Stop, restart and reset

- Stop, E-stop, the selector in Manual, a fault or a stopped simulation end the run. A new Start press is always needed.
- Machine parts hold their position during a stop. Nothing falls and nothing moves by itself.
- Reset works only while the scene is stopped. It clears the fault and the sequence, but it never moves a machine part.
- After a reset the scene first looks for parts that are still inside and clears them.

## Settings

These values are in `DB_ElevatorBasic`. They can be changed online.

| Name | Start value | Meaning |
|---|---|---|
| `PlatformTrueIsClear` | true | Platform sensors: TRUE = beam clear. FALSE = pallet detected. |
| `T_StepLimit` | T#25S | Longest time for a movement |

## Logic

`Main` [OB1] calls `FB_ElevatorBasic` with the instance `DB_ElevatorBasic`. All tags are connected at this call.

Block exports: [`src/`](src/).

```
Network 1: Start and stop
// Start button pressed. Stop and E-stop are NC and healthy, selector in Auto, no fault.
// Set the run memory. Any stop condition resets it.
// The reset is after the set, so stop always wins. A new Start press is needed after every stop.

----- [ R_TRIG "R_Start", CLK = "Start" ]
["Stop"] ----- ["EmergencyStop"] ----- ["Auto"] ----- ["FIORunning"] ----- ( "tOK" )
["R_Start.Q"] ----- ["tOK"] ----- [/"sFault"] ----- ( S "sRun" )
( [/"tOK"]  OR  ["sFault"] ) ----- ( R "sRun" )

Network 2: Reset request
// Reset button pressed while stopped, or the simulation is off.
// Make one reset signal for the whole block.
// Reset never starts a motion. It clears the memories at the end of the block.

( ["Reset"] ----- [/"sRun"]  OR  [/"FIORunning"] ) ----- ( "tReset" )

Network 3: Read the platform sensors
// Every cycle.
// Make signals that are on when a pallet is there. PlatformTrueIsClear turns the meaning.
// All other networks use only these signals.

( [/"AtEntryLeft"] ----- ["PlatformTrueIsClear"]  OR  ["AtEntryLeft"] ----- [/"PlatformTrueIsClear"] ) ----- ( "tInL" )
( [/"AtExitLeft"] ----- ["PlatformTrueIsClear"]  OR  ["AtExitLeft"] ----- [/"PlatformTrueIsClear"] ) ----- ( "tOutL" )
( [/"AtEntryRight"] ----- ["PlatformTrueIsClear"]  OR  ["AtEntryRight"] ----- [/"PlatformTrueIsClear"] ) ----- ( "tInR" )
( [/"AtExitRight"] ----- ["PlatformTrueIsClear"]  OR  ["AtExitRight"] ----- [/"PlatformTrueIsClear"] ) ----- ( "tOutR" )
["AtEntry0"] ----- ["AtEntry1"] ----- ["AtEntry2"] ----- ( "tEntryClear" )

Network 4: Pallets on the levels
// A beam at the entry or exit of a level is blocked (FALSE).
// Remember that the level is in use.
// After a reset the sensors find the pallets that are still inside.

["sRun"] ----- ( [/"AtEntry0"]  OR  [/"AtExit0"] ) ----- ( S "sOn0" )
["sRun"] ----- ( [/"AtEntry1"]  OR  [/"AtExit1"] ) ----- ( S "sOn1" )
["sRun"] ----- ( [/"AtEntry2"]  OR  [/"AtExit2"] ) ----- ( S "sOn2" )

Network 5: Target sensors left elevator
// Every cycle.
// Select the two sensors of the target level.
// Going up, the lower sensor comes first (slow), then the upper sensor (stop).

( ["sLevelL" == 1] ----- ["AtLeftHigh1"]  OR  ["sLevelL" == 2] ----- ["AtLeftHigh2"] ) ----- ( "tHighL" )
( ["sLevelL" == 1] ----- ["AtLeftLow1"]  OR  ["sLevelL" == 2] ----- ["AtLeftLow2"] ) ----- ( "tLowL" )

Network 6: Time and step copy left
// The scene runs and the step did not change.
// Measure the time in the step. Then copy the step for the sequence.
// Only one step change is possible in one cycle.

["sRun"] ----- ["sStepL" == "sLastL"] ----- [ TON "T_StepL", PT = "T_StepLimit" ]
----- [ MOVE "sStepL" -> "sLastL" ]
----- [ MOVE "sStepL" -> "tStepL" ]
( ["tStepL" == 10]  OR  ["tStepL" == 15]  OR  ["tStepL" == 30]  OR  ["tStepL" == 50]  OR  ["tStepL" == 60]  OR  ["tStepL" == 65]  OR  ["tStepL" == 70] ) ----- ( "tWatchL" )

Network 7: Left step 0: Wait for Start
// Scene is running.
// Go to step 10.
// After a reset or a PLC start the sequence begins here.

["tStepL" == 0] ----- ["sRun"] ----- [ MOVE 10 -> "sStepL" ]

Network 8: Left step 10: Clear the levels
// The level conveyors run for 11 s. A pallet between platform and level rolls onto the level.
// Go to step 15 when no entry beam is blocked.
// The elevator must not move with a pallet on the edge.

["tStepL" == 10] ----- ["sRun"] ----- ["T_StepL.ET" >= T#11S] ----- ["tEntryClear"] ----- [ MOVE 15 -> "sStepL" ]

Network 9: Left step 15: Down to level 0
// The left elevator moves down.
// Go to step 20 at the lower sensor of level 0.
// Level 0 is the loading level.

["tStepL" == 15] ----- ["sRun"] ----- ["AtLeftLow0"] ----- [ MOVE 20 -> "sStepL" ]

Network 10: Left step 20: Wait for a pallet
// A pallet is on the platform: go to step 40. A pallet waits at the entry: go to step 30.
// The entry beam is NC, blocked is FALSE.
// A pallet from before a restart is used first.

["tStepL" == 20] ----- ["sRun"] ----- ["tOutL"] ----- [ MOVE 40 -> "sStepL" ]
["tStepL" == 20] ----- ["sRun"] ----- [/"tOutL"] ----- [/"AtEntry"] ----- [ MOVE 30 -> "sStepL" ]

Network 11: Left step 30: Load the platform
// Entry conveyor and platform rollers run.
// Go to step 40 when the pallet is at the exit side for 0.3 s.
// The pallet is then fully on the platform.

["tStepL" == 30] ----- ["sRun"] ----- ["T_RestL.Q"] ----- [ MOVE 40 -> "sStepL" ]

Network 12: Left step 40: Choose a free level
// Look at one level in each cycle.
// Free: take it and go to step 50. In use: look at the next one.
// The levels take turns. When all are in use, the elevator waits.

["tStepL" == 40] ----- ["sRun"] ----- ["sStepL" == 40] ----- ["sNextL" == 0] ----- [/"sOn0"] ----- [ MOVE 50 -> "sStepL" ]
["tStepL" == 40] ----- ["sRun"] ----- ["sStepL" == 40] ----- ["sNextL" == 0] ----- [/"sOn0"] ----- [ MOVE 0 -> "sLevelL" ]
["tStepL" == 40] ----- ["sRun"] ----- ["sStepL" == 40] ----- ["sNextL" == 0] ----- [/"sOn0"] ----- [ MOVE 1 -> "sNextL" ]
["tStepL" == 40] ----- ["sRun"] ----- ["sStepL" == 40] ----- ["sNextL" == 0] ----- [/"sOn0"] ----- ( S "sOn0" )
["tStepL" == 40] ----- ["sRun"] ----- ["sStepL" == 40] ----- ["sNextL" == 1] ----- [/"sOn1"] ----- [ MOVE 50 -> "sStepL" ]
["tStepL" == 40] ----- ["sRun"] ----- ["sStepL" == 40] ----- ["sNextL" == 1] ----- [/"sOn1"] ----- [ MOVE 1 -> "sLevelL" ]
["tStepL" == 40] ----- ["sRun"] ----- ["sStepL" == 40] ----- ["sNextL" == 1] ----- [/"sOn1"] ----- [ MOVE 2 -> "sNextL" ]
["tStepL" == 40] ----- ["sRun"] ----- ["sStepL" == 40] ----- ["sNextL" == 1] ----- [/"sOn1"] ----- ( S "sOn1" )
["tStepL" == 40] ----- ["sRun"] ----- ["sStepL" == 40] ----- ["sNextL" == 2] ----- [/"sOn2"] ----- [ MOVE 50 -> "sStepL" ]
["tStepL" == 40] ----- ["sRun"] ----- ["sStepL" == 40] ----- ["sNextL" == 2] ----- [/"sOn2"] ----- [ MOVE 2 -> "sLevelL" ]
["tStepL" == 40] ----- ["sRun"] ----- ["sStepL" == 40] ----- ["sNextL" == 2] ----- [/"sOn2"] ----- [ MOVE 0 -> "sNextL" ]
["tStepL" == 40] ----- ["sRun"] ----- ["sStepL" == 40] ----- ["sNextL" == 2] ----- [/"sOn2"] ----- ( S "sOn2" )
["tStepL" == 40] ----- ["sRun"] ----- ["sNextL" == 2] ----- ["sOn2"] ----- ["sStepL" == 40] ----- [ MOVE 0 -> "sNextL" ]
["tStepL" == 40] ----- ["sRun"] ----- ["sNextL" == 1] ----- ["sOn1"] ----- ["sStepL" == 40] ----- [ MOVE 2 -> "sNextL" ]
["tStepL" == 40] ----- ["sRun"] ----- ["sNextL" == 0] ----- ["sOn0"] ----- ["sStepL" == 40] ----- [ MOVE 1 -> "sNextL" ]

Network 13: Left step 50: Up to the level
// The elevator moves up, slow after the lower sensor.
// Go to step 60 at the upper sensor. Level 0 needs no movement.
// The platform is then level with the conveyor.

["tStepL" == 50] ----- ["sRun"] ----- ( ["sLevelL" == 0]  OR  ["tHighL"] ) ----- [ MOVE 60 -> "sStepL" ]

Network 14: Left step 60: Pallet to the level
// Platform rollers and level conveyor run.
// Go to step 65 when the entry beam of the level is blocked.
// The pallet leaves the platform.

["tStepL" == 60] ----- ["sRun"] ----- [/"tEntryClear"] ----- [ MOVE 65 -> "sStepL" ]

Network 15: Left step 65: Pallet leaves the edge
// Platform rollers and level conveyor run.
// Go to step 70 when platform and edge are clear for 0.5 s.
// The elevator must not move with a pallet on the edge.

["tStepL" == 65] ----- ["sRun"] ----- ["T_OffL.Q"] ----- [ MOVE 70 -> "sStepL" ]

Network 16: Left step 70: Down to level 0
// The elevator moves down, slow after the upper sensor.
// Go to step 20 at the lower sensor of level 0.
// The elevator is ready for the next pallet.

["tStepL" == 70] ----- ["sRun"] ----- ["AtLeftLow0"] ----- [ MOVE 20 -> "sStepL" ]

Network 17: Pallet timers left
// The pallet is at the end of the platform, or platform and edge are clear.
// Measure 0.3 s and 0.5 s.
// The time ignores the gaps between the feet of the pallet.

["sRun"] ----- ["tOutL"] ----- [ TON "T_RestL", PT = T#300MS ]
["sRun"] ----- ["sStepL" == 65] ----- [/"tInL"] ----- [/"tOutL"] ----- ["tEntryClear"] ----- [ TON "T_OffL", PT = T#500MS ]

Network 18: Target sensors right elevator
// Every cycle.
// Select the two sensors of the target level.
// Going up, the lower sensor comes first (slow), then the upper sensor (stop).

( ["sLevelR" == 1] ----- ["AtRightHigh1"]  OR  ["sLevelR" == 2] ----- ["AtRightHigh2"] ) ----- ( "tHighR" )
( ["sLevelR" == 1] ----- ["AtRightLow1"]  OR  ["sLevelR" == 2] ----- ["AtRightLow2"] ) ----- ( "tLowR" )

Network 19: Time and step copy right
// The scene runs and the step did not change.
// Measure the time in the step. Then copy the step for the sequence.
// Only one step change is possible in one cycle.

["sRun"] ----- ["sStepR" == "sLastR"] ----- [ TON "T_StepR", PT = "T_StepLimit" ]
----- [ MOVE "sStepR" -> "sLastR" ]
----- [ MOVE "sStepR" -> "tStepR" ]
( ["tStepR" == 10]  OR  ["tStepR" == 15]  OR  ["tStepR" == 30]  OR  ["tStepR" == 40]  OR  ["tStepR" == 50]  OR  ["tStepR" == 60] ) ----- ( "tWatchR" )

Network 20: Right step 0: Wait for Start
// Scene is running.
// Go to step 10.
// After a reset or a PLC start the sequence begins here.

["tStepR" == 0] ----- ["sRun"] ----- [ MOVE 10 -> "sStepR" ]

Network 21: Right step 10: Clear the edge
// A pallet is only at the entry side: roll it fully onto the platform.
// Go to step 15 when it is at the exit side, or nothing is at the entry side.
// The elevator must not move with a pallet on the edge.

["tStepR" == 10] ----- ["sRun"] ----- ["T_StepR.ET" >= T#500MS] ----- ( ["tOutR"]  OR  [/"tInR"] ) ----- [ MOVE 15 -> "sStepR" ]

Network 22: Right step 15: Down to level 0
// The right elevator moves down.
// Go to step 20 at the lower sensor of level 0.
// Level 0 is the level of the exit conveyor.

["tStepR" == 15] ----- ["sRun"] ----- ["AtRightLow0"] ----- [ MOVE 20 -> "sStepR" ]

Network 23: Right step 20: Look for a pallet
// A pallet is on the platform: go to step 60. Else look at one level in each cycle.
// A pallet waits there: take the level and go to step 30.
// The levels take turns.

["tStepR" == 20] ----- ["sRun"] ----- ["tOutR"] ----- [ MOVE 60 -> "sStepR" ]
["tStepR" == 20] ----- ["sRun"] ----- ["sStepR" == 20] ----- [/"tOutR"] ----- ["sNextR" == 0] ----- [/"AtExit0"] ----- [ MOVE 30 -> "sStepR" ]
["tStepR" == 20] ----- ["sRun"] ----- ["sStepR" == 20] ----- [/"tOutR"] ----- ["sNextR" == 0] ----- [/"AtExit0"] ----- [ MOVE 0 -> "sLevelR" ]
["tStepR" == 20] ----- ["sRun"] ----- ["sStepR" == 20] ----- [/"tOutR"] ----- ["sNextR" == 0] ----- [/"AtExit0"] ----- [ MOVE 1 -> "sNextR" ]
["tStepR" == 20] ----- ["sRun"] ----- ["sStepR" == 20] ----- [/"tOutR"] ----- ["sNextR" == 1] ----- [/"AtExit1"] ----- [ MOVE 30 -> "sStepR" ]
["tStepR" == 20] ----- ["sRun"] ----- ["sStepR" == 20] ----- [/"tOutR"] ----- ["sNextR" == 1] ----- [/"AtExit1"] ----- [ MOVE 1 -> "sLevelR" ]
["tStepR" == 20] ----- ["sRun"] ----- ["sStepR" == 20] ----- [/"tOutR"] ----- ["sNextR" == 1] ----- [/"AtExit1"] ----- [ MOVE 2 -> "sNextR" ]
["tStepR" == 20] ----- ["sRun"] ----- ["sStepR" == 20] ----- [/"tOutR"] ----- ["sNextR" == 2] ----- [/"AtExit2"] ----- [ MOVE 30 -> "sStepR" ]
["tStepR" == 20] ----- ["sRun"] ----- ["sStepR" == 20] ----- [/"tOutR"] ----- ["sNextR" == 2] ----- [/"AtExit2"] ----- [ MOVE 2 -> "sLevelR" ]
["tStepR" == 20] ----- ["sRun"] ----- ["sStepR" == 20] ----- [/"tOutR"] ----- ["sNextR" == 2] ----- [/"AtExit2"] ----- [ MOVE 0 -> "sNextR" ]
["tStepR" == 20] ----- ["sRun"] ----- [/"tOutR"] ----- ["sNextR" == 2] ----- ["AtExit2"] ----- ["sStepR" == 20] ----- [ MOVE 0 -> "sNextR" ]
["tStepR" == 20] ----- ["sRun"] ----- [/"tOutR"] ----- ["sNextR" == 1] ----- ["AtExit1"] ----- ["sStepR" == 20] ----- [ MOVE 2 -> "sNextR" ]
["tStepR" == 20] ----- ["sRun"] ----- [/"tOutR"] ----- ["sNextR" == 0] ----- ["AtExit0"] ----- ["sStepR" == 20] ----- [ MOVE 1 -> "sNextR" ]

Network 24: Right step 30: Up to the level
// The elevator moves up, slow after the lower sensor.
// Go to step 40 at the upper sensor. Level 0 needs no movement.
// The platform is then level with the conveyor.

["tStepR" == 30] ----- ["sRun"] ----- ( ["sLevelR" == 0]  OR  ["tHighR"] ) ----- [ MOVE 40 -> "sStepR" ]

Network 25: Right step 40: Pallet to the platform
// Level conveyor and platform rollers run.
// Go to step 50 when the pallet is at the exit side and the level exit is clear for 0.5 s.
// The level is free again.

["tStepR" == 40] ----- ["sRun"] ----- ["T_RestR.Q"] ----- [ MOVE 50 -> "sStepR" ]
["tStepR" == 40] ----- ["sRun"] ----- ["T_RestR.Q"] ----- ["sLevelR" == 0] ----- ( R "sOn0" )
["tStepR" == 40] ----- ["sRun"] ----- ["T_RestR.Q"] ----- ["sLevelR" == 1] ----- ( R "sOn1" )
["tStepR" == 40] ----- ["sRun"] ----- ["T_RestR.Q"] ----- ["sLevelR" == 2] ----- ( R "sOn2" )

Network 26: Right step 50: Down to level 0
// The elevator moves down, slow after the upper sensor.
// Go to step 60 at the lower sensor of level 0.
// The pallet can only leave on level 0.

["tStepR" == 50] ----- ["sRun"] ----- ["AtRightLow0"] ----- [ MOVE 60 -> "sStepR" ]

Network 27: Right step 60: Pallet to the exit
// Platform rollers and exit conveyor run.
// Go to step 20 when the platform is clear for 0.5 s.
// The elevator is ready for the next pallet.

["tStepR" == 60] ----- ["sRun"] ----- ["T_OffR.Q"] ----- [ MOVE 20 -> "sStepR" ]

Network 28: Pallet timers right
// The pallet is fully on the platform, or the platform is clear.
// Measure 0.5 s.
// The time ignores the gaps between the feet of the pallet.

["sRun"] ----- ["sStepR" == 40] ----- ["tOutR"] ----- ( ["sLevelR" == 0] ----- ["AtExit0"]  OR  ["sLevelR" == 1] ----- ["AtExit1"]  OR  ["sLevelR" == 2] ----- ["AtExit2"] ) ----- [ TON "T_RestR", PT = T#500MS ]
["sRun"] ----- ["sStepR" == 60] ----- [/"tInR"] ----- [/"tOutR"] ----- [ TON "T_OffR", PT = T#500MS ]

Network 29: Set the fault
// A movement did not finish in time, or the exit beam is blocked for 15 s.
// Set the fault memory. Code = 100 + step (left), 200 + step (right), 90 = exit.
// The scene stops. The code shows where to look.

["sRun"] ----- [/"AtExit"] ----- [ TON "T_ExitJam", PT = T#15S ]
["T_ExitJam.Q"] ----- [/"sFault"] ----- ( S "sFault" )
["T_ExitJam.Q"] ----- [/"sFault"] ----- [ MOVE 90 -> "sFaultCode" ]
["tWatchL"] ----- ["T_StepL.Q"] ----- [/"sFault"] ----- ( S "sFault" )
["tWatchL"] ----- ["T_StepL.Q"] ----- [/"sFault"] ----- [ "sStepL" + 100 -> "sFaultCode" ]
["tWatchR"] ----- ["T_StepR.Q"] ----- [/"sFault"] ----- ( S "sFault" )
["tWatchR"] ----- ["T_StepR.Q"] ----- [/"sFault"] ----- [ "sStepR" + 200 -> "sFaultCode" ]

Network 30: Reset the memories
// Reset signal is on.
// Go back to the start condition and clear the fault.
// This network is after the set networks, so reset wins.

["tReset"] ----- ( R "sFault" )
["tReset"] ----- [ MOVE 0 -> "sFaultCode" ]
["tReset"] ----- ( R "sOn0" )
["tReset"] ----- ( R "sOn1" )
["tReset"] ----- ( R "sOn2" )
["tReset"] ----- [ MOVE 0 -> "sStepL" ]
["tReset"] ----- [ MOVE 0 -> "sStepR" ]

Network 31: Entry and exit conveyor
// Entry: no pallet waits, or the platform is loaded. Exit: always in run.
// Run the conveyors.
// A waiting pallet stops at the entry beam.

["sRun"] ----- ( ["AtEntry"]  OR  ["sStepL" == 30] ) ----- ( "EntryConveyor" )
["sRun"] ----- ( "ExitConveyor" )

Network 32: Conveyor of level 0
// A pallet moves to the exit beam, or the right elevator takes it.
// Run the level conveyor.
// A pallet stops at the exit beam and waits for the right elevator.

["sRun"] ----- ( ( ["sOn0"]  OR  ["sStepL" == 10] ) ----- ["AtExit0"]  OR  ["sStepR" == 40] ----- ["sLevelR" == 0]  OR  ["sStepR" == 10] ----- ["tInR"] ----- [/"tOutR"] ----- ["AtRightHigh0"] ) ----- ( "Conveyor0" )

Network 33: Conveyor of level 1
// A pallet moves to the exit beam, or the right elevator takes it.
// Run the level conveyor.
// A pallet stops at the exit beam and waits for the right elevator.

["sRun"] ----- ( ( ["sOn1"]  OR  ["sStepL" == 10] ) ----- ["AtExit1"]  OR  ["sStepR" == 40] ----- ["sLevelR" == 1]  OR  ["sStepR" == 10] ----- ["tInR"] ----- [/"tOutR"] ----- ["AtRightHigh1"] ) ----- ( "Conveyor1" )

Network 34: Conveyor of level 2
// A pallet moves to the exit beam, or the right elevator takes it.
// Run the level conveyor.
// A pallet stops at the exit beam and waits for the right elevator.

["sRun"] ----- ( ( ["sOn2"]  OR  ["sStepL" == 10] ) ----- ["AtExit2"]  OR  ["sStepR" == 40] ----- ["sLevelR" == 2]  OR  ["sStepR" == 10] ----- ["tInR"] ----- [/"tOutR"] ----- ["AtRightHigh2"] ) ----- ( "Conveyor2" )

Network 35: Platform rollers
// Load and unload steps. In step 10 only when a pallet is on the edge.
// Run the rollers forward. When loading, stop them at the exit side sensor.
// The pallet must not roll over the edge.

["sRun"] ----- ( ["sStepL" == 30] ----- [/"tOutL"]  OR  ["sStepL" == 60]  OR  ["sStepL" == 65]  OR  ["sStepL" == 10] ----- [/"tEntryClear"] ) ----- ( "LoadLeft" )
["sRun"] ----- ( ["sStepR" == 40] ----- [/"tOutR"]  OR  ["sStepR" == 60]  OR  ["sStepR" == 10] ----- ["tInR"] ----- [/"tOutR"] ) ----- ( "LoadRight" )

Network 36: Left elevator motor
// Up in step 50, down in steps 15 and 70.
// Move the platform. Slow between the two sensors of a level.
// The end sensor also stops the motor direct, not only the step.

["sRun"] ----- ["sStepL" == 50] ----- ["sLevelL" <> 0] ----- [/"tHighL"] ----- ["tEntryClear"] ----- ( "LeftUp" )
["sRun"] ----- ( ["sStepL" == 15]  OR  ["sStepL" == 70] ) ----- [/"AtLeftLow0"] ----- ["tEntryClear"] ----- ( "LeftDown" )
( ["sStepL" == 50] ----- ["tLowL"]  OR  ( ["sStepL" == 15]  OR  ["sStepL" == 70] ) ----- ["AtLeftHigh0"] ) ----- ( "LeftSlow" )
( ["LeftUp"]  OR  ["LeftDown"] ) ----- ( "LeftWarning" )

Network 37: Right elevator motor
// Up in step 30, down in steps 15 and 50.
// Move the platform. Slow between the two sensors of a level.
// The end sensor also stops the motor direct, not only the step.

["sRun"] ----- ["sStepR" == 30] ----- ["sLevelR" <> 0] ----- [/"tHighR"] ----- ( "RightUp" )
["sRun"] ----- ( ["sStepR" == 15]  OR  ["sStepR" == 50] ) ----- [/"AtRightLow0"] ----- ( "RightDown" )
( ["sStepR" == 30] ----- ["tLowR"]  OR  ( ["sStepR" == 15]  OR  ["sStepR" == 50] ) ----- ["AtRightHigh0"] ) ----- ( "RightSlow" )
( ["RightUp"]  OR  ["RightDown"] ) ----- ( "RightWarning" )

Network 38: Stack lights
// State of each level and the fault memory.
// Green = level free, yellow = level in use, red = fault.
// The operator sees the state from far.

[/"sOn0"] ----- [/"sFault"] ----- ( "Green0" )
["sOn0"] ----- [/"sFault"] ----- ( "Yellow0" )
[/"sOn1"] ----- [/"sFault"] ----- ( "BGreen" )
["sOn1"] ----- [/"sFault"] ----- ( "BYellow" )
[/"sOn2"] ----- [/"sFault"] ----- ( "CGreen" )
["sOn2"] ----- [/"sFault"] ----- ( "CYellow" )
["sFault"] ----- ( "Red0" )
["sFault"] ----- ( "BRed" )
["sFault"] ----- ( "CRed" )

Network 39: Button lights
// Run memory and fault memory.
// Start light = running, Stop light = stopped, Reset light = fault.
// The operator sees the state on the panel.

["sRun"] ----- ( "StartLight" )
[/"sRun"] ----- ( "StopLight" )
["sFault"] ----- ( "ResetLight" )
```

## Demo

![Demo](docs/demo.gif)

The clip plays at 2.5 times the real speed.

## How to Run

1. In TIA Portal V16, use **Project -> Retrieve** and select the `.zap16` archive in `tia/`.
2. Compile the PLC program (hardware configuration and software).
3. Start **S7-PLCSIM Advanced**, set its instance to use the **Siemens PLCSIM Virtual Ethernet Adapter**, and download the program to the simulated S7-1500. Plain PLCSIM will not work here — the Factory I/O driver needs a real Ethernet endpoint to connect to.
4. In Factory I/O, open the built-in scene **Elevator (Basic)** from the scene library.
5. Open **File -> Drivers**, select the **Siemens S7-1200/1500** driver and set the model to **S7-1500**.
6. In the driver configuration set the offset of **Bool Inputs** to **50**. Map `FACTORY I/O (Running)` to the address of `FIO_Running`.
7. Press **Connect**, compare the points with the I/O map, then press **Run** in Factory I/O and put the PLC in RUN.
8. Turn the selector on the panel to **Auto** and press **Start**.

## Status

Done. Test list: [TESTS.md](TESTS.md). Notes: [PROCESS.md](PROCESS.md).
