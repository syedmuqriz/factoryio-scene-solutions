# Automated Warehouse

## Objective

Store pallets in a rack with a stacker crane and take them out again.

Lesson: Step sequence with a position number for the crane.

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
| At Entry | `%I50.0` | Input | Retroreflective sensor. TRUE when beam clear, FALSE when item detected. |
| At Load | `%I50.1` | Input | Retroreflective sensor. TRUE when beam clear, FALSE when item detected. |
| At Left | `%I50.2` | Input | TRUE when the forks are fully left. |
| At Middle | `%I50.3` | Input | TRUE when the forks are in the middle. |
| At Right | `%I50.4` | Input | TRUE when the forks are fully right. |
| At Unload | `%I50.5` | Input | Retroreflective sensor. TRUE when beam clear, FALSE when item detected. |
| At Exit | `%I50.6` | Input | Retroreflective sensor. TRUE when beam clear, FALSE when item detected. |
| Moving X | `%I50.7` | Input | TRUE while the crane moves on the rail. |
| Moving Z | `%I51.0` | Input | TRUE while the platform moves up or down. |
| Start | `%I51.1` | Input | Push button, NO. TRUE while pressed. |
| Reset | `%I51.2` | Input | Push button, NO. TRUE while pressed. |
| Stop | `%I51.3` | Input | Push button, NC. TRUE when not pressed, FALSE when pressed. |
| Emergency stop | `%I51.4` | Input | Emergency stop, NC. TRUE when not pressed, FALSE when pressed. |
| Auto | `%I51.5` | Input | Selector. TRUE in position Auto. |
| FIO_Running | `%I51.6` | Input | Factory I/O status. TRUE while the simulation runs. |
| Entry Conveyor | `%Q0.0` | Output | Conveyor motor. TRUE runs the conveyor. |
| Load Conveyor | `%Q0.1` | Output | Conveyor motor. TRUE runs the conveyor. |
| Forks Left | `%Q0.2` | Output | Forks to the left, to the load conveyor. |
| Forks Right | `%Q0.3` | Output | Forks to the right, to the rack and the unload conveyor. |
| Lift | `%Q0.4` | Output | TRUE lifts the platform a little, FALSE lowers it. |
| Unload Conveyor | `%Q0.5` | Output | Conveyor motor. TRUE runs the conveyor. |
| Exit Conveyor | `%Q0.6` | Output | Conveyor motor. TRUE runs the conveyor. |
| Start light | `%Q0.7` | Output | Button light. TRUE switches it on. |
| Reset light | `%Q1.0` | Output | Button light. TRUE switches it on. |
| Stop light | `%Q1.1` | Output | Button light. TRUE switches it on. |
| Target Position | `%QD100` | Output (DInt) | Target of the crane: 1 to 54 = cell, 55 = rest position, 0 = stop. |

Full tag table: [`src/PLC_Tags.xlsx`](src/PLC_Tags.xlsx).

## Sequence

| Step | Name | What happens | Next |
|---|---|---|---|
| 0 | Wait for Start | Scene is running. | Go to step 10. |
| 10 | Forks to the middle | Both fork outputs are off. | Go to step 15 when the forks are in the middle. |
| 15 | Crane to rest | The crane moves to the rest position. | Pallet on the forks: go to step 160. Else go to step 20. |
| 20 | Choose the job | Store: a pallet waits and the rack is not full. Take out: the rack is full, until it is empty. | Go to step 30 (store) or step 110 (take out). |
| 30 | Forks to the load conveyor | The forks move left under the pallet. | Go to step 40 at the left limit. |
| 40 | Lift the pallet | The platform lifts the pallet. | Go to step 50 when the platform stands still. |
| 50 | Forks back with the pallet | The forks move to the middle. | Go to step 60 at the middle. |
| 60 | Crane to the free cell | The crane moves to the next cell for storing. | Go to step 70 when it stands still. |
| 70 | Forks into the rack | The forks move right into the cell. | Go to step 80 at the right limit. |
| 80 | Put the pallet down | The platform goes down. | Go to step 90 when it stands still. |
| 90 | Forks out of the rack | The forks move to the middle. | Go to step 100 at the middle. After the last cell start again with cell 1. |
| 100 | Crane back to rest | The crane moves to the rest position. | Go to step 20 when it stands still. |
| 110 | Crane to the oldest pallet | The crane moves to the next cell for taking out. | Go to step 120 when it stands still. |
| 120 | Forks under the pallet | The forks move right into the cell. | Go to step 130 at the right limit. |
| 130 | Lift from the rack | The platform lifts the pallet. | Go to step 140 when it stands still. |
| 140 | Forks out of the rack | The forks move to the middle. | Go to step 150 at the middle. After the last cell start again with cell 1. |
| 150 | Pallet to the rest position | The crane moves to the rest position. | Go to step 160 when it stands still. |
| 160 | Wait for the unload conveyor | The unload conveyor is empty. | Go to step 170. |
| 170 | Forks over the conveyor | The forks move right. | Go to step 180 at the right limit. |
| 180 | Put the pallet down | The platform goes down. | Go to step 190 when it stands still. |
| 190 | Forks back | The forks move to the middle. | Go to step 20 at the middle. Start the unload conveyor. |

