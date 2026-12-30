# Pick & Place XYZ

## Objective

Put two boxes on every pallet with a three-axis arm.

Lesson: Analog positions for X, Y and Z.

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
| Box at place | `%I50.0` | Input | Retroreflective sensor. TRUE when beam clear, FALSE when a pallet is at the place position. |
| Part at place | `%I50.1` | Input | Retroreflective sensor. TRUE when beam clear, FALSE when a box is at the pick position. |
| Detected | `%I50.2` | Input | Sensor in the gripper. TRUE when it touches a box. |
| C limit | `%I50.3` | Input | TRUE when the gripper rotation is at its limit. |
| Start | `%I50.4` | Input | Push button, NO. TRUE while pressed. |
| Reset | `%I50.5` | Input | Push button, NO. TRUE while pressed. |
| Stop | `%I50.6` | Input | Push button, NC. TRUE when not pressed, FALSE when pressed. |
| Emergency stop | `%I50.7` | Input | Emergency stop, NC. TRUE when not pressed, FALSE when pressed. |
| Auto | `%I51.0` | Input | Selector. TRUE in position Auto. |
| FIO_Running | `%I51.1` | Input | Factory I/O status. TRUE while the simulation runs. |
| Box conveyor | `%Q0.0` | Output | Pallet conveyor. TRUE runs it. |
| Part conveyor | `%Q0.1` | Output | Box conveyor. TRUE runs it. |
| Exit conveyor | `%Q0.2` | Output | Conveyor motor. TRUE runs the conveyor. |
| C + | `%Q0.3` | Output | Gripper rotation. TRUE turns the gripper. |
| Grab | `%Q0.4` | Output | Suction cup. TRUE holds the box. |
| Exit green | `%Q0.5` | Output | Stack light green: a full pallet leaves. |
| Exit yellow | `%Q0.6` | Output | Stack light yellow: the pallet is being filled. |
| Exit red | `%Q0.7` | Output | Stack light red: fault. |
| Start light | `%Q1.0` | Output | Button light. TRUE switches it on. |
| Reset light | `%Q1.1` | Output | Button light. TRUE switches it on. |
| Stop light | `%Q1.2` | Output | Button light. TRUE switches it on. |
| X | `%ID100` | Input (Real) | Position of the X axis, 0.0 to 10.0 V. |
| Y | `%ID104` | Input (Real) | Position of the Y axis, 0.0 to 10.0 V. |
| Z | `%ID108` | Input (Real) | Position of the Z axis, 0.0 V = up, 10.0 V = down. |
| SP X | `%QD100` | Output (Real) | Set point of the X axis, 0.0 to 10.0 V. |
| SP Y | `%QD104` | Output (Real) | Set point of the Y axis, 0.0 to 10.0 V. |
| SP Z | `%QD108` | Output (Real) | Set point of the Z axis, 0.0 to 10.0 V. |
| Counter | `%QD112` | Output (DInt) | Digital display. Number of placed boxes. |

Full tag table: [`src/PLC_Tags.xlsx`](src/PLC_Tags.xlsx).

## Sequence

| Step | Name | What happens | Next |
|---|---|---|---|
| 0 | Wait for Start | Scene is running. | Go to step 10. |
| 10 | Arm up | Z set point is 0 V. | Holding a box: go to step 60. Empty: go to step 15. |
| 15 | Arm to the pick position | X and Y move to the pick position. | Go to step 20 when both are in position. Pallet already full: go to step 100. |
| 20 | Wait for box and pallet | A box and a pallet are at their places (both beams FALSE) for 0.5 s. | Go to step 30. |
| 30 | Arm down to the box | Z moves down. | Go to step 40 when the gripper touches the box. Hold this position. |
| 40 | Grab | The suction cup switches on. | Go to step 50 after 0.3 s. |
| 50 | Arm up with the box | Z set point is 0 V. | Go to step 60 when Z is up. |
| 60 | Arm to the pallet | X and Y move to the place position. The number of boxes selects Y. | Go to step 70 when both are in position and the gripper is turned. |
| 70 | Arm down to the pallet | Z moves down. | Go to step 80 when Z stands still. Hold this position, release the box and count it. |
| 80 | Release | The suction cup is off. | Add one to the display and go to step 90 after 0.3 s. |
| 90 | Arm up | Z set point is 0 V. | Pallet is full: go to step 100. Else go to step 15. |
| 100 | Pallet out | Pallet conveyor and exit conveyor run. | Go to step 15 when the place position is clear, but not before 2 s. |

