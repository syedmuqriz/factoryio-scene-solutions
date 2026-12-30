# Pick & Place (Basic)

## Objective

Move items from the entry conveyor to the exit conveyor.

Lesson: Step sequence for a two-axis arm.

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
| Item at entry | `%I50.0` | Input | Diffuse sensor. TRUE when item detected. |
| Item at exit | `%I50.1` | Input | Diffuse sensor. TRUE when item detected. |
| Moving X | `%I50.2` | Input | TRUE while the X axis moves. |
| Moving Z | `%I50.3` | Input | TRUE while the Z axis moves. |
| Item detected | `%I50.4` | Input | Sensor in the gripper. TRUE when it touches an item. |
| Start | `%I50.5` | Input | Push button, NO. TRUE while pressed. |
| Reset | `%I50.6` | Input | Push button, NO. TRUE while pressed. |
| Stop | `%I50.7` | Input | Push button, NC. TRUE when not pressed, FALSE when pressed. |
| Emergency stop | `%I51.0` | Input | Emergency stop, NC. TRUE when not pressed, FALSE when pressed. |
| Auto | `%I51.1` | Input | Selector. TRUE in position Auto. |
| FIO_Running | `%I51.2` | Input | Factory I/O status. TRUE while the simulation runs. |
| Entry conveyor | `%Q0.0` | Output | Conveyor motor. TRUE runs the conveyor. |
| Exit conveyor | `%Q0.1` | Output | Conveyor motor. TRUE runs the conveyor. |
| Move X | `%Q0.2` | Output | X axis of the arm. TRUE moves to the place side, FALSE moves back. |
| Move Z | `%Q0.3` | Output | Z axis of the arm. TRUE moves down, FALSE moves up. |
| Grab | `%Q0.4` | Output | Suction cup. TRUE holds the item. |
| Start light | `%Q0.5` | Output | Button light. TRUE switches it on. |
| Reset light | `%Q0.6` | Output | Button light. TRUE switches it on. |
| Stop light | `%Q0.7` | Output | Button light. TRUE switches it on. |
| Counter | `%QD100` | Output (DInt) | Digital display. Number of moved items. |

Full tag table: [`src/PLC_Tags.xlsx`](src/PLC_Tags.xlsx).

## Sequence

| Step | Name | What happens | Next |
|---|---|---|---|
| 0 | Wait for Start | Scene is running. | Go to step 10. |
| 10 | Arm up | The Z output is off, the arm moves up. | Holding an item: go to step 60. Empty: go to step 15. |
| 15 | Arm to the entry | The X output is off, the arm moves back. | Go to step 20 when the X axis stands still. |
| 20 | Wait for an item | An item is at the entry sensor for 0.3 s. The entry conveyor stands still. | Go to step 30. |
| 30 | Arm down to the item | The arm moves down. | Go to step 40 when the gripper touches the item. |
| 40 | Grab | The suction cup switches on. | Go to step 50 after 0.3 s. |
| 50 | Arm up with the item | The arm moves up. | Go to step 60 when the Z axis stands still. |
| 60 | Arm to the exit | The arm moves to the exit conveyor. | Go to step 70 when the X axis stands still. |
| 70 | Wait for a free place | The place on the exit conveyor is empty. | Go to step 80. |
| 80 | Arm down to the conveyor | The arm moves down. The exit conveyor stands still. | Go to step 90 when the Z axis stands still. |
| 90 | Release | The suction cup switches off. | Count the item and go to step 100 after 0.3 s. |
| 100 | Arm up | The arm moves up. | Go to step 110 when the Z axis stands still. |
| 110 | Arm back to the entry | The arm moves back. | Go to step 20 when the X axis stands still. |

## Interlocks

- X moves only when Z is up.
- The arm goes down at the exit only when the place is free.
- The entry conveyor stands still while the arm picks, the exit conveyor while it places.

## Faults

