# Elevator (Advanced)

## Objective

Bring a box to three floors and let one part fall into it on each floor.

Lesson: Step sequence for an elevator with several stops.

## Difficulty

Advanced

## Software

- TIA Portal V16
- SIMATIC S7-1500 (software controller target in simulation)
- S7-PLCSIM Advanced, over the Siemens PLCSIM Virtual Ethernet Adapter
- Factory I/O
- Factory I/O driver: Siemens S7-1200/1500

## I/O Map

| Tag | Address | Type | Description |
|---|---|---|---|
| At 1 | `%I50.0` | Input | Retroreflective sensor. TRUE when beam clear, FALSE when item detected. |
| At 2 | `%I50.1` | Input | Retroreflective sensor. TRUE when beam clear, FALSE when item detected. |
| At 3 | `%I50.2` | Input | Retroreflective sensor. TRUE when beam clear, FALSE when item detected. |
| At elevator | `%I50.3` | Input | Retroreflective sensor. TRUE when beam clear, FALSE when item detected. |
| At entry | `%I50.4` | Input | Platform sensor, entry side. Meaning of TRUE is set by PlatformTrueIsClear in the DB. |
| At exit | `%I50.5` | Input | Platform sensor, exit side. Meaning of TRUE is set by PlatformTrueIsClear in the DB. |
| At 0 (low) | `%I50.6` | Input | Inductive sensor. TRUE when the elevator platform is in front of it. |
| At 0 (high) | `%I50.7` | Input | Inductive sensor. TRUE when the elevator platform is in front of it. |
| At 1 (low) | `%I51.0` | Input | Inductive sensor. TRUE when the elevator platform is in front of it. |
| At 1 (high) | `%I51.1` | Input | Inductive sensor. TRUE when the elevator platform is in front of it. |
| At 2 (low) | `%I51.2` | Input | Inductive sensor. TRUE when the elevator platform is in front of it. |
| At 2 (high) | `%I51.3` | Input | Inductive sensor. TRUE when the elevator platform is in front of it. |
| At 3 (low) | `%I51.4` | Input | Inductive sensor. TRUE when the elevator platform is in front of it. |
| At 3 (high) | `%I51.5` | Input | Inductive sensor. TRUE when the elevator platform is in front of it. |
| Start | `%I51.6` | Input | Push button, NO. TRUE while pressed. |
| Reset | `%I51.7` | Input | Push button, NO. TRUE while pressed. |
| Stop | `%I52.0` | Input | Push button, NC. TRUE when not pressed, FALSE when pressed. |
| Emergency stop | `%I52.1` | Input | Emergency stop, NC. TRUE when not pressed, FALSE when pressed. |
| Auto | `%I52.2` | Input | Selector. TRUE in position Auto. |
| FIO_Running | `%I52.3` | Input | Factory I/O status. TRUE while the simulation runs. |
| Conveyor 0 | `%Q0.0` | Output | Conveyor motor. TRUE runs the conveyor. |
| Conveyor 1 | `%Q0.1` | Output | Conveyor motor. TRUE runs the conveyor. |
| Conveyor 2 | `%Q0.2` | Output | Conveyor motor. TRUE runs the conveyor. |
| Conveyor 3 | `%Q0.3` | Output | Conveyor motor. TRUE runs the conveyor. |
| Exit conveyor | `%Q0.4` | Output | Conveyor motor. TRUE runs the conveyor. |
| Load | `%Q0.5` | Output | Rollers of the platform forward, in and out. |
| Unload | `%Q0.6` | Output | Rollers of the platform backward. Not used. |
| Up | `%Q0.7` | Output | Elevator up. |
| Down | `%Q1.0` | Output | Elevator down. |
| Slow | `%Q1.1` | Output | Elevator slow speed, 20 percent. |
| Warning light | `%Q1.2` | Output | Light. TRUE switches it on. |
| Start light | `%Q1.3` | Output | Button light. TRUE switches it on. |
| Reset light | `%Q1.4` | Output | Button light. TRUE switches it on. |
| Stop light | `%Q1.5` | Output | Button light. TRUE switches it on. |
| Floor 1 | `%Q1.6` | Output | Light: the elevator is at floor 1. |
| Floor 2 | `%Q1.7` | Output | Light: the elevator is at floor 2. |
| Floor 3 | `%Q2.0` | Output | Light: the elevator is at floor 3. |
| Green 1 | `%Q2.1` | Output | Floor 1: a part is ready. |
| Yellow 1 | `%Q2.2` | Output | Floor 1: a part drops into the box. |
| Red 1 | `%Q2.3` | Output | Floor 1: fault. |
| Green 2 | `%Q2.4` | Output | Floor 2: a part is ready. |
| Yellow 2 | `%Q2.5` | Output | Floor 2: a part drops into the box. |
| Red 2 | `%Q2.6` | Output | Floor 2: fault. |
| Green 3 | `%Q2.7` | Output | Floor 3: a part is ready. |
| Yellow 3 | `%Q3.0` | Output | Floor 3: a part drops into the box. |
| Red 3 | `%Q3.1` | Output | Floor 3: fault. |
| Display | `%QD100` | Output (DInt) | Digital display. Number of finished boxes. |