## Interlocks

- X and Y move only when Z is up.
- Box and pallet stand still while the arm works.
- A full pallet leaves before the next box is placed.

## Faults

| Code | Cause | What to do |
|---|---|---|
| 10, 15, 30, 50, 60, 70, 90, 100 | The movement of this step did not finish in 10 s | Free the part, press Reset, then Start |
| 91 | The arm lost the box | Remove the box, Reset, Start |

## Stop, restart and reset

- Stop, E-stop, the selector in Manual, a fault or a stopped simulation end the run. A new Start press is always needed.
- Machine parts hold their position during a stop. Nothing falls and nothing moves by itself.
- Reset works only while the scene is stopped. It clears the fault and the sequence, but it never moves a machine part.
- After a reset the scene first looks for parts that are still inside and clears them.

## Settings

These values are in `DB_PickPlaceXYZ`. They can be changed online.

| Name | Start value | Meaning |
|---|---|---|
| `T_StepLimit` | T#10S | Longest time for a movement |
| `PickX` | 7.7 | Pick position X in V. Teach. |
| `PickY` | 5.0 | Pick position Y in V. Teach. |
| `PlaceX` | 3.2 | Place position X in V. Teach. |
| `PlaceY1` | 3.0 | Place position Y of box 1 in V. Teach. |
| `PlaceY2` | 7.0 | Place position Y of box 2 in V. Teach. |
| `DownZ` | 10.0 | Lowest Z set point in V |
| `PosTol` | 0.1 | Position tolerance in V |
| `Rotate` | false | TRUE = turn the gripper at the place position |
| `BoxesPerPallet` | 2 | Boxes on one pallet, 1 or 2 |

## Logic

`Main` [OB1] calls `FB_PickPlaceXYZ` with the instance `DB_PickPlaceXYZ`. All tags are connected at this call.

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

Network 3: Axes in position
// Every cycle.
// Compare the position with the set point.
// The next step starts only when X and Y are inside the tolerance and Z is up.

----- [ "X" - "SPX" -> "tDX" ]
----- [ "Y" - "SPY" -> "tDY" ]
----- [ 0.0 - "PosTol" -> "sTolNeg" ]
["tDX" >= "sTolNeg"] ----- ["tDX" <= "PosTol"] ----- ["tDY" >= "sTolNeg"] ----- ["tDY" <= "PosTol"] ----- ( "tInPos" )
["Z" <= "PosTol"] ----- ( "tUp" )

Network 4: Z stands still
// Every 0.2 s.
// Compare Z with the last sample.
// The box on the pallet stops the arm. This works for all box heights.