| Code | Cause | What to do |
|---|---|---|
| 10, 15, 30, 50, 60, 80, 100, 110 | The movement of this step did not finish in 10 s | Free the part, press Reset, then Start |
| 90 | The arm lost the item | Remove the item, Reset, Start |

## Stop, restart and reset

- Stop, E-stop, the selector in Manual, a fault or a stopped simulation end the run. A new Start press is always needed.
- Machine parts hold their position during a stop. Nothing falls and nothing moves by itself.
- Reset works only while the scene is stopped. It clears the fault and the sequence, but it never moves a machine part.
- After a reset the scene first looks for parts that are still inside and clears them.

## Settings

These values are in `DB_PickPlaceBasic`. They can be changed online.

| Name | Start value | Meaning |
|---|---|---|
| `T_StepLimit` | T#10S | Longest time for a movement |

## Logic

`Main` [OB1] calls `FB_PickPlaceBasic` with the instance `DB_PickPlaceBasic`. All tags are connected at this call.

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
( ["tStep" == 10]  OR  ["tStep" == 15]  OR  ["tStep" == 30]  OR  ["tStep" == 50]  OR  ["tStep" == 60]  OR  ["tStep" == 80]  OR  ["tStep" == 100]  OR  ["tStep" == 110] ) ----- ( "tWatch" )

Network 5: Step 0: Wait for Start
// Scene is running.
// Go to step 10.
// After a reset or a PLC start the sequence begins here.

["tStep" == 0] ----- ["sRun"] ----- [ MOVE 10 -> "sStep" ]

Network 6: Step 10: Arm up
// The Z output is off, the arm moves up.
// Holding an item: go to step 60. Empty: go to step 15.
// A held item is not dropped after a restart, it is finished first.