Full tag table: [`src/PLC_Tags.xlsx`](src/PLC_Tags.xlsx).

## Sequence

| Step | Name | What happens | Next |
|---|---|---|---|
| 0 | Wait for Start | Scene is running. | Go to step 10. |
| 10 | Clear the edge | Wait the fall time. The platform rollers move a box to the exit side. | Go to step 15 when it is at the exit side, or nothing is at the entry side. |
| 15 | Down to level 0 | The elevator moves down. | Go to step 20 at the lower sensor of level 0. |
| 20 | Wait for a box | A box is on the platform: go to step 410. A box waits at the elevator: go to step 30. | The beam is blocked when it reads FALSE. |
| 30 | Load the box | Conveyor 0 and the platform rollers run. | Go to step 100 when the box has passed the entry side sensor for 0.3 s. |
| 100 | Up to floor 1 | The elevator moves up, slow after the lower sensor. | Go to step 110 at the upper sensor of floor 1. |
| 110 | Wait for a part 1 | A part is at the beam of floor 1 (FALSE). | Go to step 120. |
| 120 | Drop the part 1 | Conveyor 1 runs. | Go to step 130 when the beam is clear for 0.2 s. |
| 130 | Part falls 1 | Wait for the fall time. | Then go to step 200. |
| 200 | Up to floor 2 | The elevator moves up, slow after the lower sensor. | Go to step 210 at the upper sensor of floor 2. |
| 210 | Wait for a part 2 | A part is at the beam of floor 2 (FALSE). | Go to step 220. |
| 220 | Drop the part 2 | Conveyor 2 runs. | Go to step 230 when the beam is clear for 0.2 s. |
| 230 | Part falls 2 | Wait for the fall time. | Then go to step 300. |
| 300 | Up to floor 3 | The elevator moves up, slow after the lower sensor. | Go to step 310 at the upper sensor of floor 3. |
| 310 | Wait for a part 3 | A part is at the beam of floor 3 (FALSE). | Go to step 320. |
| 320 | Drop the part 3 | Conveyor 3 runs. | Go to step 330 when the beam is clear for 0.2 s. |
| 330 | Part falls 3 | Wait for the fall time. | Then go to step 400. |
| 400 | Down to level 0 | The elevator moves down, slow after the upper sensor. | Go to step 410 at the lower sensor of level 0. |
| 410 | Unload the box | Platform rollers and exit conveyor run. | Count the box and go to step 20 when the platform is clear for 0.5 s. |

## Interlocks

- The elevator moves only when the box is fully on the platform or the platform is empty.
- A floor drops its part only when the elevator stands at this floor.
- The end sensor also stops the motor direct.

## Faults

| Code | Cause | What to do |
|---|---|---|
| 10, 15, 30, 100, 120, 200, 220, 300, 320, 400, 410 | The movement of this step did not finish in 25 s | Free the part, press Reset, then Start |

## Stop, restart and reset

