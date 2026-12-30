# Assembler (Analog)

## Objective

Put a lid on every base with two analog axes.

Lesson: Analog positions and stop blades.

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
| Item detected | `%I50.0` | Input | Sensor in the gripper. TRUE when it touches a lid. |
| Lid at place | `%I50.1` | Input | Diffuse sensor. TRUE when a lid is at its blade. |
| Base at place | `%I50.2` | Input | Diffuse sensor. TRUE when a base is at its blade. |
| Part leaving | `%I50.3` | Input | Diffuse sensor. TRUE when a finished part leaves. |
| Start | `%I50.4` | Input | Push button, NO. TRUE while pressed. |
| Reset | `%I50.5` | Input | Push button, NO. TRUE while pressed. |
| Stop | `%I50.6` | Input | Push button, NC. TRUE when not pressed, FALSE when pressed. |
| Emergency stop | `%I50.7` | Input | Emergency stop, NC. TRUE when not pressed, FALSE when pressed. |
| Auto | `%I51.0` | Input | Selector. TRUE in position Auto. |
| FIO_Running | `%I51.1` | Input | Factory I/O status. TRUE while the simulation runs. |
| Lids conveyor 1 | `%Q0.0` | Output | Conveyor motor. TRUE runs the conveyor. |
| Stop blade 1 | `%Q0.1` | Output | Stop blade. TRUE raises the blade and stops the item. |
| Lids conveyor 2 | `%Q0.2` | Output | Conveyor motor. TRUE runs the conveyor. |
| Bases conveyor 1 | `%Q0.3` | Output | Conveyor motor. TRUE runs the conveyor. |
| Stop blade 2 | `%Q0.4` | Output | Stop blade. TRUE raises the blade and stops the item. |
| Bases conveyor 2 | `%Q0.5` | Output | Conveyor motor. TRUE runs the conveyor. |
| Grab | `%Q0.6` | Output | Suction cup. TRUE holds the lid. |
| Start light | `%Q0.7` | Output | Button light. TRUE switches it on. |
| Reset light | `%Q1.0` | Output | Button light. TRUE switches it on. |
| Stop light | `%Q1.1` | Output | Button light. TRUE switches it on. |
| X | `%ID100` | Input (Real) | Position of the X axis, 0.0 to 10.0 V. |
| Z | `%ID104` | Input (Real) | Position of the Z axis, 0.0 V = up, 10.0 V = down. |
| Set X | `%QD100` | Output (Real) | Set point of the X axis, 0.0 to 10.0 V. |
| Set Z | `%QD104` | Output (Real) | Set point of the Z axis, 0.0 to 10.0 V. |
| Counter | `%QD108` | Output (DInt) | Digital display. Number of finished parts. |

Full tag table: [`src/PLC_Tags.xlsx`](src/PLC_Tags.xlsx).

## Sequence

| Step | Name | What happens | Next |
|---|---|---|---|
| 0 | Wait for Start | Scene is running. | Go to step 10. |
| 10 | Arm up | Z set point is 0 V. | Go to step 15 when Z is up. |
| 15 | Arm to the lids | X moves to the pick position. | Go to step 18 when X is in position. Suction off. |
| 18 | Clear the station | Both blades are down. The conveyors run until both lanes are clear, at least 3 s. | Then raise the blades and go to step 20. |
| 20 | Wait for lid and base | A lid and a base are at their blades for 0.5 s. | Go to step 30. |
| 30 | Arm down to the lid | Z moves down. | Go to step 40 when the gripper touches the lid. Hold this position. |
| 40 | Grab the lid | The suction cup switches on. | Go to step 60 after 0.3 s. |
| 60 | Arm up with the lid | Z set point is 0 V. | Go to step 70 when Z is up. |
| 70 | Arm to the base | X moves to the place position. | Go to step 80 when X is in position. |
| 80 | Put the lid on | Z moves down. | Go to step 90 when Z stands still. Hold this position. |
| 90 | Release the lid | The suction cup switches off. | Go to step 100 after 0.3 s. |
| 100 | Arm up | Z set point is 0 V. | Go to step 130 when Z is up. |
| 130 | Part to the exit sensor | The base blade goes down, both base conveyors run. X moves back. | Go to step 140 when the part is at the exit sensor. |
| 140 | Part leaves | Base conveyor 2 pulls the part away, conveyor 1 stops after 0.1 s. | When the sensor is clear: raise the blade, count the part, go to step 20. |