["tStep" == 10] ----- ["sRun"] ----- ( R "sDown" )
["tStep" == 10] ----- ["sRun"] ----- [/"MovingZ"] ----- ["T_Step.ET" >= T#300MS] ----- ["sGrab"] ----- ["ItemDetected"] ----- [ MOVE 60 -> "sStep" ]
["tStep" == 10] ----- ["sRun"] ----- [/"MovingZ"] ----- ["T_Step.ET" >= T#300MS] ----- ( [/"sGrab"]  OR  [/"ItemDetected"] ) ----- [ MOVE 15 -> "sStep" ]
["tStep" == 10] ----- ["sRun"] ----- [/"MovingZ"] ----- ["T_Step.ET" >= T#300MS] ----- ( [/"sGrab"]  OR  [/"ItemDetected"] ) ----- ( R "sGrab" )

Network 7: Step 15: Arm to the entry
// The X output is off, the arm moves back.
// Go to step 20 when the X axis stands still.
// X moves only when the arm is up.

["tStep" == 15] ----- ["sRun"] ----- ( R "sPlaceSide" )
["tStep" == 15] ----- ["sRun"] ----- [/"MovingX"] ----- ["T_Step.ET" >= T#300MS] ----- [ MOVE 20 -> "sStep" ]

Network 8: Step 20: Wait for an item
// An item is at the entry sensor for 0.3 s. The entry conveyor stands still.
// Go to step 30.
// The item must not move when the arm comes down.

["tStep" == 20] ----- ["sRun"] ----- ["ItemAtEntry"] ----- ["T_ItemRest.Q"] ----- [ MOVE 30 -> "sStep" ]

Network 9: Step 30: Arm down to the item
// The arm moves down.
// Go to step 40 when the gripper touches the item.
// Items have different heights, so the sensor ends the movement.

["tStep" == 30] ----- ["sRun"] ----- ( S "sDown" )
["tStep" == 30] ----- ["sRun"] ----- ["ItemDetected"] ----- [ MOVE 40 -> "sStep" ]

Network 10: Step 40: Grab
// The suction cup switches on.
// Go to step 50 after 0.3 s.
// The cup needs a short time to hold the item.

["tStep" == 40] ----- ["sRun"] ----- ( S "sGrab" )
["tStep" == 40] ----- ["sRun"] ----- ["T_Step.ET" >= T#300MS] ----- [ MOVE 50 -> "sStep" ]

Network 11: Step 50: Arm up with the item
// The arm moves up.
// Go to step 60 when the Z axis stands still.
// X must not start before the arm is up.

["tStep" == 50] ----- ["sRun"] ----- ( R "sDown" )
["tStep" == 50] ----- ["sRun"] ----- [/"MovingZ"] ----- ["T_Step.ET" >= T#300MS] ----- [ MOVE 60 -> "sStep" ]

Network 12: Step 60: Arm to the exit
// The arm moves to the exit conveyor.
// Go to step 70 when the X axis stands still.
// The step also starts here after a restart with an item.

["tStep" == 60] ----- ["sRun"] ----- ( S "sPlaceSide" )
["tStep" == 60] ----- ["sRun"] ----- [/"MovingX"] ----- ["T_Step.ET" >= T#300MS] ----- [ MOVE 70 -> "sStep" ]

Network 13: Step 70: Wait for a free place
// The place on the exit conveyor is empty.
// Go to step 80.
// The arm waits up, so it never puts an item on another item.

["tStep" == 70] ----- ["sRun"] ----- [/"ItemAtExit"] ----- [ MOVE 80 -> "sStep" ]

Network 14: Step 80: Arm down to the conveyor
// The arm moves down. The exit conveyor stands still.
// Go to step 90 when the Z axis stands still.
// The item stops on the belt before the arm reaches its end.

["tStep" == 80] ----- ["sRun"] ----- ( S "sDown" )
["tStep" == 80] ----- ["sRun"] ----- [/"MovingZ"] ----- ["T_Step.ET" >= T#300MS] ----- [ MOVE 90 -> "sStep" ]

Network 15: Step 90: Release
// The suction cup switches off.
// Count the item and go to step 100 after 0.3 s.
// The item now lies on the exit conveyor.

["tStep" == 90] ----- ["sRun"] ----- ( R "sGrab" )
["tStep" == 90] ----- ["sRun"] ----- ["T_Step.ET" >= T#300MS] ----- [ MOVE 100 -> "sStep" ]
["tStep" == 90] ----- ["sRun"] ----- ["T_Step.ET" >= T#300MS] ----- [ "Counter" + 1 ]

Network 16: Step 100: Arm up
// The arm moves up.
// Go to step 110 when the Z axis stands still.
// The exit conveyor starts again.

["tStep" == 100] ----- ["sRun"] ----- ( R "sDown" )
["tStep" == 100] ----- ["sRun"] ----- [/"MovingZ"] ----- ["T_Step.ET" >= T#300MS] ----- [ MOVE 110 -> "sStep" ]

Network 17: Step 110: Arm back to the entry
// The arm moves back.
// Go to step 20 when the X axis stands still.
// The cycle is complete.

["tStep" == 110] ----- ["sRun"] ----- ( R "sPlaceSide" )
["tStep" == 110] ----- ["sRun"] ----- [/"MovingX"] ----- ["T_Step.ET" >= T#300MS] ----- [ MOVE 20 -> "sStep" ]

Network 18: Item rests at the entry
// The entry sensor sees an item.
// Measure 0.3 s.
// The conveyor needs a short time to stop.

["sRun"] ----- ["ItemAtEntry"] ----- [ TON "T_ItemRest", PT = T#300MS ]

Network 19: Item lost
// The arm carries an item, but the gripper sensor is off for 0.5 s.
// Start the lost timer.
// The fault network uses it. The arm must not place nothing.

( ["sStep" == 50]  OR  ["sStep" == 60]  OR  ["sStep" == 70] ) ----- ["sRun"] ----- ["sGrab"] ----- [/"ItemDetected"] ----- [ TON "T_Lost", PT = T#500MS ]

Network 20: Set the fault
// A movement did not finish in time, or a special fault.
// Set the fault memory. The code is the number of the step that waited.
// The scene stops. The code shows where to look.

["tWatch"] ----- ["T_Step.Q"] ----- [/"sFault"] ----- ( S "sFault" )
["tWatch"] ----- ["T_Step.Q"] ----- [/"sFault"] ----- [ MOVE "sStep" -> "sFaultCode" ]
[/"sFault"] ----- ["T_Lost.Q"] ----- ( S "sFault" )
[/"sFault"] ----- ["T_Lost.Q"] ----- [ MOVE 90 -> "sFaultCode" ]

Network 21: Suction off without simulation
// The simulation is off, or the item is lost and Reset is pressed.
// Reset the grab memory.
// Reset alone does not drop an item from the arm.

( [/"FIORunning"]  OR  ["tReset"] ----- [/"ItemDetected"] ) ----- ( R "sGrab" )

Network 22: Reset the memories
// Reset signal is on.
// Go back to the start condition and clear the fault.
// This network is after the set networks, so reset wins.

["tReset"] ----- [ MOVE 0 -> "sStep" ]
["tReset"] ----- ( R "sFault" )
["tReset"] ----- [ MOVE 0 -> "sFaultCode" ]
["tReset"] ----- [ MOVE 0 -> "Counter" ]

Network 23: Clear without simulation
// The simulation is paused or stopped.
// Reset the memories of the moving parts.
// The Reset button does not clear them, so Reset never moves a machine part.

[/"FIORunning"] ----- ( R "sDown" )
[/"FIORunning"] ----- ( R "sPlaceSide" )

Network 24: Conveyors
// Entry: no item at the sensor. Exit: always, but not while the arm places an item.
// Run the conveyors.
// The item is picked and placed on a belt that stands still.

["sRun"] ----- [/"ItemAtEntry"] ----- ( "EntryConveyor" )
["sRun"] ----- ["sStep" <> 80] ----- ["sStep" <> 90] ----- ( "ExitConveyor" )

Network 25: Arm
// Memories of the two axes, set and reset by the steps.
// Move the axes.
// The memories hold during a stop and a reset, so the arm keeps its position.

["sDown"] ----- ( "MoveZ" )
["sPlaceSide"] ----- ( "MoveX" )

Network 26: Suction cup
// Grab memory.
// Hold the item.
// The cup stays on during a stop and an E-stop, so the item does not fall.

["sGrab"] ----- ( "Grab" )

Network 27: Button lights
// Run memory and fault memory.
// Start light = running, Stop light = stopped, Reset light = fault.
// The operator sees the state on the panel.

["sRun"] ----- ( "StartLight" )
[/"sRun"] ----- ( "StopLight" )
["sFault"] ----- ( "ResetLight" )
```

## Demo

![Demo](docs/demo.gif)

## How to Run

1. In TIA Portal V16, use **Project -> Retrieve** and select the `.zap16` archive in `tia/`.
2. Compile the PLC program (hardware configuration and software).
3. Start **S7-PLCSIM Advanced**, set its instance to use the **Siemens PLCSIM Virtual Ethernet Adapter**, and download the program to the simulated S7-1500. Plain PLCSIM will not work here — the Factory I/O driver needs a real Ethernet endpoint to connect to.
4. In Factory I/O, open the built-in scene **Pick & Place (Basic)** from the scene library.
5. Open **File -> Drivers**, select the **Siemens S7-1200/1500** driver and set the model to **S7-1500**.
6. In the driver configuration set the offset of **Bool Inputs** to **50**. Map `FACTORY I/O (Running)` to the address of `FIO_Running`.
7. Press **Connect**, compare the points with the I/O map, then press **Run** in Factory I/O and put the PLC in RUN.
8. Turn the selector on the panel to **Auto** and press **Start**.

## Status

Done. Test list: [TESTS.md](TESTS.md). Notes: [PROCESS.md](PROCESS.md).