- Stop, E-stop, the selector in Manual, a fault or a stopped simulation end the run. A new Start press is always needed.
- Machine parts hold their position during a stop. Nothing falls and nothing moves by itself.
- Reset works only while the scene is stopped. It clears the fault and the sequence, but it never moves a machine part.
- After a reset the scene first looks for parts that are still inside and clears them.

## Settings

These values are in `DB_ElevatorAdvanced`. They can be changed online.

| Name | Start value | Meaning |
|---|---|---|
| `T_StepLimit` | T#25S | Longest time for a movement |
| `PlatformTrueIsClear` | true | Platform sensors: TRUE = beam clear. FALSE = box detected. |
| `FallTime` | T#3S | Time for a part to fall through the chute. Tune here. |

## Logic

`Main` [OB1] calls `FB_ElevatorAdvanced` with the instance `DB_ElevatorAdvanced`. All tags are connected at this call.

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
// Make signals that are on when a box is there. PlatformTrueIsClear turns the meaning.
// All other networks use only these signals.

( [/"AtEntry"] ----- ["PlatformTrueIsClear"]  OR  ["AtEntry"] ----- [/"PlatformTrueIsClear"] ) ----- ( "tIn" )
( [/"AtExit"] ----- ["PlatformTrueIsClear"]  OR  ["AtExit"] ----- [/"PlatformTrueIsClear"] ) ----- ( "tOut" )

Network 4: Target sensors
// Steps 100, 200 and 300 move to floor 1, 2 and 3.
// Select the two sensors of the target floor.
// Going up, the lower sensor comes first (slow), then the upper sensor (stop).

( ["sStep" == 100] ----- ["At1High"]  OR  ["sStep" == 200] ----- ["At2High"]  OR  ["sStep" == 300] ----- ["At3High"] ) ----- ( "tUp" )
( ["sStep" == 100] ----- ["At1Low"]  OR  ["sStep" == 200] ----- ["At2Low"]  OR  ["sStep" == 300] ----- ["At3Low"] ) ----- ( "tLowT" )

Network 5: Box timers
// Remember the box at the entry side in step 30 and at the exit side in step 410.
// When the sensor is clear again, measure 0.3 s and 0.5 s.
// A box in the middle of the platform is seen by no sensor. The box must be fully on or fully off before the elevator moves.