[/"T_Sample.Q"] ----- [ TON "T_Sample", PT = T#200MS ]
["T_Sample.Q"] ----- [ "Z" - "sZOld" -> "sZDiff" ]
["T_Sample.Q"] ----- [ MOVE "Z" -> "sZOld" ]
["sZDiff" >= -0.02] ----- ["sZDiff" <= 0.02] ----- ( "sZStill" )

Network 5: Time in the step
// The scene runs and the step did not change.
// Measure how long the step is active.
// A step change or a stop restarts the time, so every wait gets its full time.

["sRun"] ----- ["sStep" == "sLastStep"] ----- [ TON "T_Step", PT = "T_StepLimit" ]
----- [ MOVE "sStep" -> "sLastStep" ]

Network 6: Copy the step
// Every cycle, before the step networks.
// Copy sStep to tStep. The step networks read only the copy.
// Only one step change is possible in one cycle.

----- [ MOVE "sStep" -> "tStep" ]
( ["tStep" == 10]  OR  ["tStep" == 15]  OR  ["tStep" == 30]  OR  ["tStep" == 50]  OR  ["tStep" == 60]  OR  ["tStep" == 70]  OR  ["tStep" == 90]  OR  ["tStep" == 100] ) ----- ( "tWatch" )

Network 7: Step 0: Wait for Start
// Scene is running.
// Go to step 10.
// After a reset or a PLC start the sequence begins here.

["tStep" == 0] ----- ["sRun"] ----- [ MOVE 10 -> "sStep" ]

Network 8: Step 10: Arm up
// Z set point is 0 V.
// Holding a box: go to step 60. Empty: go to step 15.
// A held box is not dropped after a restart, it is placed first.

["tStep" == 10] ----- ["sRun"] ----- [ MOVE 0.0 -> "SPZ" ]
["tStep" == 10] ----- ["sRun"] ----- ["tUp"] ----- ["T_Step.ET" >= T#300MS] ----- ["sGrab"] ----- ["Detected"] ----- [ MOVE 60 -> "sStep" ]
["tStep" == 10] ----- ["sRun"] ----- ["tUp"] ----- ["T_Step.ET" >= T#300MS] ----- ( [/"sGrab"]  OR  [/"Detected"] ) ----- [ MOVE 15 -> "sStep" ]
["tStep" == 10] ----- ["sRun"] ----- ["tUp"] ----- ["T_Step.ET" >= T#300MS] ----- ( [/"sGrab"]  OR  [/"Detected"] ) ----- ( R "sGrab" )

Network 9: Step 15: Arm to the pick position
// X and Y move to the pick position.
// Go to step 20 when both are in position. Pallet already full: go to step 100.
// X and Y move only when Z is up.

["tStep" == 15] ----- ["sRun"] ----- [ MOVE "PickX" -> "SPX" ]
["tStep" == 15] ----- ["sRun"] ----- [ MOVE "PickY" -> "SPY" ]
["tStep" == 15] ----- ["sRun"] ----- ( R "sTurn" )
["tStep" == 15] ----- ["sRun"] ----- ["tInPos"] ----- ["T_Step.ET" >= T#300MS] ----- ["sBoxes" < "BoxesPerPallet"] ----- [ MOVE 20 -> "sStep" ]
["tStep" == 15] ----- ["sRun"] ----- ["tInPos"] ----- ["T_Step.ET" >= T#300MS] ----- ["sBoxes" >= "BoxesPerPallet"] ----- [ MOVE 100 -> "sStep" ]

Network 10: Step 20: Wait for box and pallet
// A box and a pallet are at their places (both beams FALSE) for 0.5 s.
// Go to step 30.
// Both conveyors stand still when the arm comes down.

["tStep" == 20] ----- ["sRun"] ----- [/"PartAtPlace"] ----- [/"BoxAtPlace"] ----- ["T_Ready.Q"] ----- [ MOVE 30 -> "sStep" ]

Network 11: Step 30: Arm down to the box
// Z moves down.
// Go to step 40 when the gripper touches the box. Hold this position.
// The sensor ends the movement.

["tStep" == 30] ----- ["sRun"] ----- [ MOVE "DownZ" -> "SPZ" ]
["tStep" == 30] ----- ["sRun"] ----- ["Detected"] ----- [ MOVE 40 -> "sStep" ]
["tStep" == 30] ----- ["sRun"] ----- ["Detected"] ----- [ MOVE "Z" -> "SPZ" ]

Network 12: Step 40: Grab
// The suction cup switches on.
// Go to step 50 after 0.3 s.
// The cup needs a short time to hold the box.

["tStep" == 40] ----- ["sRun"] ----- ( S "sGrab" )
["tStep" == 40] ----- ["sRun"] ----- ["T_Step.ET" >= T#300MS] ----- [ MOVE 50 -> "sStep" ]

Network 13: Step 50: Arm up with the box
// Z set point is 0 V.
// Go to step 60 when Z is up.
// X and Y must not start before the arm is up.

["tStep" == 50] ----- ["sRun"] ----- [ MOVE 0.0 -> "SPZ" ]
["tStep" == 50] ----- ["sRun"] ----- ["tUp"] ----- [ MOVE 60 -> "sStep" ]

Network 14: Step 60: Arm to the pallet
// X and Y move to the place position. The number of boxes selects Y.
// Go to step 70 when both are in position and the gripper is turned.
// Turning is only used when Rotate is TRUE.

["tStep" == 60] ----- ["sRun"] ----- [ MOVE "PlaceX" -> "SPX" ]
["tStep" == 60] ----- ["sRun"] ----- ["sBoxes" == 0] ----- [ MOVE "PlaceY1" -> "SPY" ]
["tStep" == 60] ----- ["sRun"] ----- ["sBoxes" <> 0] ----- [ MOVE "PlaceY2" -> "SPY" ]
["tStep" == 60] ----- ["sRun"] ----- ["Rotate"] ----- ( S "sTurn" )
["tStep" == 60] ----- ["sRun"] ----- ["tInPos"] ----- [/"BoxAtPlace"] ----- ["T_Step.ET" >= T#300MS] ----- ( [/"Rotate"]  OR  ["CLimit"] ----- ["T_Step.ET" >= T#1S] ) ----- [ MOVE 70 -> "sStep" ]

Network 15: Step 70: Arm down to the pallet
// Z moves down.
// Go to step 80 when Z stands still. Hold this position, release the box and count it.
// The pallet stops the box.

["tStep" == 70] ----- ["sRun"] ----- [ MOVE "DownZ" -> "SPZ" ]
["tStep" == 70] ----- ["sRun"] ----- ["sZStill"] ----- ["T_Step.ET" >= T#800MS] ----- [ MOVE 80 -> "sStep" ]
["tStep" == 70] ----- ["sRun"] ----- ["sZStill"] ----- ["T_Step.ET" >= T#800MS] ----- [ MOVE "Z" -> "SPZ" ]
["tStep" == 70] ----- ["sRun"] ----- ["sZStill"] ----- ["T_Step.ET" >= T#800MS] ----- ( R "sGrab" )
["tStep" == 70] ----- ["sRun"] ----- ["sZStill"] ----- ["T_Step.ET" >= T#800MS] ----- [ "sBoxes" + 1 ]

Network 16: Step 80: Release
// The suction cup is off.
// Add one to the display and go to step 90 after 0.3 s.
// The box now stands on the pallet.

["tStep" == 80] ----- ["sRun"] ----- ["T_Step.ET" >= T#300MS] ----- [ MOVE 90 -> "sStep" ]
["tStep" == 80] ----- ["sRun"] ----- ["T_Step.ET" >= T#300MS] ----- [ "Counter" + 1 ]

Network 17: Step 90: Arm up
// Z set point is 0 V.
// Pallet is full: go to step 100. Else go to step 15.
// The pallet may move only when the arm is up.

["tStep" == 90] ----- ["sRun"] ----- [ MOVE 0.0 -> "SPZ" ]
["tStep" == 90] ----- ["sRun"] ----- ["tUp"] ----- ["sBoxes" >= "BoxesPerPallet"] ----- [ MOVE 100 -> "sStep" ]
["tStep" == 90] ----- ["sRun"] ----- ["tUp"] ----- ["sBoxes" < "BoxesPerPallet"] ----- [ MOVE 15 -> "sStep" ]

Network 18: Step 100: Pallet out
// Pallet conveyor and exit conveyor run.
// Go to step 15 when the place position is clear, but not before 2 s.
// The time ignores the gaps between the feet. The next pallet comes close behind.

["tStep" == 100] ----- ["sRun"] ----- ["T_Clear.Q"] ----- ["T_Step.ET" >= T#2S] ----- [ MOVE 15 -> "sStep" ]
["tStep" == 100] ----- ["sRun"] ----- ["T_Clear.Q"] ----- ["T_Step.ET" >= T#2S] ----- [ MOVE 0 -> "sBoxes" ]

Network 19: Place timers
// Box and pallet are at their places, or the pallet leaves.
// Measure 0.5 s and 0.1 s.
// The parts must rest before the arm comes down.

["sRun"] ----- ["sStep" == 20] ----- [/"PartAtPlace"] ----- [/"BoxAtPlace"] ----- [ TON "T_Ready", PT = T#500MS ]
["sRun"] ----- ["sStep" == 100] ----- ["BoxAtPlace"] ----- [ TON "T_Clear", PT = T#100MS ]

Network 20: Box lost
// The arm carries a box, but the gripper sensor is off for 0.5 s.
// Start the lost timer.
// The arm must not place nothing.

( ["sStep" == 50]  OR  ["sStep" == 60] ) ----- ["sRun"] ----- [/"Detected"] ----- [ TON "T_Lost", PT = T#500MS ]

Network 21: Set the fault
// A movement did not finish in time, or a special fault.
// Set the fault memory. The code is the number of the step that waited.
// The scene stops. The code shows where to look.

["tWatch"] ----- ["T_Step.Q"] ----- [/"sFault"] ----- ( S "sFault" )
["tWatch"] ----- ["T_Step.Q"] ----- [/"sFault"] ----- [ MOVE "sStep" -> "sFaultCode" ]
[/"sFault"] ----- ["T_Lost.Q"] ----- ( S "sFault" )
[/"sFault"] ----- ["T_Lost.Q"] ----- [ MOVE 91 -> "sFaultCode" ]

Network 22: Hold the axes after a stop
// The scene stops: Stop, E-stop or a fault.
// Move the real position to the set points, one time.
// The arm stands still at once. After Start the step gives the set point again.

["FIORunning"] ----- [/"sRun"] ----- [/"sHold"] ----- [ MOVE "X" -> "SPX" ]
["FIORunning"] ----- [/"sRun"] ----- [/"sHold"] ----- [ MOVE "Y" -> "SPY" ]
["FIORunning"] ----- [/"sRun"] ----- [/"sHold"] ----- [ MOVE "Z" -> "SPZ" ]
["FIORunning"] ----- [/"sRun"] ----- [/"sHold"] ----- ( S "sHold" )
["sRun"] ----- ( R "sHold" )

Network 23: Suction off without simulation
// The simulation is off, or Reset is pressed and no box is held.
// Reset the grab memory. Without simulation all set points go to 0 V.
// Reset alone does not drop a box and does not move an axis.

( [/"FIORunning"]  OR  ["tReset"] ----- [/"Detected"] ) ----- ( R "sGrab" )
[/"FIORunning"] ----- [ MOVE 0.0 -> "SPX" ]
[/"FIORunning"] ----- [ MOVE 0.0 -> "SPY" ]
[/"FIORunning"] ----- [ MOVE 0.0 -> "SPZ" ]
[/"FIORunning"] ----- [ MOVE 0 -> "sBoxes" ]
[/"FIORunning"] ----- ( R "sTurn" )

Network 24: Reset the memories
// Reset signal is on.
// Go back to the start condition and clear the fault.
// This network is after the set networks, so reset wins.

["tReset"] ----- [ MOVE 0 -> "sStep" ]
["tReset"] ----- ( R "sFault" )
["tReset"] ----- [ MOVE 0 -> "sFaultCode" ]
["tReset"] ----- [ MOVE 0 -> "Counter" ]

Network 25: Box and pallet conveyors
// Nothing is at the place, or the full pallet leaves.
// Run the conveyors.
// Box and pallet stand still while the arm works.

["sRun"] ----- ["PartAtPlace"] ----- ( "PartConveyor" )
["sRun"] ----- ( ["BoxAtPlace"]  OR  ["sStep" == 100] ) ----- ( "BoxConveyor" )
["sRun"] ----- ( "ExitConveyor" )

Network 26: Gripper
// Grab memory and turn memory.
// Hold and turn the box.
// Both stay during a stop and an E-stop, so the box does not fall.

["sGrab"] ----- ( "Grab" )
["sTurn"] ----- ( "CPlus" )

Network 27: Button lights
// Run memory and fault memory.
// Start light = running, Stop light = stopped, Reset light = fault.
// The operator sees the state on the panel.

["sRun"] ----- ( "StartLight" )
[/"sRun"] ----- ( "StopLight" )
["sFault"] ----- ( "ResetLight" )
["sRun"] ----- ["sStep" == 100] ----- ( "ExitGreen" )
["sRun"] ----- ["sStep" <> 100] ----- ( "ExitYellow" )
["sFault"] ----- ( "ExitRed" )
```

## Demo

![Demo](docs/demo.gif)

The clip plays at 2 times the real speed.

## How to Run

1. In TIA Portal V16, use **Project -> Retrieve** and select the `.zap16` archive in `tia/`.
2. Compile the PLC program (hardware configuration and software).
3. Start **S7-PLCSIM Advanced**, set its instance to use the **Siemens PLCSIM Virtual Ethernet Adapter**, and download the program to the simulated S7-1500. Plain PLCSIM will not work here — the Factory I/O driver needs a real Ethernet endpoint to connect to.
4. In Factory I/O, open the built-in scene **Pick & Place XYZ** from the scene library.
5. Open **File -> Drivers**, select the **Siemens S7-1200/1500** driver and set the model to **S7-1500**.
6. In the driver configuration set the offset of **Bool Inputs** to **50**. Map `FACTORY I/O (Running)` to the address of `FIO_Running`.
7. Press **Connect**, compare the points with the I/O map, then press **Run** in Factory I/O and put the PLC in RUN.
8. Turn the selector on the panel to **Auto** and press **Start**.

## Status

Done. Test list: [TESTS.md](TESTS.md). Notes: [PROCESS.md](PROCESS.md).
