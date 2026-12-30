# Palletizer

## Objective

Build layers of boxes on a pallet.

Lesson: Step sequence with rows, layers and an elevator.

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
| Pallet at entry | `%I50.0` | Input | Retroreflective sensor. TRUE when beam clear, FALSE when item detected. |
| Pallet at exit | `%I50.1` | Input | Retroreflective sensor. TRUE when beam clear, FALSE when item detected. |
| Pallet loaded | `%I50.2` | Input | Sensor on the elevator. TRUE when a pallet is loaded. PalletTrueIsClear in the DB turns the meaning. |
| Box at entry | `%I50.3` | Input | Retroreflective sensor. TRUE when beam clear, FALSE when item detected. |
| Pusher limit | `%I50.4` | Input | TRUE when the pusher is at the back or at the front. |
| Plate limit | `%I50.5` | Input | TRUE when the plate is closed or fully open. |
| Clamped | `%I50.6` | Input | TRUE when the clamp is at its front limit. |
| Elevator moving | `%I50.7` | Input | TRUE while the elevator moves. |
| Start | `%I51.0` | Input | Push button, NO. TRUE while pressed. |
| Reset | `%I51.1` | Input | Push button, NO. TRUE while pressed. |
| Stop | `%I51.2` | Input | Push button, NC. TRUE when not pressed, FALSE when pressed. |
| Emergency stop | `%I51.3` | Input | Emergency stop, NC. TRUE when not pressed, FALSE when pressed. |
| Auto | `%I51.4` | Input | Selector. TRUE in position Auto. |
| FIO_Running | `%I51.5` | Input | Factory I/O status. TRUE while the simulation runs. |
| Pallet feeder | `%Q0.0` | Output | Conveyor motor. TRUE runs the conveyor. |
| Load pallet | `%Q0.1` | Output | Chain of the elevator. TRUE moves the pallet in and out. |
| Exit conveyor | `%Q0.2` | Output | Conveyor motor. TRUE runs the conveyor. |
| Move to limit | `%Q0.3` | Output | TRUE = the elevator moves to the end, FALSE = it moves one step. |
| Elevator up | `%Q0.4` | Output | Elevator up. |
| Elevator down | `%Q0.5` | Output | Elevator down. |
| Box feeder | `%Q0.6` | Output | Conveyor motor. TRUE runs the conveyor. |
| Turn | `%Q0.7` | Output | TRUE turns the box at the entry. |
| Push | `%Q1.0` | Output | Pusher. TRUE moves a row onto the plate. |
| Load belt | `%Q1.1` | Output | Belt in front of the pusher. |
| Clamp | `%Q1.2` | Output | TRUE closes the clamp around the layer. |
| Open plate | `%Q1.3` | Output | TRUE opens the plate, the layer goes down on the pallet. |
| Warning light | `%Q1.4` | Output | Light. TRUE switches it on. |
| Start light | `%Q1.5` | Output | Button light. TRUE switches it on. |
| Reset light | `%Q1.6` | Output | Button light. TRUE switches it on. |
| Stop light | `%Q1.7` | Output | Button light. TRUE switches it on. |
| Counter | `%QD100` | Output (DInt) | Digital display. Number of finished pallets. |

Full tag table: [`src/PLC_Tags.xlsx`](src/PLC_Tags.xlsx).

## Sequence

