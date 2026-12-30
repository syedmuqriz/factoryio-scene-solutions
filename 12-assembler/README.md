# Assembler

## Objective

Put a lid on every base.

Lesson: Step sequence with two clamps and a two-axis arm.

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
| Moving Z | `%I50.1` | Input | TRUE while the Z axis moves. |
| Item detected | `%I50.2` | Input | Sensor in the gripper. TRUE when it touches an item. |
| Lid at place | `%I50.3` | Input | Diffuse sensor. TRUE when a lid is at the clamp. |
| Lid clamped | `%I50.4` | Input | TRUE when the lid clamp is closed on a lid or at its end. |
| Pos. at limit (lids) | `%I50.5` | Input | TRUE when the lid clamp is raised. |
| Base at place | `%I50.6` | Input | Diffuse sensor. TRUE when a base is at the clamp. |
| Base clamped | `%I50.7` | Input | TRUE when the base clamp is closed on a base or at its end. |
| Pos. at limit (bases) | `%I51.0` | Input | TRUE when the base clamp is raised. |
| Part leaving | `%I51.1` | Input | Diffuse sensor. TRUE when a finished part leaves. |
| Start | `%I51.2` | Input | Push button, NO. TRUE while pressed. |
| Reset | `%I51.3` | Input | Push button, NO. TRUE while pressed. |
| Stop | `%I51.4` | Input | Push button, NC. TRUE when not pressed, FALSE when pressed. |
| Emergency stop | `%I51.5` | Input | Emergency stop, NC. TRUE when not pressed, FALSE when pressed. |
| Auto | `%I51.6` | Input | Selector. TRUE in position Auto. |
| FIO_Running | `%I51.7` | Input | Factory I/O status. TRUE while the simulation runs. |
| Move X | `%Q0.0` | Output | X axis of the arm. TRUE moves to the place side, FALSE moves back. |
| Move Z | `%Q0.1` | Output | Z axis of the arm. TRUE moves down, FALSE moves up. |
| Grab | `%Q0.2` | Output | Suction cup. TRUE holds the item. |
| Lids conveyor | `%Q0.3` | Output | Conveyor motor. TRUE runs the conveyor. |
| Clamp lid | `%Q0.4` | Output | Lid clamp. TRUE closes it. |
| Pos. raise (lids) | `%Q0.5` | Output | Lid clamp. TRUE raises it, so a lid can pass. |
| Bases conveyor | `%Q0.6` | Output | Conveyor motor. TRUE runs the conveyor. |
| Clamp base | `%Q0.7` | Output | Base clamp. TRUE closes it. |
| Pos. raise (bases) | `%Q1.0` | Output | Base clamp. TRUE raises it, so the part can pass. |
| Start light | `%Q1.1` | Output | Button light. TRUE switches it on. |
| Reset light | `%Q1.2` | Output | Button light. TRUE switches it on. |
| Stop light | `%Q1.3` | Output | Button light. TRUE switches it on. |
| Counter | `%QD100` | Output (DInt) | Digital display. Number of finished parts. |
| Moving X | `%I50.0` | Input | TRUE while the X axis moves. |

Full tag table: [`src/PLC_Tags.xlsx`](src/PLC_Tags.xlsx).

## Sequence

| Step | Name | What happens | Next |
|---|---|---|---|
| 0 | Wait for Start | Scene is running. | Go to step 10. |
| 10 | Arm up | The Z output is off, the arm moves up. | Go to step 15 when the Z axis stands still. |
| 15 | Arm to the lids | The X output is off, the arm moves back. | Go to step 17 when the X axis stands still. Suction off. |
| 17 | Raise both clamps | Both clamps open and move up. | Go to step 18 when both are at the upper limit. |
| 18 | Clear the station | The clamps are raised. The conveyors run until both lanes are clear, at least 2 s. | Then go to step 20. |
| 20 | Wait for lid and base | A lid and a base are at their places and clamped. | Go to step 30. |
| 30 | Arm down to the lid | The arm moves down. | Go to step 40 when the gripper touches the lid. |
| 40 | Grab the lid | The suction cup switches on. | Go to step 50 after 0.3 s. |
| 50 | Open the lid clamp | The lid clamp opens. | Go to step 60 when the clamp is off the lid. |
| 60 | Arm up with the lid | The arm moves up. | Go to step 70 when the Z axis stands still. |
| 70 | Arm to the base | The arm moves to the base. | Go to step 80 when the X axis stands still. |
| 80 | Put the lid on | The arm moves down. | Go to step 90 when the Z axis stands still. |
| 90 | Release the lid | The suction cup switches off. | Go to step 100 after 0.3 s. |
| 100 | Arm up | The arm moves up. | Go to step 110 when the Z axis stands still. |
| 110 | Open the base clamp | The base clamp opens. The arm moves back. | Go to step 120 when the clamp is off the part. |
| 120 | Raise the base clamp | The base clamp moves up. | Go to step 130 at the upper limit. |
| 130 | Part to the exit sensor | The base conveyor runs. | Go to step 140 when the part is at the exit sensor. |
| 140 | Part leaves | The base conveyor runs. | Count the part and go to step 150 when the sensor is clear and no base is under the clamp. |
| 150 | Base clamp down | The base clamp moves down. X stands still at the lid side. | Go to step 20. |