## Interlocks

- The crane moves only when the forks are in the middle.
- The forks move only when the crane stands still.
- A pallet is put on the unload conveyor only when it is free.

## Faults

| Code | Cause | What to do |
|---|---|---|
| 10, 15, 30, 40, 50, 60, 70, 80, 90, 100, 110, 120, 130, 140, 150, 170, 180, 190 | The movement of this step did not finish in 20 s | Free the part, press Reset, then Start |
| 91 | The exit beam is blocked for 15 s | Free the exit, Reset, Start |
| 92 | A pallet does not leave the unload conveyor in 15 s | Free the pallet, Reset, Start |

## Stop, restart and reset

- Stop, E-stop, the selector in Manual, a fault or a stopped simulation end the run. A new Start press is always needed.
- Machine parts hold their position during a stop. Nothing falls and nothing moves by itself.
- Reset works only while the scene is stopped. It clears the fault and the sequence, but it never moves a machine part.
- After a reset the scene first looks for parts that are still inside and clears them.

## Settings

These values are in `DB_AutomatedWarehouse`. They can be changed online.

| Name | Start value | Meaning |
|---|---|---|
| `T_StepLimit` | T#20S | Longest time for a movement |
| `Capacity` | 6 | Cells that are filled before pallets go out, 1 to 54. Tune here. |
| `RestCell` | 55 | Rest position at the conveyors |

## Logic

`Main` [OB1] calls `FB_AutomatedWarehouse` with the instance `DB_AutomatedWarehouse`. All tags are connected at this call.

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

Network 3: Time in the step
// The scene runs and the step did not change.
// Measure how long the step is active.
// A step change or a stop restarts the time, so every wait gets its full time.

["sRun"] ----- ["sStep" == "sLastStep"] ----- [ TON "T_Step", PT = "T_StepLimit" ]
----- [ MOVE "sStep" -> "sLastStep" ]

Network 4: Copy the step
// Every cycle, before the step networks.
// Copy sStep to tStep. The step networks read only the copy.
// Only one step change is possible in one cycle.

----- [ MOVE "sStep" -> "tStep" ]
( ["tStep" == 10]  OR  ["tStep" == 15]  OR  ["tStep" == 30]  OR  ["tStep" == 40]  OR  ["tStep" == 50]  OR  ["tStep" == 60]  OR  ["tStep" == 70]  OR  ["tStep" == 80]  OR  ["tStep" == 90]  OR  ["tStep" == 100]  OR  ["tStep" == 110]  OR  ["tStep" == 120]  OR  ["tStep" == 130]  OR  ["tStep" == 140]  OR  ["tStep" == 150]  OR  ["tStep" == 170]  OR  ["tStep" == 180]  OR  ["tStep" == 190] ) ----- ( "tWatch" )

Network 5: Crane stands still
// Both moving signals are off and the step is active for 0.8 s.
// Make one signal for all steps.
// The crane needs a short time before it reports a movement.