["sStep" == 30] ----- ["tIn"] ----- ( S "sInSeen" )
["sStep" == 410] ----- ["tOut"] ----- ( S "sOutSeen" )
["sRun"] ----- ["sStep" == 30] ----- ["sInSeen"] ----- [/"tIn"] ----- ["AtElevator"] ----- [ TON "T_Rest", PT = T#300MS ]
["sRun"] ----- ["sStep" == 410] ----- ["sOutSeen"] ----- [/"tIn"] ----- [/"tOut"] ----- [ TON "T_Off", PT = T#500MS ]

Network 6: Part has left the floor
// A floor drops a part and its beam is clear.
// Measure 0.2 s.
// The part is then on the way to the chute.

( ["sRun"] ----- ["sStep" == 120] ----- ["At1"]  OR  ["sRun"] ----- ["sStep" == 220] ----- ["At2"]  OR  ["sRun"] ----- ["sStep" == 320] ----- ["At3"] ) ----- [ TON "T_Gone", PT = T#200MS ]

Network 7: Time in the step
// The scene runs and the step did not change.
// Measure how long the step is active.
// A step change or a stop restarts the time, so every wait gets its full time.

["sRun"] ----- ["sStep" == "sLastStep"] ----- [ TON "T_Step", PT = "T_StepLimit" ]
----- [ MOVE "sStep" -> "sLastStep" ]

Network 8: Copy the step
// Every cycle, before the step networks.
// Copy sStep to tStep. The step networks read only the copy.
// Only one step change is possible in one cycle.

----- [ MOVE "sStep" -> "tStep" ]
( ["tStep" == 10]  OR  ["tStep" == 15]  OR  ["tStep" == 30]  OR  ["tStep" == 100]  OR  ["tStep" == 120]  OR  ["tStep" == 200]  OR  ["tStep" == 220]  OR  ["tStep" == 300]  OR  ["tStep" == 320]  OR  ["tStep" == 400]  OR  ["tStep" == 410] ) ----- ( "tWatch" )

Network 9: Step 0: Wait for Start
// Scene is running.
// Go to step 10.
// After a reset or a PLC start the sequence begins here.

["tStep" == 0] ----- ["sRun"] ----- [ MOVE 10 -> "sStep" ]

Network 10: Step 10: Clear the edge
// Wait the fall time. The platform rollers move a box to the exit side.
// Go to step 15 when it is at the exit side, or nothing is at the entry side.
// The elevator must not move with a box on the edge.

["tStep" == 10] ----- ["sRun"] ----- ["T_Step.ET" >= "FallTime"] ----- ( ["tOut"]  OR  [/"tIn"] ) ----- [ MOVE 15 -> "sStep" ]

Network 11: Step 15: Down to level 0
// The elevator moves down.
// Go to step 20 at the lower sensor of level 0.
// Level 0 is the level of the entry and the exit conveyor.

["tStep" == 15] ----- ["sRun"] ----- ["At0Low"] ----- [ MOVE 20 -> "sStep" ]

Network 12: Step 20: Wait for a box
// A box is on the platform: go to step 410. A box waits at the elevator: go to step 30.
// The beam is blocked when it reads FALSE.
// A box from before a restart leaves first.

["tStep" == 20] ----- ["sRun"] ----- ["tOut"] ----- [ MOVE 410 -> "sStep" ]
["tStep" == 20] ----- ["sRun"] ----- [/"tOut"] ----- [/"AtElevator"] ----- [ MOVE 30 -> "sStep" ]

Network 13: Step 30: Load the box
// Conveyor 0 and the platform rollers run.
// Go to step 100 when the box has passed the entry side sensor for 0.3 s.
// The box is then fully on the platform and stands below the chutes.

["tStep" == 30] ----- ["sRun"] ----- ["T_Rest.Q"] ----- [ MOVE 100 -> "sStep" ]
["tStep" == 30] ----- ["sRun"] ----- ["T_Rest.Q"] ----- ( R "sInSeen" )

Network 14: Step 100: Up to floor 1
// The elevator moves up, slow after the lower sensor.
// Go to step 110 at the upper sensor of floor 1.
// The box is then below the chute.

["tStep" == 100] ----- ["sRun"] ----- ["At1High"] ----- [ MOVE 110 -> "sStep" ]

Network 15: Step 110: Wait for a part 1
// A part is at the beam of floor 1 (FALSE).
// Go to step 120.
// There is no time limit, the next part can come late.

["tStep" == 110] ----- ["sRun"] ----- [/"At1"] ----- ["T_Step.ET" >= T#500MS] ----- [ MOVE 120 -> "sStep" ]

Network 16: Step 120: Drop the part 1
// Conveyor 1 runs.
// Go to step 130 when the beam is clear for 0.2 s.
// One part goes to the chute.

["tStep" == 120] ----- ["sRun"] ----- ["T_Gone.Q"] ----- [ MOVE 130 -> "sStep" ]

Network 17: Step 130: Part falls 1
// Wait for the fall time.
// Then go to step 200.
// The box must not move before the part is in it.

["tStep" == 130] ----- ["sRun"] ----- ["T_Step.ET" >= "FallTime"] ----- [ MOVE 200 -> "sStep" ]

Network 18: Step 200: Up to floor 2
// The elevator moves up, slow after the lower sensor.
// Go to step 210 at the upper sensor of floor 2.
// The box is then below the chute.

["tStep" == 200] ----- ["sRun"] ----- ["At2High"] ----- [ MOVE 210 -> "sStep" ]

Network 19: Step 210: Wait for a part 2
// A part is at the beam of floor 2 (FALSE).
// Go to step 220.
// There is no time limit, the next part can come late.

["tStep" == 210] ----- ["sRun"] ----- [/"At2"] ----- ["T_Step.ET" >= T#500MS] ----- [ MOVE 220 -> "sStep" ]

Network 20: Step 220: Drop the part 2
// Conveyor 2 runs.
// Go to step 230 when the beam is clear for 0.2 s.
// One part goes to the chute.

["tStep" == 220] ----- ["sRun"] ----- ["T_Gone.Q"] ----- [ MOVE 230 -> "sStep" ]

Network 21: Step 230: Part falls 2
// Wait for the fall time.
// Then go to step 300.
// The box must not move before the part is in it.

["tStep" == 230] ----- ["sRun"] ----- ["T_Step.ET" >= "FallTime"] ----- [ MOVE 300 -> "sStep" ]

Network 22: Step 300: Up to floor 3
// The elevator moves up, slow after the lower sensor.
// Go to step 310 at the upper sensor of floor 3.
// The box is then below the chute.

["tStep" == 300] ----- ["sRun"] ----- ["At3High"] ----- [ MOVE 310 -> "sStep" ]

Network 23: Step 310: Wait for a part 3
// A part is at the beam of floor 3 (FALSE).
// Go to step 320.
// There is no time limit, the next part can come late.

["tStep" == 310] ----- ["sRun"] ----- [/"At3"] ----- ["T_Step.ET" >= T#500MS] ----- [ MOVE 320 -> "sStep" ]

Network 24: Step 320: Drop the part 3
// Conveyor 3 runs.
// Go to step 330 when the beam is clear for 0.2 s.
// One part goes to the chute.

["tStep" == 320] ----- ["sRun"] ----- ["T_Gone.Q"] ----- [ MOVE 330 -> "sStep" ]

Network 25: Step 330: Part falls 3
// Wait for the fall time.
// Then go to step 400.
// The box must not move before the part is in it.

["tStep" == 330] ----- ["sRun"] ----- ["T_Step.ET" >= "FallTime"] ----- [ MOVE 400 -> "sStep" ]

Network 26: Step 400: Down to level 0
// The elevator moves down, slow after the upper sensor.
// Go to step 410 at the lower sensor of level 0.
// The box can only leave on level 0.

["tStep" == 400] ----- ["sRun"] ----- ["At0Low"] ----- [ MOVE 410 -> "sStep" ]

Network 27: Step 410: Unload the box
// Platform rollers and exit conveyor run.
// Count the box and go to step 20 when the platform is clear for 0.5 s.
// The elevator is ready for the next box.

["tStep" == 410] ----- ["sRun"] ----- ["T_Off.Q"] ----- [ MOVE 20 -> "sStep" ]
["tStep" == 410] ----- ["sRun"] ----- ["T_Off.Q"] ----- ( R "sOutSeen" )
["tStep" == 410] ----- ["sRun"] ----- ["T_Off.Q"] ----- [ "Display" + 1 ]

Network 28: Set the fault
// A movement did not finish in time.
// Set the fault memory. The code is the number of the step that waited.
// The scene stops. The code shows where to look.

["tWatch"] ----- ["T_Step.Q"] ----- [/"sFault"] ----- ( S "sFault" )
["tWatch"] ----- ["T_Step.Q"] ----- [/"sFault"] ----- [ MOVE "sStep" -> "sFaultCode" ]

Network 29: Reset the memories
// Reset signal is on.
// Go back to the start condition and clear the fault.
// This network is after the set networks, so reset wins.

["tReset"] ----- [ MOVE 0 -> "sStep" ]
["tReset"] ----- ( R "sFault" )
["tReset"] ----- [ MOVE 0 -> "sFaultCode" ]
["tReset"] ----- ( R "sInSeen" )
["tReset"] ----- ( R "sOutSeen" )
["tReset"] ----- [ MOVE 0 -> "Display" ]

Network 30: Box conveyors
// Conveyor 0: no box waits, or the box is loaded. Exit: always in run.
// Run the conveyors.
// A waiting box stops at the beam before the elevator.

["sRun"] ----- ( ["AtElevator"]  OR  ["sStep" == 30]  OR  ["sStep" == 10] ----- ["tIn"] ----- [/"tOut"] ) ----- ( "Conveyor0" )
["sRun"] ----- ( "ExitConveyor" )

Network 31: Floor conveyors
// No part is at the beam of the floor, or the floor drops its part.
// Run the floor conveyor.
// The next part stops at the beam and waits for the box.

["sRun"] ----- ( ["At1"]  OR  ["sStep" == 120] ) ----- ( "Conveyor1" )
["sRun"] ----- ( ["At2"]  OR  ["sStep" == 220] ) ----- ( "Conveyor2" )
["sRun"] ----- ( ["At3"]  OR  ["sStep" == 320] ) ----- ( "Conveyor3" )

Network 32: Platform rollers
// Load step 30 and unload step 410. In step 10 until a box is at the exit side.
// Run the rollers forward. When loading, stop them when the box has passed the entry side.
// The box must not roll over the edge.

["sRun"] ----- ( ["sStep" == 30] ----- ( [/"sInSeen"]  OR  ["tIn"] ) ----- [/"tOut"]  OR  ["sStep" == 410]  OR  ["sStep" == 10] ----- [/"tOut"] ) ----- ( "Load" )

Network 33: Elevator motor
// Up in steps 100, 200, 300. Down in steps 15 and 400.
// Move the platform. Slow between the two sensors of a floor.
// The end sensor also stops the motor direct, not only the step.

["sRun"] ----- ( ["sStep" == 100]  OR  ["sStep" == 200]  OR  ["sStep" == 300] ) ----- [/"tUp"] ----- ( "Up" )
["sRun"] ----- ( ["sStep" == 15]  OR  ["sStep" == 400] ) ----- [/"At0Low"] ----- ( "Down" )
( ["tLowT"]  OR  ( ["sStep" == 15]  OR  ["sStep" == 400] ) ----- ["At0High"] ) ----- ( "Slow" )
( ["Up"]  OR  ["Down"] ) ----- ( "WarningLight" )

Network 34: Floor lights
// The elevator stands at a floor.
// Switch on the light of the floor.
// The operator sees the position of the elevator.

["sStep" >= 110] ----- ["sStep" <= 130] ----- ( "Floor1" )
["sStep" >= 210] ----- ["sStep" <= 230] ----- ( "Floor2" )
["sStep" >= 310] ----- ["sStep" <= 330] ----- ( "Floor3" )

Network 35: Stack light floor 1
// State of the floor and the fault memory.
// Green = part ready, yellow = part drops, red = fault.
// The operator sees why the elevator waits.

[/"At1"] ----- ["FIORunning"] ----- [/"sFault"] ----- ( "Green1" )
( ["sStep" == 120]  OR  ["sStep" == 130] ) ----- ( "Yellow1" )
["sFault"] ----- ( "Red1" )

Network 36: Stack light floor 2
// State of the floor and the fault memory.
// Green = part ready, yellow = part drops, red = fault.
// The operator sees why the elevator waits.

[/"At2"] ----- ["FIORunning"] ----- [/"sFault"] ----- ( "Green2" )
( ["sStep" == 220]  OR  ["sStep" == 230] ) ----- ( "Yellow2" )
["sFault"] ----- ( "Red2" )

Network 37: Stack light floor 3
// State of the floor and the fault memory.
// Green = part ready, yellow = part drops, red = fault.
// The operator sees why the elevator waits.

[/"At3"] ----- ["FIORunning"] ----- [/"sFault"] ----- ( "Green3" )
( ["sStep" == 320]  OR  ["sStep" == 330] ) ----- ( "Yellow3" )
["sFault"] ----- ( "Red3" )

Network 38: Button lights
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
4. In Factory I/O, open the built-in scene **Elevator (Advanced)** from the scene library.
5. Open **File -> Drivers**, select the **Siemens S7-1200/1500** driver and set the model to **S7-1500**.
6. In the driver configuration set the offset of **Bool Inputs** to **50**. Map `FACTORY I/O (Running)` to the address of `FIO_Running`.
7. Press **Connect**, compare the points with the I/O map, then press **Run** in Factory I/O and put the PLC in RUN.
8. Turn the selector on the panel to **Auto** and press **Start**.

## Status

Done. Test list: [TESTS.md](TESTS.md). Notes: [PROCESS.md](PROCESS.md).