## Interlocks

- X moves only when Z is up.
- A blade goes up only when no part is over it.
- The next lid and base stop at the blades.

## Faults

| Code | Cause | What to do |
|---|---|---|
| 10, 15, 18, 30, 60, 70, 80, 100, 130, 140 | The movement of this step did not finish in 10 s | Free the part, press Reset, then Start |
| 91 | The arm lost the lid | Remove the lid, Reset, Start |

## Stop, restart and reset

- Stop, E-stop, the selector in Manual, a fault or a stopped simulation end the run. A new Start press is always needed.
- Machine parts hold their position during a stop. Nothing falls and nothing moves by itself.
- Reset works only while the scene is stopped. It clears the fault and the sequence, but it never moves a machine part.
- After a reset the scene first looks for parts that are still inside and clears them.

## Settings

These values are in `DB_AssemblerAnalog`. They can be changed online.

| Name | Start value | Meaning |
|---|---|---|
| `T_StepLimit` | T#10S | Longest time for a movement |
| `PickX` | 1.1 | Pick position X in V, over the lid. Teach. |
| `PlaceX` | 8.9 | Place position X in V, over the base. Teach. |
| `DownZ` | 10.0 | Lowest Z set point in V |
| `PosTol` | 0.05 | Position tolerance in V |

## Logic

`Main` [OB1] calls `FB_AssemblerAnalog` with the instance `DB_AssemblerAnalog`. All tags are connected at this call.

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
// Compare the X position with the set point.
// The next step starts only when X is inside the tolerance and Z is up.

----- [ "X" - "SetX" -> "tDX" ]
----- [ 0.0 - "PosTol" -> "sTolNeg" ]
["tDX" >= "sTolNeg"] ----- ["tDX" <= "PosTol"] ----- ( "tInPos" )
["Z" <= "PosTol"] ----- ( "tUp" )

Network 4: Z stands still
// Every 0.2 s.
// Compare Z with the last sample.
// The base stops the arm. This works without a taught height.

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
( ["tStep" == 10]  OR  ["tStep" == 15]  OR  ["tStep" == 18]  OR  ["tStep" == 30]  OR  ["tStep" == 60]  OR  ["tStep" == 70]  OR  ["tStep" == 80]  OR  ["tStep" == 100]  OR  ["tStep" == 130]  OR  ["tStep" == 140] ) ----- ( "tWatch" )

Network 7: Step 0: Wait for Start
// Scene is running.
// Go to step 10.
// After a reset or a PLC start the sequence begins here.

["tStep" == 0] ----- ["sRun"] ----- [ MOVE 10 -> "sStep" ]

Network 8: Step 10: Arm up
// Z set point is 0 V.
// Go to step 15 when Z is up.
// The first movement is always up, so nothing is hit.