## Interlocks

- X moves only when Z is up.
- Close and raise of one clamp never happen together.
- Both conveyors stand still while the arm works.

## Faults

| Code | Cause | What to do |
|---|---|---|
| 10, 15, 17, 18, 30, 50, 60, 70, 80, 100, 110, 120, 130, 140, 150 | The movement of this step did not finish in 10 s | Free the part, press Reset, then Start |
| 90 | The arm lost the lid | Remove the lid, Reset, Start |
| 91 | The lid is at its place but the clamp does not close | Free the clamp, Reset, Start |
| 92 | The base is at its place but the clamp does not close | Free the clamp, Reset, Start |

## Stop, restart and reset

- Stop, E-stop, the selector in Manual, a fault or a stopped simulation end the run. A new Start press is always needed.
- Machine parts hold their position during a stop. Nothing falls and nothing moves by itself.
- Reset works only while the scene is stopped. It clears the fault and the sequence, but it never moves a machine part.
- After a reset the scene first looks for parts that are still inside and clears them.

## Settings

These values are in `DB_Assembler`. They can be changed online.

| Name | Start value | Meaning |
|---|---|---|
| `T_StepLimit` | T#10S | Longest time for a movement |
| `ToStop` | T#300MS | Time from the end of the sensor signal to the stop of the clamp. Tune here. |

## Logic

`Main` [OB1] calls `FB_Assembler` with the instance `DB_Assembler`. All tags are connected at this call.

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
( ["tStep" == 10]  OR  ["tStep" == 15]  OR  ["tStep" == 17]  OR  ["tStep" == 18]  OR  ["tStep" == 30]  OR  ["tStep" == 50]  OR  ["tStep" == 60]  OR  ["tStep" == 70]  OR  ["tStep" == 80]  OR  ["tStep" == 100]  OR  ["tStep" == 110]  OR  ["tStep" == 120]  OR  ["tStep" == 130]  OR  ["tStep" == 140]  OR  ["tStep" == 150] ) ----- ( "tWatch" )

Network 5: Step 0: Wait for Start
// Scene is running.
// Go to step 10.
// After a reset or a PLC start the sequence begins here.

["tStep" == 0] ----- ["sRun"] ----- [ MOVE 10 -> "sStep" ]

Network 6: Step 10: Arm up
// The Z output is off, the arm moves up.
// Go to step 15 when the Z axis stands still.
// The first movement is always up, so nothing is hit.