[/"MovingX"] ----- [/"MovingZ"] ----- ["T_Step.ET" >= T#800MS] ----- ( "tStill" )

Network 6: Step 0: Wait for Start
// Scene is running.
// Go to step 10.
// After a reset or a PLC start the sequence begins here.

["tStep" == 0] ----- ["sRun"] ----- [ MOVE 10 -> "sStep" ]

Network 7: Step 10: Forks to the middle
// Both fork outputs are off.
// Go to step 15 when the forks are in the middle.
// The crane must never move with forks out.

["tStep" == 10] ----- ["sRun"] ----- ( R "sLeft" )
["tStep" == 10] ----- ["sRun"] ----- ( R "sRight" )
["tStep" == 10] ----- ["sRun"] ----- ["AtMiddle"] ----- [ MOVE 15 -> "sStep" ]

Network 8: Step 15: Crane to rest
// The crane moves to the rest position.
// Pallet on the forks: go to step 160. Else go to step 20.
// A pallet from before a restart goes out first.

["tStep" == 15] ----- ["sRun"] ----- [ MOVE "RestCell" -> "TargetPosition" ]
["tStep" == 15] ----- ["sRun"] ----- ["tStill"] ----- ["sCarry"] ----- [ MOVE 160 -> "sStep" ]
["tStep" == 15] ----- ["sRun"] ----- ["tStill"] ----- [/"sCarry"] ----- [ MOVE 20 -> "sStep" ]
["tStep" == 15] ----- ["sRun"] ----- ["tStill"] ----- [/"sCarry"] ----- ( R "sLift" )

Network 9: Step 20: Choose the job
// Store: a pallet waits and the rack is not full. Take out: the rack is full, until it is empty.
// Go to step 30 (store) or step 110 (take out).
// The user sees both directions of the warehouse.

["tStep" == 20] ----- ["sRun"] ----- ["sStored" >= "Capacity"] ----- ( S "sEmptying" )
["tStep" == 20] ----- ["sRun"] ----- ["sStored" <= 0] ----- ( R "sEmptying" )
["tStep" == 20] ----- ["sRun"] ----- ["sEmptying"] ----- ["sStored" > 0] ----- [ MOVE 110 -> "sStep" ]
["tStep" == 20] ----- ["sRun"] ----- [/"sEmptying"] ----- ["sStored" < "Capacity"] ----- ["T_Load.Q"] ----- [ MOVE 30 -> "sStep" ]

Network 10: Step 30: Forks to the load conveyor
// The forks move left under the pallet.
// Go to step 40 at the left limit.
// The load conveyor stands still.

["tStep" == 30] ----- ["sRun"] ----- ( S "sLeft" )
["tStep" == 30] ----- ["sRun"] ----- ["AtLeft"] ----- [ MOVE 40 -> "sStep" ]
["tStep" == 30] ----- ["sRun"] ----- ["AtLeft"] ----- ( S "sLift" )
["tStep" == 30] ----- ["sRun"] ----- ["AtLeft"] ----- ( S "sCarry" )

Network 11: Step 40: Lift the pallet
// The platform lifts the pallet.
// Go to step 50 when the platform stands still.
// The pallet is now on the forks.

["tStep" == 40] ----- ["sRun"] ----- ["tStill"] ----- [ MOVE 50 -> "sStep" ]

Network 12: Step 50: Forks back with the pallet
// The forks move to the middle.
// Go to step 60 at the middle.
// The crane must never move with forks out.

["tStep" == 50] ----- ["sRun"] ----- ( R "sLeft" )
["tStep" == 50] ----- ["sRun"] ----- ["AtMiddle"] ----- [ MOVE 60 -> "sStep" ]

Network 13: Step 60: Crane to the free cell
// The crane moves to the next cell for storing.
// Go to step 70 when it stands still.
// The cells are filled in order, 1 to Capacity.

["tStep" == 60] ----- ["sRun"] ----- [ MOVE "sNextIn" -> "TargetPosition" ]
["tStep" == 60] ----- ["sRun"] ----- ["tStill"] ----- [ MOVE 70 -> "sStep" ]

Network 14: Step 70: Forks into the rack
// The forks move right into the cell.
// Go to step 80 at the right limit.
// The stock is counted here, together with the command to put the pallet down.

["tStep" == 70] ----- ["sRun"] ----- ( S "sRight" )
["tStep" == 70] ----- ["sRun"] ----- ["AtRight"] ----- [ MOVE 80 -> "sStep" ]
["tStep" == 70] ----- ["sRun"] ----- ["AtRight"] ----- ( R "sLift" )
["tStep" == 70] ----- ["sRun"] ----- ["AtRight"] ----- ( R "sCarry" )
["tStep" == 70] ----- ["sRun"] ----- ["AtRight"] ----- [ "sStored" + 1 ]
["tStep" == 70] ----- ["sRun"] ----- ["AtRight"] ----- [ "sNextIn" + 1 ]

Network 15: Step 80: Put the pallet down
// The platform goes down.
// Go to step 90 when it stands still.
// The pallet now stands in the cell.

["tStep" == 80] ----- ["sRun"] ----- ["tStill"] ----- [ MOVE 90 -> "sStep" ]

Network 16: Step 90: Forks out of the rack
// The forks move to the middle.
// Go to step 100 at the middle. After the last cell start again with cell 1.
// The crane must never move with forks out.

["tStep" == 90] ----- ["sRun"] ----- ( R "sRight" )
["tStep" == 90] ----- ["sRun"] ----- ["AtMiddle"] ----- [ MOVE 100 -> "sStep" ]
["tStep" == 90] ----- ["sRun"] ----- ["AtMiddle"] ----- ["sNextIn" > "Capacity"] ----- [ MOVE 1 -> "sNextIn" ]

Network 17: Step 100: Crane back to rest
// The crane moves to the rest position.
// Go to step 20 when it stands still.
// Here it is ready for both conveyors.

["tStep" == 100] ----- ["sRun"] ----- [ MOVE "RestCell" -> "TargetPosition" ]
["tStep" == 100] ----- ["sRun"] ----- ["tStill"] ----- [ MOVE 20 -> "sStep" ]

Network 18: Step 110: Crane to the oldest pallet
// The crane moves to the next cell for taking out.
// Go to step 120 when it stands still.
// First in, first out.

["tStep" == 110] ----- ["sRun"] ----- [ MOVE "sNextOut" -> "TargetPosition" ]
["tStep" == 110] ----- ["sRun"] ----- ["tStill"] ----- [ MOVE 120 -> "sStep" ]

Network 19: Step 120: Forks under the pallet
// The forks move right into the cell.
// Go to step 130 at the right limit.
// The stock is counted here, together with the command to lift the pallet.

["tStep" == 120] ----- ["sRun"] ----- ( S "sRight" )
["tStep" == 120] ----- ["sRun"] ----- ["AtRight"] ----- [ MOVE 130 -> "sStep" ]
["tStep" == 120] ----- ["sRun"] ----- ["AtRight"] ----- ( S "sLift" )
["tStep" == 120] ----- ["sRun"] ----- ["AtRight"] ----- ( S "sCarry" )
["tStep" == 120] ----- ["sRun"] ----- ["AtRight"] ----- [ "sStored" - 1 -> "sStored" ]
["tStep" == 120] ----- ["sRun"] ----- ["AtRight"] ----- [ "sNextOut" + 1 ]

Network 20: Step 130: Lift from the rack
// The platform lifts the pallet.
// Go to step 140 when it stands still.
// The pallet is now on the forks.

["tStep" == 130] ----- ["sRun"] ----- ["tStill"] ----- [ MOVE 140 -> "sStep" ]

Network 21: Step 140: Forks out of the rack
// The forks move to the middle.
// Go to step 150 at the middle. After the last cell start again with cell 1.
// The crane must never move with forks out.

["tStep" == 140] ----- ["sRun"] ----- ( R "sRight" )
["tStep" == 140] ----- ["sRun"] ----- ["AtMiddle"] ----- [ MOVE 150 -> "sStep" ]
["tStep" == 140] ----- ["sRun"] ----- ["AtMiddle"] ----- ["sNextOut" > "Capacity"] ----- [ MOVE 1 -> "sNextOut" ]

Network 22: Step 150: Pallet to the rest position
// The crane moves to the rest position.
// Go to step 160 when it stands still.
// The unload conveyor is next to it.

["tStep" == 150] ----- ["sRun"] ----- [ MOVE "RestCell" -> "TargetPosition" ]
["tStep" == 150] ----- ["sRun"] ----- ["tStill"] ----- [ MOVE 160 -> "sStep" ]

Network 23: Step 160: Wait for the unload conveyor
// The unload conveyor is empty.
// Go to step 170.
// Two pallets must never be on one place.

["tStep" == 160] ----- ["sRun"] ----- [/"sUnload"] ----- ["AtUnload"] ----- [ MOVE 170 -> "sStep" ]

Network 24: Step 170: Forks over the conveyor
// The forks move right.
// Go to step 180 at the right limit.
// The unload conveyor stands still.

["tStep" == 170] ----- ["sRun"] ----- ( S "sRight" )
["tStep" == 170] ----- ["sRun"] ----- ["AtRight"] ----- [ MOVE 180 -> "sStep" ]
["tStep" == 170] ----- ["sRun"] ----- ["AtRight"] ----- ( R "sLift" )
["tStep" == 170] ----- ["sRun"] ----- ["AtRight"] ----- ( R "sCarry" )

Network 25: Step 180: Put the pallet down
// The platform goes down.
// Go to step 190 when it stands still.
// The pallet now stands on the unload conveyor.

["tStep" == 180] ----- ["sRun"] ----- ["tStill"] ----- [ MOVE 190 -> "sStep" ]

Network 26: Step 190: Forks back
// The forks move to the middle.
// Go to step 20 at the middle. Start the unload conveyor.
// The conveyor starts only when the forks are away.

["tStep" == 190] ----- ["sRun"] ----- ( R "sRight" )
["tStep" == 190] ----- ["sRun"] ----- ["AtMiddle"] ----- [ MOVE 20 -> "sStep" ]
["tStep" == 190] ----- ["sRun"] ----- ["AtMiddle"] ----- ( S "sUnload" )
["tStep" == 190] ----- ["sRun"] ----- ["AtMiddle"] ----- ( R "sUnloadSeen" )

Network 27: Pallet timers
// A pallet is at the load position, or the unloaded pallet has passed the exit beam.
// Measure 0.5 s and 0.7 s.
// The times ignore the gaps between the feet of the pallet.

["sRun"] ----- [/"AtLoad"] ----- [ TON "T_Load", PT = T#500MS ]
["sRun"] ----- ["sUnload"] ----- [/"AtExit"] ----- ( S "sUnloadSeen" )
["sRun"] ----- ["sUnload"] ----- ["sUnloadSeen"] ----- ["AtExit"] ----- ["AtUnload"] ----- [ TON "T_Unload", PT = T#700MS ]
["T_Unload.Q"] ----- ( R "sUnload" )

Network 28: Unload conveyor in use
// A pallet is on the unload conveyor, but it is not known. Or it does not leave in 15 s.
// Set the unload memory. Start the jam timer.
// After a restart the sensor tells what is still inside.

["sRun"] ----- [/"AtUnload"] ----- [/"sUnload"] ----- ( ["sStep" == 20]  OR  ["sStep" == 160] ) ----- ( S "sUnload" )
["sRun"] ----- ["sUnload"] ----- [ TON "T_UnloadJam", PT = T#15S ]

Network 29: Clear the stock numbers
// Reset is held for 3 s while stopped.
// Set the stock to 0 and start with cell 1.
// Use it after a reset of the Factory I/O scene, when the rack is really empty.

["Reset"] ----- [/"sRun"] ----- [ TON "T_Clear", PT = T#3S ]
["T_Clear.Q"] ----- [ MOVE 0 -> "sStored" ]
["T_Clear.Q"] ----- [ MOVE 1 -> "sNextIn" ]
["T_Clear.Q"] ----- [ MOVE 1 -> "sNextOut" ]
["T_Clear.Q"] ----- ( R "sEmptying" )
["T_Clear.Q"] ----- ( R "sCarry" )

Network 30: Hold the crane after a stop
// The scene stops while the crane moves: steps 15, 60, 100, 110 and 150.
// Move 0 to the target. The crane stops at its position.
// After Start the step gives the target again.

[/"sRun"] ----- ( ["sStep" == 15]  OR  ["sStep" == 60]  OR  ["sStep" == 100]  OR  ["sStep" == 110]  OR  ["sStep" == 150] ) ----- [ MOVE 0 -> "TargetPosition" ]

Network 31: Exit jam timer
// A pallet blocks the exit beam for 15 s.
// Start the jam timer.
// This also finds a beam sensor that is stuck.

["sRun"] ----- [/"AtExit"] ----- [ TON "T_ExitJam", PT = T#15S ]

Network 32: Set the fault
// A movement did not finish in time, or a special fault.
// Set the fault memory. The code is the number of the step that waited.
// The scene stops. The code shows where to look.

["tWatch"] ----- ["T_Step.Q"] ----- [/"sFault"] ----- ( S "sFault" )
["tWatch"] ----- ["T_Step.Q"] ----- [/"sFault"] ----- [ MOVE "sStep" -> "sFaultCode" ]
[/"sFault"] ----- ["T_ExitJam.Q"] ----- ( S "sFault" )
[/"sFault"] ----- ["T_ExitJam.Q"] ----- [ MOVE 91 -> "sFaultCode" ]
[/"sFault"] ----- ["T_UnloadJam.Q"] ----- ( S "sFault" )
[/"sFault"] ----- ["T_UnloadJam.Q"] ----- [ MOVE 92 -> "sFaultCode" ]

Network 33: Reset the memories
// Reset signal is on.
// Go back to the start condition and clear the fault.
// This network is after the set networks, so reset wins.

["tReset"] ----- [ MOVE 0 -> "sStep" ]
["tReset"] ----- ( R "sFault" )
["tReset"] ----- [ MOVE 0 -> "sFaultCode" ]
["tReset"] ----- ( R "sUnload" )
["tReset"] ----- ( R "sUnloadSeen" )

Network 34: Clear without simulation
// The simulation is paused or stopped.
// Reset the memories of the moving parts.
// The Reset button does not clear them, so Reset never moves a machine part.

[/"FIORunning"] ----- ( R "sLeft" )
[/"FIORunning"] ----- ( R "sRight" )
[/"FIORunning"] ----- ( R "sLift" )
[/"FIORunning"] ----- ( R "sCarry" )

Network 35: Input conveyors
// No pallet is at the end of the conveyor.
// Run entry and load conveyor.
// The load conveyor stands still while the forks take the pallet.

["sRun"] ----- ( ["AtEntry"]  OR  ["AtLoad"] ----- ["sStep" <> 30] ----- ["sStep" <> 40] ----- ["sStep" <> 50] ) ----- ( "EntryConveyor" )
["sRun"] ----- ["AtLoad"] ----- ["sStep" <> 30] ----- ["sStep" <> 40] ----- ["sStep" <> 50] ----- ( "LoadConveyor" )

Network 36: Output conveyors
// A pallet was put on the unload conveyor.
// Run unload and exit conveyor.
// The exit conveyor carries the pallet out of the scene.

["sRun"] ----- ["sUnload"] ----- ( "UnloadConveyor" )
["sRun"] ----- ( "ExitConveyor" )

Network 37: Forks and lift
// Memories of forks and lift, set and reset by the steps.
// Move forks and platform.
// The memories hold during a stop and a reset, so no pallet falls.

["sLeft"] ----- [/"sRight"] ----- ( "ForksLeft" )
["sRight"] ----- [/"sLeft"] ----- ( "ForksRight" )
["sLift"] ----- ( "Lift" )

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

The clip plays at 2 times the real speed.

## How to Run

1. In TIA Portal V16, use **Project -> Retrieve** and select the `.zap16` archive in `tia/`.
2. Compile the PLC program (hardware configuration and software).
3. Start **S7-PLCSIM Advanced**, set its instance to use the **Siemens PLCSIM Virtual Ethernet Adapter**, and download the program to the simulated S7-1500. Plain PLCSIM will not work here — the Factory I/O driver needs a real Ethernet endpoint to connect to.
4. In Factory I/O, open the built-in scene **Automated Warehouse** from the scene library.
5. Open **File -> Drivers**, select the **Siemens S7-1200/1500** driver and set the model to **S7-1500**.
6. In the driver configuration set the offset of **Bool Inputs** to **50**. Map `FACTORY I/O (Running)` to the address of `FIO_Running`.
7. Press **Connect**, compare the points with the I/O map, then press **Run** in Factory I/O and put the PLC in RUN.
8. Turn the selector on the panel to **Auto** and press **Start**.

## Status

Done. Test list: [TESTS.md](TESTS.md). Notes: [PROCESS.md](PROCESS.md).