| Step | Name | What happens | Next |
|---|---|---|---|
| 0 | Wait for Start | Scene is running. | Go to step 10. |
| 10 | Pusher back and plate closed | Pusher, plate and clamp go to the start position. | Go to step 15 when pusher and plate are at their limits. |
| 15 | Elevator to the bottom | The elevator moves down to the limit. | A pallet is loaded: go to step 200. Else go to step 20. |
| 20 | Wait for a pallet | A pallet is at the entry beam (FALSE). | Set the layer number to 0. Go to step 40. |
| 40 | Load the pallet | Pallet feeder and elevator chain run. | Go to step 50 when the pallet is on the elevator for 0.5 s. |
| 50 | Pallet to the top | The elevator moves up to the limit. | Go to step 60 when it stands still. |
| 60 | Fill a row | Box feeder and load belt run. | Go to step 65 when the row has all boxes. Layer already full: go to step 90. |
| 65 | Boxes to the end | Only the load belt runs for the row time. | Then start the pusher, count the row and go to step 80. |
| 80 | Push the row | The pusher moves out. | Go to step 85 at the front limit. |
| 85 | Pusher back | The pusher moves back. | Layer is full: go to step 90. Else go to step 60. |
| 90 | Clamp the layer | The clamp closes. | At the front limit: open the plate, count the layer and go to step 100. |
| 100 | Open the plate | The plate opens. | Go to step 110 when it is fully open. The limit is TRUE at both ends, so wait 0.8 s first. |
| 110 | Elevator one step down | The clamp opens and the elevator moves one step down. | Go to step 120 when it stands still. |
| 120 | Close the plate | The plate closes. | Pallet is full: go to step 200. Else go to step 60. |
| 200 | Pallet to the bottom | The elevator moves down to the limit. | Go to step 210 when it stands still. |
| 210 | Pallet out | Elevator chain and exit conveyor run. | Go to step 20 when the exit beam was blocked and is clear. Count only full pallets. |

## Interlocks

- The plate opens only when the pallet is under it.
- The elevator moves only when no layer is falling.
- The belts stand still while the pusher is out.

## Faults

| Code | Cause | What to do |
|---|---|---|
| 10, 15, 40, 50, 65, 80, 85, 90, 100, 110, 120, 200, 210 | The movement of this step did not finish in 15 s | Free the part, press Reset, then Start |
| 91 | A box blocks the entry beam for 5 s | Free the box, Reset, Start. If the sensor was stuck, first take all boxes off the load belt, because they were not counted |

## Stop, restart and reset

- Stop, E-stop, the selector in Manual, a fault or a stopped simulation end the run. A new Start press is always needed.
- Machine parts hold their position during a stop. Nothing falls and nothing moves by itself.
- Reset works only while the scene is stopped. It clears the fault and the sequence, but it never moves a machine part.
- After a reset the scene first looks for parts that are still inside and clears them.

## Settings

These values are in `DB_Palletizer`. They can be changed online.

| Name | Start value | Meaning |
|---|---|---|
| `T_StepLimit` | T#15S | Longest time for a movement |
| `BoxesPerRow` | 2 | Boxes in one row. Check in the scene. |
| `RowsPerLayer` | 3 | Rows in one layer. Check in the scene. |
| `Layers` | 3 | Layers on one pallet |
| `TurnBoxes` | false | TRUE = turn every box |
| `RowTime` | T#2S | Time for the last box to reach the end of the belt. Tune here. |
| `PalletTrueIsClear` | false | Pallet sensor: TRUE = no pallet. FALSE = pallet detected. |

## Logic

`Main` [OB1] calls `FB_Palletizer` with the instance `DB_Palletizer`. All tags are connected at this call.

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

Network 3: Pallet sensors
// Every cycle.
// Make a signal that is on when a pallet is on the elevator. Measure two times.
// The times ignore the gaps between the feet of the pallet.