["tStep" == 10] ----- ["sRun"] ----- ( R "sDown" )
["tStep" == 10] ----- ["sRun"] ----- [/"MovingZ"] ----- ["T_Step.ET" >= T#300MS] ----- [ MOVE 15 -> "sStep" ]

Network 7: Step 15: Arm to the lids
// The X output is off, the arm moves back.
// Go to step 17 when the X axis stands still. Suction off.
// A lid from before the restart falls on the lid conveyor.

["tStep" == 15] ----- ["sRun"] ----- ( R "sPlaceSide" )
["tStep" == 15] ----- ["sRun"] ----- [/"MovingX"] ----- ["T_Step.ET" >= T#300MS] ----- [ MOVE 17 -> "sStep" ]
["tStep" == 15] ----- ["sRun"] ----- [/"MovingX"] ----- ["T_Step.ET" >= T#300MS] ----- ( R "sGrab" )

Network 8: Step 17: Raise both clamps
// Both clamps open and move up.
// Go to step 18 when both are at the upper limit.
// Old parts in the station can then pass.

["tStep" == 17] ----- ["sRun"] ----- ( R "sClampLid" )
["tStep" == 17] ----- ["sRun"] ----- ( R "sClampBase" )
["tStep" == 17] ----- ["sRun"] ----- ( S "sRaiseLid" )
["tStep" == 17] ----- ["sRun"] ----- ( S "sRaiseBase" )
["tStep" == 17] ----- ["sRun"] ----- ["PosAtLimitLids"] ----- ["PosAtLimitBases"] ----- [ MOVE 18 -> "sStep" ]

Network 9: Step 18: Clear the station
// The clamps are raised. The conveyors run until both lanes are clear, at least 2 s.
// Then go to step 20.
// Old lids and bases leave, so the first cycle starts empty.

["tStep" == 18] ----- ["sRun"] ----- ["T_LidGone.Q"] ----- ["T_BaseGone.Q"] ----- ["T_Step.ET" >= T#2S] ----- [ MOVE 20 -> "sStep" ]
["tStep" == 18] ----- ["sRun"] ----- ["T_LidGone.Q"] ----- ["T_BaseGone.Q"] ----- ["T_Step.ET" >= T#2S] ----- ( R "sRaiseLid" )
["tStep" == 18] ----- ["sRun"] ----- ["T_LidGone.Q"] ----- ["T_BaseGone.Q"] ----- ["T_Step.ET" >= T#2S] ----- ( R "sRaiseBase" )

Network 10: Step 20: Wait for lid and base
// A lid and a base are at their places and clamped.
// Go to step 30.
// Both clamps align the parts, so the lid fits.

["tStep" == 20] ----- ["sRun"] ----- ["T_LidStop.Q"] ----- ( S "sClampLid" )
["tStep" == 20] ----- ["sRun"] ----- ["T_LidStop.Q"] ----- ( R "sLidSeen" )
["tStep" == 20] ----- ["sRun"] ----- ["T_LidStop.Q"] ----- ( R "sLidIn" )
["tStep" == 20] ----- ["sRun"] ----- ["T_BaseStop.Q"] ----- ( S "sClampBase" )
["tStep" == 20] ----- ["sRun"] ----- ["T_BaseStop.Q"] ----- ( R "sBaseSeen" )
["tStep" == 20] ----- ["sRun"] ----- ["T_BaseStop.Q"] ----- ( R "sBaseIn" )
["tStep" == 20] ----- ["sRun"] ----- ["sClampLid"] ----- ["LidClamped"] ----- ["sClampBase"] ----- ["BaseClamped"] ----- [ MOVE 30 -> "sStep" ]

Network 11: Step 30: Arm down to the lid
// The arm moves down.
// Go to step 40 when the gripper touches the lid.
// The sensor ends the movement.

["tStep" == 30] ----- ["sRun"] ----- ( S "sDown" )
["tStep" == 30] ----- ["sRun"] ----- ["ItemDetected"] ----- [ MOVE 40 -> "sStep" ]

Network 12: Step 40: Grab the lid
// The suction cup switches on.
// Go to step 50 after 0.3 s.
// The cup needs a short time to hold the lid.

["tStep" == 40] ----- ["sRun"] ----- ( S "sGrab" )
["tStep" == 40] ----- ["sRun"] ----- ["T_Step.ET" >= T#300MS] ----- [ MOVE 50 -> "sStep" ]

Network 13: Step 50: Open the lid clamp
// The lid clamp opens.
// Go to step 60 when the clamp is off the lid.
// The arm must not pull the lid against a closed clamp.

["tStep" == 50] ----- ["sRun"] ----- ( R "sClampLid" )
["tStep" == 50] ----- ["sRun"] ----- [/"LidClamped"] ----- ["T_Step.ET" >= T#300MS] ----- [ MOVE 60 -> "sStep" ]

Network 14: Step 60: Arm up with the lid
// The arm moves up.
// Go to step 70 when the Z axis stands still.
// X must not start before the arm is up.

["tStep" == 60] ----- ["sRun"] ----- ( R "sDown" )
["tStep" == 60] ----- ["sRun"] ----- [/"MovingZ"] ----- ["T_Step.ET" >= T#300MS] ----- [ MOVE 70 -> "sStep" ]

Network 15: Step 70: Arm to the base
// The arm moves to the base.
// Go to step 80 when the X axis stands still.
// The base is still clamped.

["tStep" == 70] ----- ["sRun"] ----- ( S "sPlaceSide" )
["tStep" == 70] ----- ["sRun"] ----- [/"MovingX"] ----- ["T_Step.ET" >= T#300MS] ----- [ MOVE 80 -> "sStep" ]

Network 16: Step 80: Put the lid on
// The arm moves down.
// Go to step 90 when the Z axis stands still.
// The base stops the lid.

["tStep" == 80] ----- ["sRun"] ----- ( S "sDown" )
["tStep" == 80] ----- ["sRun"] ----- [/"MovingZ"] ----- ["T_Step.ET" >= T#300MS] ----- [ MOVE 90 -> "sStep" ]

Network 17: Step 90: Release the lid
// The suction cup switches off.
// Go to step 100 after 0.3 s.
// The lid now lies on the base.

["tStep" == 90] ----- ["sRun"] ----- ( R "sGrab" )
["tStep" == 90] ----- ["sRun"] ----- ["T_Step.ET" >= T#300MS] ----- [ MOVE 100 -> "sStep" ]

Network 18: Step 100: Arm up
// The arm moves up.
// Go to step 110 when the Z axis stands still.
// Only then the base clamp may open.

["tStep" == 100] ----- ["sRun"] ----- ( R "sDown" )
["tStep" == 100] ----- ["sRun"] ----- [/"MovingZ"] ----- ["T_Step.ET" >= T#300MS] ----- [ MOVE 110 -> "sStep" ]

Network 19: Step 110: Open the base clamp
// The base clamp opens. The arm moves back.
// Go to step 120 when the clamp is off the part.
// The clamp must be open before it is raised.

["tStep" == 110] ----- ["sRun"] ----- ( R "sClampBase" )
["tStep" == 110] ----- ["sRun"] ----- ( R "sPlaceSide" )
["tStep" == 110] ----- ["sRun"] ----- [/"BaseClamped"] ----- ["T_Step.ET" >= T#300MS] ----- [ MOVE 120 -> "sStep" ]

Network 20: Step 120: Raise the base clamp
// The base clamp moves up.
// Go to step 130 at the upper limit.
// The finished part can now pass below.

["tStep" == 120] ----- ["sRun"] ----- ( S "sRaiseBase" )
["tStep" == 120] ----- ["sRun"] ----- ["PosAtLimitBases"] ----- [ MOVE 130 -> "sStep" ]

Network 21: Step 130: Part to the exit sensor
// The base conveyor runs.
// Go to step 140 when the part is at the exit sensor.
// The part leaves the clamp.

["tStep" == 130] ----- ["sRun"] ----- ["PartLeaving"] ----- [ MOVE 140 -> "sStep" ]

Network 22: Step 140: Part leaves
// The base conveyor runs.
// Count the part and go to step 150 when the sensor is clear and no base is under the clamp.
// A base that is already under the clamp leaves too, or the clamp would hit it.

["tStep" == 140] ----- ["sRun"] ----- ["sBaseFree"] ----- ["T_Step.ET" >= T#200MS] ----- [ MOVE 150 -> "sStep" ]
["tStep" == 140] ----- ["sRun"] ----- ["sBaseFree"] ----- ["T_Step.ET" >= T#200MS] ----- [ "Counter" + 1 ]

Network 23: Step 150: Base clamp down
// The base clamp moves down. X stands still at the lid side.
// Go to step 20.
// The station is ready for the next lid and base.

["tStep" == 150] ----- ["sRun"] ----- ( R "sRaiseBase" )
["tStep" == 150] ----- ["sRun"] ----- [/"PosAtLimitBases"] ----- [/"MovingX"] ----- ["T_Step.ET" >= T#300MS] ----- [ MOVE 20 -> "sStep" ]

Network 24: Parts to the stop
// Step 20: a lid or a base was at the sensor and the sensor is clear again.
// Measure the time to the stop of the clamp.
// The sensor is before the clamp. The part is at the stop only after it has passed the sensor.

["sRun"] ----- ["sStep" == 20] ----- ["LidAtPlace"] ----- [/"sClampLid"] ----- ( S "sLidSeen" )
["sStep" == 20] ----- ["sLidSeen"] ----- [/"LidAtPlace"] ----- ( S "sLidIn" )
["sStep" == 20] ----- ["sBaseSeen"] ----- [/"BaseAtPlace"] ----- ( S "sBaseIn" )
["sRun"] ----- ["sStep" == 20] ----- ["sLidIn"] ----- [ TON "T_LidStop", PT = "ToStop" ]
["sRun"] ----- ["sStep" == 20] ----- ["sBaseIn"] ----- [ TON "T_BaseStop", PT = "ToStop" ]

Network 25: Clamp timers
// A clamp is on or a sensor is blocked, but the clamp does not report closed.
// Measure the time.
// A clamp that is stuck, or a sensor that is stuck on, is found here.

["sRun"] ----- ["sStep" == 20] ----- ( ["sClampLid"]  OR  ["LidAtPlace"] ) ----- [/"LidClamped"] ----- [ TON "T_LidIn", PT = T#5S ]
["sRun"] ----- ["sStep" == 20] ----- ( ["sClampBase"]  OR  ["BaseAtPlace"] ) ----- [/"BaseClamped"] ----- [ TON "T_BaseIn", PT = T#5S ]

Network 26: Lid lane is clear
// Step 18 runs. A lid that leaves the lid sensor starts the time again.
// Measure 0.9 s since the last lid has passed the sensor.
// A lid needs this time to pass the raised clamp. The next lid may already be at the sensor.

["sRun"] ----- ["sStep" == 18] ----- ( [/"sLidOld"]  OR  ["LidAtPlace"] ) ----- [ TON "T_LidGone", PT = T#900MS ]
["LidAtPlace"] ----- ( "sLidOld" )

Network 27: Base between the sensors
// A base is at the base sensor, or the exit sensor goes on.
// Remember a base between the two sensors. The exit sensor clears the memory.
// The clamp must not go down on a base.

["sRun"] ----- ( ["sStep" == 18]  OR  ["sStep" == 130]  OR  ["sStep" == 140] ) ----- ["PartLeaving"] ----- [/"sLeaveOld"] ----- ( R "sBaseSeen" )
["PartLeaving"] ----- ( "sLeaveOld" )
["sRun"] ----- ( ["sStep" == 18]  OR  ["sStep" == 20]  OR  ["sStep" == 130]  OR  ["sStep" == 140] ) ----- ["BaseAtPlace"] ----- [/"sClampBase"] ----- [/"sBaseIn"] ----- ( S "sBaseSeen" )
[/"PartLeaving"] ----- ( ["BaseAtPlace"]  OR  [/"sBaseSeen"] ) ----- ( "sBaseFree" )
["sRun"] ----- ["sStep" == 18] ----- ["sBaseFree"] ----- [ TON "T_BaseGone", PT = T#200MS ]

Network 28: Lid lost
// The arm carries a lid, but the gripper sensor is off for 0.5 s.
// Start the lost timer.
// The arm must not finish a part without a lid.

( ["sStep" == 60]  OR  ["sStep" == 70] ) ----- ["sRun"] ----- [/"ItemDetected"] ----- [ TON "T_Lost", PT = T#500MS ]

Network 29: Set the fault
// A movement did not finish in time, or a special fault.
// Set the fault memory. The code is the number of the step that waited.
// The scene stops. The code shows where to look.

["tWatch"] ----- ["T_Step.Q"] ----- [/"sFault"] ----- ( S "sFault" )
["tWatch"] ----- ["T_Step.Q"] ----- [/"sFault"] ----- [ MOVE "sStep" -> "sFaultCode" ]
[/"sFault"] ----- ["T_Lost.Q"] ----- ( S "sFault" )
[/"sFault"] ----- ["T_Lost.Q"] ----- [ MOVE 90 -> "sFaultCode" ]
[/"sFault"] ----- ["T_LidIn.Q"] ----- ( S "sFault" )
[/"sFault"] ----- ["T_LidIn.Q"] ----- [ MOVE 91 -> "sFaultCode" ]
[/"sFault"] ----- ["T_BaseIn.Q"] ----- ( S "sFault" )
[/"sFault"] ----- ["T_BaseIn.Q"] ----- [ MOVE 92 -> "sFaultCode" ]

Network 30: Suction off without simulation
// The simulation is off, or Reset is pressed and no lid is held.
// Reset the grab memory.
// Reset alone does not drop a lid from the arm.

( [/"FIORunning"]  OR  ["tReset"] ----- [/"ItemDetected"] ) ----- ( R "sGrab" )

Network 31: Reset the memories
// Reset signal is on.
// Go back to the start condition and clear the fault.
// This network is after the set networks, so reset wins.

["tReset"] ----- [ MOVE 0 -> "sStep" ]
["tReset"] ----- ( R "sFault" )
["tReset"] ----- [ MOVE 0 -> "sFaultCode" ]
["tReset"] ----- ( R "sLidSeen" )
["tReset"] ----- ( R "sBaseSeen" )
["tReset"] ----- ( R "sLidIn" )
["tReset"] ----- ( R "sBaseIn" )
["tReset"] ----- [ MOVE 0 -> "Counter" ]

Network 32: Clear without simulation
// The simulation is paused or stopped.
// Reset the memories of the moving parts.
// The Reset button does not clear them, so Reset never moves a machine part.

[/"FIORunning"] ----- ( R "sDown" )
[/"FIORunning"] ----- ( R "sPlaceSide" )
[/"FIORunning"] ----- ( R "sClampLid" )
[/"FIORunning"] ----- ( R "sClampBase" )
[/"FIORunning"] ----- ( R "sRaiseLid" )
[/"FIORunning"] ----- ( R "sRaiseBase" )

Network 33: Lid conveyor
// The lid clamp is not closed while the station waits, or the station is cleared.
// Run the lid conveyor.
// It stands still while the arm works, so no lid moves under the arm.

["sRun"] ----- ( ["sStep" == 20] ----- [/"sClampLid"]  OR  ["sStep" == 18] ----- ( [/"T_LidGone.Q"]  OR  ["T_Step.ET" < T#2S] ) ) ----- ( "LidsConveyor" )

Network 34: Base conveyor
// The base clamp is not closed while the station waits, or a part leaves.
// Run the base conveyor.
// It stands still while the lid is put on.

["sRun"] ----- ( ["sStep" == 20] ----- [/"sClampBase"]  OR  ["sStep" == 18] ----- ( [/"T_BaseGone.Q"]  OR  ["T_Step.ET" < T#2S] )  OR  ["sStep" == 130]  OR  ["sStep" == 140] ) ----- ( "BasesConveyor" )

Network 35: Clamps
// Memories of the clamps, set and reset by the steps.
// Close or raise the clamps.
// The memories hold during a stop and a reset. Close and raise never happen together.

["sClampLid"] ----- [/"sRaiseLid"] ----- ( "ClampLid" )
["sRaiseLid"] ----- ( "PosRaiseLids" )
["sClampBase"] ----- [/"sRaiseBase"] ----- ( "ClampBase" )
["sRaiseBase"] ----- ( "PosRaiseBases" )

Network 36: Arm
// Memories of the two axes, set and reset by the steps.
// Move the axes.
// The memories hold during a stop and a reset, so the arm keeps its position.

["sDown"] ----- ( "MoveZ" )
["sPlaceSide"] ----- ( "MoveX" )

Network 37: Suction cup
// Grab memory.
// Hold the lid.
// The cup stays on during a stop and an E-stop, so the lid does not fall.

["sGrab"] ----- ( "Grab" )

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

The clip plays at 1.5 times the real speed.

## How to Run

1. In TIA Portal V16, use **Project -> Retrieve** and select the `.zap16` archive in `tia/`.
2. Compile the PLC program (hardware configuration and software).
3. Start **S7-PLCSIM Advanced**, set its instance to use the **Siemens PLCSIM Virtual Ethernet Adapter**, and download the program to the simulated S7-1500. Plain PLCSIM will not work here — the Factory I/O driver needs a real Ethernet endpoint to connect to.
4. In Factory I/O, open the built-in scene **Assembler** from the scene library.
5. Open **File -> Drivers**, select the **Siemens S7-1200/1500** driver and set the model to **S7-1500**.
6. In the driver configuration set the offset of **Bool Inputs** to **50**. Map `FACTORY I/O (Running)` to the address of `FIO_Running`. Map also: `Moving X` to `%I50.0`.
7. Press **Connect**, compare the points with the I/O map, then press **Run** in Factory I/O and put the PLC in RUN.
8. Turn the selector on the panel to **Auto** and press **Start**.

## Status

Done. Test list: [TESTS.md](TESTS.md). Notes: [PROCESS.md](PROCESS.md).