["tStep" == 10] ----- ["sRun"] ----- [ MOVE 0.0 -> "SetZ" ]
["tStep" == 10] ----- ["sRun"] ----- ["tUp"] ----- ["T_Step.ET" >= T#300MS] ----- [ MOVE 15 -> "sStep" ]

Network 9: Step 15: Arm to the lids
// X moves to the pick position.
// Go to step 18 when X is in position. Suction off.
// A lid from before the restart falls on the lid conveyor.

["tStep" == 15] ----- ["sRun"] ----- [ MOVE "PickX" -> "SetX" ]
["tStep" == 15] ----- ["sRun"] ----- ["tInPos"] ----- ["T_Step.ET" >= T#300MS] ----- [ MOVE 18 -> "sStep" ]
["tStep" == 15] ----- ["sRun"] ----- ["tInPos"] ----- ["T_Step.ET" >= T#300MS] ----- ( R "sGrab" )

Network 10: Step 18: Clear the station
// Both blades are down. The conveyors run until both lanes are clear, at least 3 s.
// Then raise the blades and go to step 20.
// Old lids and bases leave, so the first cycle starts empty.

["tStep" == 18] ----- ["sRun"] ----- ( S "sLidOpen" )
["tStep" == 18] ----- ["sRun"] ----- ( S "sBaseOpen" )
["tStep" == 18] ----- ["sRun"] ----- ["T_LidGone.Q"] ----- ["T_BaseGone.Q"] ----- ["T_Step.ET" >= T#3S] ----- [ MOVE 20 -> "sStep" ]
["tStep" == 18] ----- ["sRun"] ----- ["T_LidGone.Q"] ----- ["T_BaseGone.Q"] ----- ["T_Step.ET" >= T#3S] ----- ( R "sLidOpen" )
["tStep" == 18] ----- ["sRun"] ----- ["T_LidGone.Q"] ----- ["T_BaseGone.Q"] ----- ["T_Step.ET" >= T#3S] ----- ( R "sBaseOpen" )

Network 11: Step 20: Wait for lid and base
// A lid and a base are at their blades for 0.5 s.
// Go to step 30.
// Both parts then rest at the blade.

["tStep" == 20] ----- ["sRun"] ----- [ MOVE "PickX" -> "SetX" ]
["tStep" == 20] ----- ["sRun"] ----- ["T_LidRest.Q"] ----- ["T_BaseRest.Q"] ----- [ MOVE 30 -> "sStep" ]

Network 12: Step 30: Arm down to the lid
// Z moves down.
// Go to step 40 when the gripper touches the lid. Hold this position.
// The sensor ends the movement.

["tStep" == 30] ----- ["sRun"] ----- [ MOVE "DownZ" -> "SetZ" ]
["tStep" == 30] ----- ["sRun"] ----- ["ItemDetected"] ----- [ MOVE 40 -> "sStep" ]
["tStep" == 30] ----- ["sRun"] ----- ["ItemDetected"] ----- [ MOVE "Z" -> "SetZ" ]

Network 13: Step 40: Grab the lid
// The suction cup switches on.
// Go to step 60 after 0.3 s.
// The cup needs a short time to hold the lid.

["tStep" == 40] ----- ["sRun"] ----- ( S "sGrab" )
["tStep" == 40] ----- ["sRun"] ----- ["T_Step.ET" >= T#300MS] ----- [ MOVE 60 -> "sStep" ]

Network 14: Step 60: Arm up with the lid
// Z set point is 0 V.
// Go to step 70 when Z is up.
// X must not start before the arm is up.

["tStep" == 60] ----- ["sRun"] ----- [ MOVE 0.0 -> "SetZ" ]
["tStep" == 60] ----- ["sRun"] ----- ["tUp"] ----- [ MOVE 70 -> "sStep" ]

Network 15: Step 70: Arm to the base
// X moves to the place position.
// Go to step 80 when X is in position.
// The base rests at its blade.

["tStep" == 70] ----- ["sRun"] ----- [ MOVE "PlaceX" -> "SetX" ]
["tStep" == 70] ----- ["sRun"] ----- ["tInPos"] ----- ["T_Step.ET" >= T#300MS] ----- [ MOVE 80 -> "sStep" ]

Network 16: Step 80: Put the lid on
// Z moves down.
// Go to step 90 when Z stands still. Hold this position.
// The base stops the lid.

["tStep" == 80] ----- ["sRun"] ----- [ MOVE "DownZ" -> "SetZ" ]
["tStep" == 80] ----- ["sRun"] ----- ["sZStill"] ----- ["T_Step.ET" >= T#800MS] ----- [ MOVE 90 -> "sStep" ]
["tStep" == 80] ----- ["sRun"] ----- ["sZStill"] ----- ["T_Step.ET" >= T#800MS] ----- [ MOVE "Z" -> "SetZ" ]

Network 17: Step 90: Release the lid
// The suction cup switches off.
// Go to step 100 after 0.3 s.
// The lid now lies on the base.

["tStep" == 90] ----- ["sRun"] ----- ( R "sGrab" )
["tStep" == 90] ----- ["sRun"] ----- ["T_Step.ET" >= T#300MS] ----- [ MOVE 100 -> "sStep" ]

Network 18: Step 100: Arm up
// Z set point is 0 V.
// Go to step 130 when Z is up.
// The part may move only when the arm is up.

["tStep" == 100] ----- ["sRun"] ----- [ MOVE 0.0 -> "SetZ" ]
["tStep" == 100] ----- ["sRun"] ----- ["tUp"] ----- [ MOVE 130 -> "sStep" ]

Network 19: Step 130: Part to the exit sensor
// The base blade goes down, both base conveyors run. X moves back.
// Go to step 140 when the part is at the exit sensor.
// The finished part leaves.

["tStep" == 130] ----- ["sRun"] ----- ( S "sBaseOpen" )
["tStep" == 130] ----- ["sRun"] ----- [ MOVE "PickX" -> "SetX" ]
["tStep" == 130] ----- ["sRun"] ----- ["PartLeaving"] ----- [ MOVE 140 -> "sStep" ]

Network 20: Step 140: Part leaves
// Base conveyor 2 pulls the part away, conveyor 1 stops after 0.1 s.
// When the sensor is clear: raise the blade, count the part, go to step 20.
// The next base stops at the blade.

["tStep" == 140] ----- ["sRun"] ----- [ MOVE "PickX" -> "SetX" ]
["tStep" == 140] ----- ["sRun"] ----- ["T_Out.Q"] ----- ["tInPos"] ----- [ MOVE 20 -> "sStep" ]
["tStep" == 140] ----- ["sRun"] ----- ["T_Out.Q"] ----- ["tInPos"] ----- ( R "sBaseOpen" )
["tStep" == 140] ----- ["sRun"] ----- ["T_Out.Q"] ----- ["tInPos"] ----- [ "Counter" + 1 ]

Network 21: Blade and exit timers
// Lid and base are at the blades, or the finished part has left the sensor.
// Measure 0.5 s and 0.1 s.
// The parts must rest before the arm comes down.

["sRun"] ----- ["sStep" == 20] ----- ["LidAtPlace"] ----- [ TON "T_LidRest", PT = T#500MS ]
["sRun"] ----- ["sStep" == 20] ----- ["BaseAtPlace"] ----- [ TON "T_BaseRest", PT = T#500MS ]
["sRun"] ----- ["sStep" == 140] ----- [/"PartLeaving"] ----- [ TON "T_Out", PT = T#100MS ]

Network 22: Station is clear
// Step 18 runs and the sensors of a lane are clear.
// Measure 0.4 s for each lane.
// The part needs this time to leave the blade. New parts stay behind.

["sRun"] ----- ["sStep" == 18] ----- [/"LidAtPlace"] ----- [ TON "T_LidGone", PT = T#400MS ]
["sRun"] ----- ["sStep" == 18] ----- [/"BaseAtPlace"] ----- [/"PartLeaving"] ----- [ TON "T_BaseGone", PT = T#400MS ]

Network 23: Lid lost
// The arm carries a lid, but the gripper sensor is off for 0.5 s.
// Start the lost timer.
// The arm must not finish a part without a lid.

( ["sStep" == 60]  OR  ["sStep" == 70] ) ----- ["sRun"] ----- [/"ItemDetected"] ----- [ TON "T_Lost", PT = T#500MS ]

Network 24: Set the fault
// A movement did not finish in time, or a special fault.
// Set the fault memory. The code is the number of the step that waited.
// The scene stops. The code shows where to look.

["tWatch"] ----- ["T_Step.Q"] ----- [/"sFault"] ----- ( S "sFault" )
["tWatch"] ----- ["T_Step.Q"] ----- [/"sFault"] ----- [ MOVE "sStep" -> "sFaultCode" ]
[/"sFault"] ----- ["T_Lost.Q"] ----- ( S "sFault" )
[/"sFault"] ----- ["T_Lost.Q"] ----- [ MOVE 91 -> "sFaultCode" ]

Network 25: Hold the axes after a stop
// The scene stops: Stop, E-stop or a fault.
// Move the real position to the set points, one time.
// The arm stands still at once. After Start the step gives the set point again.

["FIORunning"] ----- [/"sRun"] ----- [/"sHold"] ----- [ MOVE "X" -> "SetX" ]
["FIORunning"] ----- [/"sRun"] ----- [/"sHold"] ----- [ MOVE "Z" -> "SetZ" ]
["FIORunning"] ----- [/"sRun"] ----- [/"sHold"] ----- ( S "sHold" )
["sRun"] ----- ( R "sHold" )

Network 26: Suction off without simulation
// The simulation is off, or Reset is pressed and no lid is held.
// Reset the grab memory. Without simulation all set points go to 0 V.
// Reset alone does not drop a lid and does not move an axis.

( [/"FIORunning"]  OR  ["tReset"] ----- [/"ItemDetected"] ) ----- ( R "sGrab" )
[/"FIORunning"] ----- [ MOVE 0.0 -> "SetX" ]
[/"FIORunning"] ----- [ MOVE 0.0 -> "SetZ" ]

Network 27: Reset the memories
// Reset signal is on.
// Go back to the start condition and clear the fault.
// This network is after the set networks, so reset wins.

["tReset"] ----- [ MOVE 0 -> "sStep" ]
["tReset"] ----- ( R "sFault" )
["tReset"] ----- [ MOVE 0 -> "sFaultCode" ]
["tReset"] ----- [ MOVE 0 -> "Counter" ]

Network 28: Clear without simulation
// The simulation is paused or stopped.
// Reset the memories of the moving parts.
// The Reset button does not clear them, so Reset never moves a machine part.

[/"FIORunning"] ----- ( R "sLidOpen" )
[/"FIORunning"] ----- ( R "sBaseOpen" )

Network 29: Stop blades
// Blade memories are off.
// Raise the blades.
// The memories hold during a stop and a reset, so a blade does not lift a part.

["FIORunning"] ----- [/"sLidOpen"] ----- ( "StopBlade1" )
["FIORunning"] ----- [/"sBaseOpen"] ----- ( "StopBlade2" )

Network 30: Lid conveyors
// Conveyor 1: no lid rests at the blade. Conveyor 2: only to clear the station.
// Run the conveyors.
// It stops when a lid rests, so the next lid keeps its distance.

["sRun"] ----- ( ["sStep" == 20] ----- [/"T_LidRest.Q"]  OR  ["sStep" == 18] ----- [/"T_LidGone.Q"] ) ----- ( "LidsConveyor1" )
["sRun"] ----- ["sStep" == 18] ----- ( "LidsConveyor2" )

Network 31: Base conveyors
// Conveyor 1: no base rests at the blade, or a part leaves. Conveyor 2: always in run.
// Run the conveyors.
// It stops when a base rests. It also stops when the part is on conveyor 2, so the next base does not follow it over the blade.

["sRun"] ----- ( ["sStep" == 20] ----- [/"T_BaseRest.Q"]  OR  ["sStep" == 18] ----- [/"T_BaseGone.Q"]  OR  ["sStep" == 130]  OR  ["sStep" == 140] ----- ["T_Step.ET" < T#100MS] ) ----- ( "BasesConveyor1" )
["sRun"] ----- ( "BasesConveyor2" )

Network 32: Suction cup
// Grab memory.
// Hold the lid.
// The cup stays on during a stop and an E-stop, so the lid does not fall.

["sGrab"] ----- ( "Grab" )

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

The clip plays at 1.5 times the real speed.

## How to Run

1. In TIA Portal V16, use **Project -> Retrieve** and select the `.zap16` archive in `tia/`.
2. Compile the PLC program (hardware configuration and software).
3. Start **S7-PLCSIM Advanced**, set its instance to use the **Siemens PLCSIM Virtual Ethernet Adapter**, and download the program to the simulated S7-1500. Plain PLCSIM will not work here — the Factory I/O driver needs a real Ethernet endpoint to connect to.
4. In Factory I/O, open the built-in scene **Assembler (Analog)** from the scene library.
5. Open **File -> Drivers**, select the **Siemens S7-1200/1500** driver and set the model to **S7-1500**.
6. In the driver configuration set the offset of **Bool Inputs** to **50**. Map `FACTORY I/O (Running)` to the address of `FIO_Running`.
7. Press **Connect**, compare the points with the I/O map, then press **Run** in Factory I/O and put the PLC in RUN.
8. Turn the selector on the panel to **Auto** and press **Start**.

## Status

Done. Test list: [TESTS.md](TESTS.md). Notes: [PROCESS.md](PROCESS.md).