( ["PalletLoaded"] ----- [/"PalletTrueIsClear"]  OR  [/"PalletLoaded"] ----- ["PalletTrueIsClear"] ) ----- ( "tPallet" )
["sRun"] ----- ["tPallet"] ----- [ TON "T_Loaded", PT = T#500MS ]
["sStep" == 210] ----- [/"PalletAtExit"] ----- ( S "sExitSeen" )
["sRun"] ----- ["sStep" == 210] ----- ["sExitSeen"] ----- ["PalletAtExit"] ----- [/"tPallet"] ----- [ TON "T_Out", PT = T#500MS ]

Network 4: Time in the step
// The scene runs and the step did not change.
// Measure how long the step is active.
// A step change or a stop restarts the time, so every wait gets its full time.

["sRun"] ----- ["sStep" == "sLastStep"] ----- [ TON "T_Step", PT = "T_StepLimit" ]
----- [ MOVE "sStep" -> "sLastStep" ]

Network 5: Copy the step
// Every cycle, before the step networks.
// Copy sStep to tStep. The step networks read only the copy.
// Only one step change is possible in one cycle.

----- [ MOVE "sStep" -> "tStep" ]
( ["tStep" == 10]  OR  ["tStep" == 15]  OR  ["tStep" == 40]  OR  ["tStep" == 50]  OR  ["tStep" == 65]  OR  ["tStep" == 80]  OR  ["tStep" == 85]  OR  ["tStep" == 90]  OR  ["tStep" == 100]  OR  ["tStep" == 110]  OR  ["tStep" == 120]  OR  ["tStep" == 200]  OR  ["tStep" == 210] ) ----- ( "tWatch" )

Network 6: Step 0: Wait for Start
// Scene is running.
// Go to step 10.
// After a reset or a PLC start the sequence begins here.

["tStep" == 0] ----- ["sRun"] ----- [ MOVE 10 -> "sStep" ]

Network 7: Step 10: Pusher back and plate closed
// Pusher, plate and clamp go to the start position.
// Go to step 15 when pusher and plate are at their limits.
// The elevator must not move with an open plate.

["tStep" == 10] ----- ["sRun"] ----- ( R "sPush" )
["tStep" == 10] ----- ["sRun"] ----- ( R "sPlate" )
["tStep" == 10] ----- ["sRun"] ----- ( R "sClamp" )
["tStep" == 10] ----- ["sRun"] ----- ["PusherLimit"] ----- ["PlateLimit"] ----- ["T_Step.ET" >= T#1S500MS] ----- [ MOVE 15 -> "sStep" ]

Network 8: Step 15: Elevator to the bottom
// The elevator moves down to the limit.
// A pallet is loaded: go to step 200. Else go to step 20.
// A pallet from before a restart leaves first.

["tStep" == 15] ----- ["sRun"] ----- [/"ElevatorMoving"] ----- ["T_Step.ET" >= T#500MS] ----- ["tPallet"] ----- [ MOVE 200 -> "sStep" ]
["tStep" == 15] ----- ["sRun"] ----- [/"ElevatorMoving"] ----- ["T_Step.ET" >= T#500MS] ----- [/"tPallet"] ----- [ MOVE 20 -> "sStep" ]

Network 9: Step 20: Wait for a pallet
// A pallet is at the entry beam (FALSE).
// Set the layer number to 0. Go to step 40.
// Rows that already lie on the plate stay counted.

["tStep" == 20] ----- ["sRun"] ----- [/"PalletAtEntry"] ----- [ MOVE 40 -> "sStep" ]
["tStep" == 20] ----- ["sRun"] ----- [/"PalletAtEntry"] ----- [ MOVE 0 -> "sLayers" ]

Network 10: Step 40: Load the pallet
// Pallet feeder and elevator chain run.
// Go to step 50 when the pallet is on the elevator for 0.5 s.
// The pallet must be fully on the elevator.

["tStep" == 40] ----- ["sRun"] ----- ["T_Loaded.Q"] ----- [ MOVE 50 -> "sStep" ]

Network 11: Step 50: Pallet to the top
// The elevator moves up to the limit.
// Go to step 60 when it stands still.
// The first layer needs the pallet just below the plate.

["tStep" == 50] ----- ["sRun"] ----- [/"ElevatorMoving"] ----- ["T_Step.ET" >= T#500MS] ----- [ MOVE 60 -> "sStep" ]

Network 12: Step 60: Fill a row
// Box feeder and load belt run.
// Go to step 65 when the row has all boxes. Layer already full: go to step 90.
// The entry beam counts the boxes.

["tStep" == 60] ----- ["sRun"] ----- ["sRows" >= "RowsPerLayer"] ----- [ MOVE 90 -> "sStep" ]
["tStep" == 60] ----- ["sRun"] ----- ["sRows" < "RowsPerLayer"] ----- ["sBoxes" >= "BoxesPerRow"] ----- [ MOVE 65 -> "sStep" ]

Network 13: Step 65: Boxes to the end
// Only the load belt runs for the row time.
// Then start the pusher, count the row and go to step 80.
// The last box needs time to reach the other boxes.

["tStep" == 65] ----- ["sRun"] ----- ["T_Step.ET" >= "RowTime"] ----- [ MOVE 80 -> "sStep" ]
["tStep" == 65] ----- ["sRun"] ----- ["T_Step.ET" >= "RowTime"] ----- ( S "sPush" )
["tStep" == 65] ----- ["sRun"] ----- ["T_Step.ET" >= "RowTime"] ----- [ "sRows" + 1 ]
["tStep" == 65] ----- ["sRun"] ----- ["T_Step.ET" >= "RowTime"] ----- [ MOVE 0 -> "sBoxes" ]

Network 14: Step 80: Push the row
// The pusher moves out.
// Go to step 85 at the front limit.
// The row moves onto the plate.

["tStep" == 80] ----- ["sRun"] ----- ["PusherLimit"] ----- ["T_Step.ET" >= T#500MS] ----- [ MOVE 85 -> "sStep" ]

Network 15: Step 85: Pusher back
// The pusher moves back.
// Layer is full: go to step 90. Else go to step 60.
// The next row needs the free belt.

["tStep" == 85] ----- ["sRun"] ----- ( R "sPush" )
["tStep" == 85] ----- ["sRun"] ----- ["PusherLimit"] ----- ["T_Step.ET" >= T#500MS] ----- ["sRows" < "RowsPerLayer"] ----- [ MOVE 60 -> "sStep" ]
["tStep" == 85] ----- ["sRun"] ----- ["PusherLimit"] ----- ["T_Step.ET" >= T#500MS] ----- ["sRows" >= "RowsPerLayer"] ----- [ MOVE 90 -> "sStep" ]

Network 16: Step 90: Clamp the layer
// The clamp closes.
// At the front limit: open the plate, count the layer and go to step 100.
// The boxes stand close together before they go down.

["tStep" == 90] ----- ["sRun"] ----- ( S "sClamp" )
["tStep" == 90] ----- ["sRun"] ----- ["Clamped"] ----- [ MOVE 100 -> "sStep" ]
["tStep" == 90] ----- ["sRun"] ----- ["Clamped"] ----- ( S "sPlate" )
["tStep" == 90] ----- ["sRun"] ----- ["Clamped"] ----- [ "sLayers" + 1 ]
["tStep" == 90] ----- ["sRun"] ----- ["Clamped"] ----- [ MOVE 0 -> "sRows" ]

Network 17: Step 100: Open the plate
// The plate opens.
// Go to step 110 when it is fully open. The limit is TRUE at both ends, so wait 0.8 s first.
// The layer goes down on the pallet. The clamp holds it straight.

["tStep" == 100] ----- ["sRun"] ----- ["PlateLimit"] ----- ["T_Step.ET" >= T#800MS] ----- [ MOVE 110 -> "sStep" ]

Network 18: Step 110: Elevator one step down
// The clamp opens and the elevator moves one step down.
// Go to step 120 when it stands still.
// The next layer needs the space above the pallet.

["tStep" == 110] ----- ["sRun"] ----- ( R "sClamp" )
["tStep" == 110] ----- ["sRun"] ----- [/"ElevatorMoving"] ----- ["T_Step.ET" >= T#800MS] ----- [ MOVE 120 -> "sStep" ]

Network 19: Step 120: Close the plate
// The plate closes.
// Pallet is full: go to step 200. Else go to step 60.
// The next layer is built on the closed plate.

["tStep" == 120] ----- ["sRun"] ----- ( R "sPlate" )
["tStep" == 120] ----- ["sRun"] ----- ["PlateLimit"] ----- ["T_Step.ET" >= T#500MS] ----- ["sLayers" < "Layers"] ----- [ MOVE 60 -> "sStep" ]
["tStep" == 120] ----- ["sRun"] ----- ["PlateLimit"] ----- ["T_Step.ET" >= T#500MS] ----- ["sLayers" >= "Layers"] ----- [ MOVE 200 -> "sStep" ]

Network 20: Step 200: Pallet to the bottom
// The elevator moves down to the limit.
// Go to step 210 when it stands still.
// The pallet can only leave at the bottom.

["tStep" == 200] ----- ["sRun"] ----- [/"ElevatorMoving"] ----- ["T_Step.ET" >= T#500MS] ----- [ MOVE 210 -> "sStep" ]
["tStep" == 200] ----- ["sRun"] ----- [/"ElevatorMoving"] ----- ["T_Step.ET" >= T#500MS] ----- ( R "sExitSeen" )

Network 21: Step 210: Pallet out
// Elevator chain and exit conveyor run.
// Go to step 20 when the exit beam was blocked and is clear. Count only full pallets.
// The elevator is free for the next pallet.

["tStep" == 210] ----- ["sRun"] ----- ["T_Out.Q"] ----- ["sLayers" >= "Layers"] ----- [ "Counter" + 1 ]
["tStep" == 210] ----- ["sRun"] ----- ["T_Out.Q"] ----- [ MOVE 20 -> "sStep" ]
["tStep" == 210] ----- ["sRun"] ----- ["T_Out.Q"] ----- ( R "sExitSeen" )

Network 22: Count the boxes
// A box passes the entry beam in step 60.
// Count it when the beam is clear again.
// The feeder stops after the last box of the row.

["sBoxSeen"] ----- ["BoxAtEntry"] ----- ["sStep" == 60] ----- [ "sBoxes" + 1 ]
["sBoxSeen"] ----- ["BoxAtEntry"] ----- ( R "sBoxSeen" )
[/"BoxAtEntry"] ----- ["sRun"] ----- ["sStep" == 60] ----- ( S "sBoxSeen" )

Network 23: Box jam timer
// The feeder runs and a box blocks the entry beam for 5 s.
// Start the jam timer.
// This also finds a beam sensor that is stuck.

["sRun"] ----- ["sStep" == 60] ----- [/"BoxAtEntry"] ----- [ TON "T_BoxJam", PT = T#5S ]

Network 24: Set the fault
// A movement did not finish in time, or a special fault.
// Set the fault memory. The code is the number of the step that waited.
// The scene stops. The code shows where to look.

["tWatch"] ----- ["T_Step.Q"] ----- [/"sFault"] ----- ( S "sFault" )
["tWatch"] ----- ["T_Step.Q"] ----- [/"sFault"] ----- [ MOVE "sStep" -> "sFaultCode" ]
[/"sFault"] ----- ["T_BoxJam.Q"] ----- ( S "sFault" )
[/"sFault"] ----- ["T_BoxJam.Q"] ----- [ MOVE 91 -> "sFaultCode" ]

Network 25: Reset the memories
// Reset signal is on.
// Go back to the start condition and clear the fault.
// This network is after the set networks, so reset wins.

["tReset"] ----- [ MOVE 0 -> "sStep" ]
["tReset"] ----- ( R "sFault" )
["tReset"] ----- [ MOVE 0 -> "sFaultCode" ]
["tReset"] ----- ( R "sBoxSeen" )
["tReset"] ----- ( R "sExitSeen" )
["tReset"] ----- [ MOVE 0 -> "Counter" ]

Network 26: Clear without simulation
// The simulation is paused or stopped.
// Reset the memories of the moving parts.
// The Reset button does not clear them, so Reset never moves a machine part.

[/"FIORunning"] ----- ( R "sPush" )
[/"FIORunning"] ----- ( R "sPlate" )
[/"FIORunning"] ----- ( R "sClamp" )

Network 27: Clear the numbers
// The simulation is paused or stopped.
// Set boxes, rows and layers to 0.
// Reset does not clear them, because the boxes still lie on the plate.

[/"FIORunning"] ----- [ MOVE 0 -> "sBoxes" ]
[/"FIORunning"] ----- [ MOVE 0 -> "sRows" ]
[/"FIORunning"] ----- [ MOVE 0 -> "sLayers" ]

Network 28: Pallet conveyors
// Feeder: no pallet waits, or loading. Chain: loading and unloading. Exit: always in run.
// Run the conveyors.
// When loading, both stop at the pallet sensor, so the pallet does not roll over the edge.

["sRun"] ----- ( ["PalletAtEntry"] ----- ["sStep" <> 40]  OR  ["sStep" == 40] ----- [/"tPallet"] ) ----- ( "PalletFeeder" )
["sRun"] ----- ( ["sStep" == 40] ----- [/"tPallet"]  OR  ["sStep" == 210] ) ----- ( "LoadPallet" )
["sRun"] ----- ( "ExitConveyor" )

Network 29: Elevator
// Up in step 50. Down in steps 15, 110 and 200.
// Move the elevator. MoveToLimit is off only for the single step down.
// The plate is closed or the layer is already down when it moves.

["sRun"] ----- ["sStep" == 50] ----- ( "ElevatorUp" )
["sRun"] ----- ( ["sStep" == 15]  OR  ["sStep" == 110]  OR  ["sStep" == 200] ) ----- ( "ElevatorDown" )
["sRun"] ----- ( ["sStep" == 15]  OR  ["sStep" == 50]  OR  ["sStep" == 200] ) ----- ( "MoveToLimit" )

Network 30: Box belts
// Feeder in step 60 until the row is full. Load belt in steps 60 and 65.
// Run the belts. Turn the boxes when TurnBoxes is on.
// The belts stand still while the pusher is out.

["sRun"] ----- ["sStep" == 60] ----- ["sBoxes" < "BoxesPerRow"] ----- ( "BoxFeeder" )
["sRun"] ----- ( ["sStep" == 60]  OR  ["sStep" == 65] ) ----- ( "LoadBelt" )
["TurnBoxes"] ----- ["sRun"] ----- ( "Turn" )

Network 31: Pusher, clamp and plate
// Memories of the moving parts, set and reset by the steps.
// Move pusher, clamp and plate.
// The memories hold during a stop and a reset, so no layer falls.

["sPush"] ----- ( "Push" )
["sClamp"] ----- ( "Clamp" )
["sPlate"] ----- ( "OpenPlate" )

Network 32: Warning light
// The elevator moves.
// Switch on the warning light.
// Nobody may be near a moving elevator.

["ElevatorMoving"] ----- ( "WarningLight" )

Network 33: Button lights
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
4. In Factory I/O, open the built-in scene **Palletizer** from the scene library.
5. Open **File -> Drivers**, select the **Siemens S7-1200/1500** driver and set the model to **S7-1500**.
6. In the driver configuration set the offset of **Bool Inputs** to **50**. Map `FACTORY I/O (Running)` to the address of `FIO_Running`. Map also: `Counter` to `%QD100`.
7. Press **Connect**, compare the points with the I/O map, then press **Run** in Factory I/O and put the PLC in RUN.
8. Turn the selector on the panel to **Auto** and press **Start**.

## Status

Done. Test list: [TESTS.md](TESTS.md). Notes: [PROCESS.md](PROCESS.md).
