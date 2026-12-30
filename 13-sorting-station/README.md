# Sorting Station

## Objective

Sort blue, green and metal raw material to three chutes.

Lesson: Number from a vision sensor.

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
| At exit | `%I50.0` | Input | Retroreflective beam along the chutes. TRUE when clear, FALSE when a part slides into a chute. |
| Start | `%I50.1` | Input | Push button, NO. TRUE while pressed. |
| Reset | `%I50.2` | Input | Push button, NO. TRUE while pressed. |
| Stop | `%I50.3` | Input | Push button, NC. TRUE when not pressed, FALSE when pressed. |
| Emergency stop | `%I50.4` | Input | Emergency stop, NC. TRUE when not pressed, FALSE when pressed. |
| Auto | `%I50.5` | Input | Selector. TRUE in position Auto. |
| FIO_Running | `%I50.6` | Input | Factory I/O status. TRUE while the simulation runs. |
| Entry conveyor | `%Q0.0` | Output | Conveyor motor. TRUE runs the conveyor. |
| Stop blade | `%Q0.1` | Output | Stop blade. TRUE raises the blade and stops the item. |
| Exit conveyor | `%Q0.2` | Output | Conveyor motor. TRUE runs the conveyor. |
| Sorter 1 turn | `%Q0.3` | Output | Arm of sorter 1. TRUE turns it over the belt. |
| Sorter 1 belt | `%Q0.4` | Output | Belt on the arm of sorter 1. TRUE runs it. |
| Sorter 2 turn | `%Q0.5` | Output | Arm of sorter 2. TRUE turns it over the belt. |
| Sorter 2 belt | `%Q0.6` | Output | Belt on the arm of sorter 2. TRUE runs it. |
| Sorter 3 turn | `%Q0.7` | Output | Arm of sorter 3. TRUE turns it over the belt. |
| Sorter 3 belt | `%Q1.0` | Output | Belt on the arm of sorter 3. TRUE runs it. |
| Start light | `%Q1.1` | Output | Button light. TRUE switches it on. |
| Reset light | `%Q1.2` | Output | Button light. TRUE switches it on. |
| Stop light | `%Q1.3` | Output | Button light. TRUE switches it on. |
| Counter 1 | `%QD100` | Output (DInt) | Digital display. Blue parts. |
| Counter 2 | `%QD104` | Output (DInt) | Digital display. Green parts. |
| Counter 3 | `%QD108` | Output (DInt) | Digital display. Metal parts. |
| Vision sensor | `%ID100` | Input (DInt) | Vision sensor. 0 = nothing. 1 to 3 = blue, 4 to 6 = green, 7 to 9 = metal. |

Full tag table: [`src/PLC_Tags.xlsx`](src/PLC_Tags.xlsx).

## Sequence

1. **Read the part:** A part rests under the vision sensor for 0.5 s and no part is on the way. Store the colour of the part.
2. **Release the part:** The colour is stored for 0.7 s. Set the release memory. The blade goes down.
3. **Part has left the blade:** The part has left the vision sensor during the release. After the pass time raise the blade again.
4. **Part is in the chute:** The part blocks the beam of the chutes (FALSE), then the beam is clear for 0.3 s. The part is in its chute.
5. **Count and clear:** The part is in its chute. Count it and clear the memories.
6. **Watch timers:** Release, way to the chute, or a blocked beam. Measure the three times.
7. **Forget a lost part:** Reset is pressed after fault 20. Clear the memories of the part.
8. **Stop blade:** No release is active. Raise the blade.
9. **Conveyors:** Entry: no part is at the vision sensor, or the part is released. Exit: always in run. Run the conveyors.
10. **Sorter arms:** The colour of the part is stored. Turn the arm of this chute over the belt.
11. **Sorter belts:** The colour of the part is stored and the scene is running. Run the belt on the arm.

## Interlocks

- Only one part is between the blade and the chutes.
- The sorter arm is over the belt before the part comes.
- The blade stays down during a stop in the middle of a release.

## Faults

| Code | Cause | What to do |
|---|---|---|
| 10 | The part does not leave the vision sensor for 5 s after the release | Free the part, Reset, Start |
| 20 | The part does not reach its chute in 12 s | Remove the part, Reset, Start |
| 30 | The beam of the chutes is blocked for 5 s | Free the chute, Reset, Start |

## Stop, restart and reset

- Stop, E-stop, the selector in Manual, a fault or a stopped simulation end the run. A new Start press is always needed.
- Machine parts hold their position during a stop. Nothing falls and nothing moves by itself.
- Reset works only while the scene is stopped. It clears the fault and the sequence, but it never moves a machine part.
- After a reset the scene first looks for parts that are still inside and clears them.

## Settings

These values are in `DB_SortingStation`. They can be changed online.

| Name | Start value | Meaning |
|---|---|---|
| `PassTime` | T#400MS | Time from the vision sensor to behind the blade. Tune here. |

## Logic

`Main` [OB1] calls `FB_SortingStation` with the instance `DB_SortingStation`. All tags are connected at this call.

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

Network 3: Read the part
// A part rests under the vision sensor for 0.5 s and no part is on the way.
// Store the colour of the part.
// The number tells colour and shape. Here only the colour is used.

( ["sBlue"]  OR  ["sGreen"]  OR  ["sMetal"] ) ----- ( "tPart" )
["sRun"] ----- ["VisionSensor" > 0] ----- [/"tPart"] ----- [ TON "T_Read", PT = T#500MS ]
["T_Read.Q"] ----- ["VisionSensor" >= 1] ----- ["VisionSensor" <= 3] ----- ( S "sBlue" )
["T_Read.Q"] ----- ["VisionSensor" >= 4] ----- ["VisionSensor" <= 6] ----- ( S "sGreen" )
["T_Read.Q"] ----- ["VisionSensor" >= 7] ----- ["VisionSensor" <= 9] ----- ( S "sMetal" )

Network 4: Release the part
// The colour is stored for 0.7 s.
// Set the release memory. The blade goes down.
// The sorter arm is already over the belt when the part comes.

["sRun"] ----- ["tPart"] ----- [/"sPassed"] ----- [ TON "T_Arm", PT = T#700MS ]
["T_Arm.Q"] ----- [/"sPassed"] ----- ( S "sRelease" )

Network 5: Part has left the blade
// The part has left the vision sensor during the release.
// After the pass time raise the blade again.
// The next part stops at the vision sensor.

["sRelease"] ----- ["VisionSensor" == 0] ----- ( S "sGone" )
["sRun"] ----- ["sRelease"] ----- ["sGone"] ----- [ TON "T_Pass", PT = "PassTime" ]
["T_Pass.Q"] ----- ( R "sRelease" )
["T_Pass.Q"] ----- ( R "sGone" )
["T_Pass.Q"] ----- ( S "sPassed" )

Network 6: Part is in the chute
// The part blocks the beam of the chutes (FALSE), then the beam is clear for 0.3 s.
// The part is in its chute.
// The beam runs along all three chutes. Only one part is on the way, so one beam is enough.

["sRun"] ----- ["tPart"] ----- ["sGone"] ----- [/"AtExit"] ----- ( S "sInChute" )
["sRun"] ----- ["sPassed"] ----- [/"AtExit"] ----- ( S "sInChute" )
["sRun"] ----- ["sPassed"] ----- ["sInChute"] ----- ["AtExit"] ----- [ TON "T_Chute", PT = T#300MS ]
["T_Chute.Q"] ----- ( "tDone" )

Network 7: Count and clear
// The part is in its chute.
// Count it and clear the memories.
// The next part may be released.

["tDone"] ----- ["sBlue"] ----- [ "Counter1" + 1 ]
["tDone"] ----- ["sGreen"] ----- [ "Counter2" + 1 ]
["tDone"] ----- ["sMetal"] ----- [ "Counter3" + 1 ]
["tDone"] ----- ( R "sBlue" )
["tDone"] ----- ( R "sGreen" )
["tDone"] ----- ( R "sMetal" )
["tDone"] ----- ( R "sPassed" )
["tDone"] ----- ( R "sInChute" )

Network 8: Watch timers
// Release, way to the chute, or a blocked beam.
// Measure the three times.
// This finds a jammed part and a beam that is stuck.

["sRun"] ----- ["sRelease"] ----- [ TON "T_Jam", PT = T#5S ]
["sRun"] ----- ["sPassed"] ----- [ TON "T_Way", PT = T#12S ]
["sRun"] ----- [/"AtExit"] ----- [ TON "T_Beam", PT = T#5S ]

Network 9: Set the fault
// A watch timer is done.
// Set the fault memory and the code: 10 blade, 20 way to the chute, 30 beam.
// The scene stops. The code shows where to look.

["T_Jam.Q"] ----- ( S "sFault" )
["T_Jam.Q"] ----- [ MOVE 10 -> "sFaultCode" ]
["T_Way.Q"] ----- ( S "sFault" )
["T_Way.Q"] ----- [ MOVE 20 -> "sFaultCode" ]
["T_Beam.Q"] ----- ( S "sFault" )
["T_Beam.Q"] ----- [ MOVE 30 -> "sFaultCode" ]

Network 10: Forget a lost part
// Reset is pressed after fault 20.
// Clear the memories of the part.
// The operator has removed the part. Without this the same fault comes again.

["tReset"] ----- ["sFaultCode" == 20] ----- ( R "sBlue" )
["tReset"] ----- ["sFaultCode" == 20] ----- ( R "sGreen" )
["tReset"] ----- ["sFaultCode" == 20] ----- ( R "sMetal" )
["tReset"] ----- ["sFaultCode" == 20] ----- ( R "sPassed" )
["tReset"] ----- ["sFaultCode" == 20] ----- ( R "sInChute" )

Network 11: Reset the memories
// Reset signal is on.
// Go back to the start condition and clear the fault.
// This network is after the set networks, so reset wins.

["tReset"] ----- ( R "sFault" )
["tReset"] ----- [ MOVE 0 -> "sFaultCode" ]
["tReset"] ----- [ MOVE 0 -> "Counter1" ]
["tReset"] ----- [ MOVE 0 -> "Counter2" ]
["tReset"] ----- [ MOVE 0 -> "Counter3" ]

Network 12: Clear without simulation
// The simulation is paused or stopped.
// Reset the memories of the moving parts.
// The Reset button does not clear them, so Reset never moves a machine part.

[/"FIORunning"] ----- ( R "sBlue" )
[/"FIORunning"] ----- ( R "sGreen" )
[/"FIORunning"] ----- ( R "sMetal" )
[/"FIORunning"] ----- ( R "sRelease" )
[/"FIORunning"] ----- ( R "sGone" )
[/"FIORunning"] ----- ( R "sPassed" )
[/"FIORunning"] ----- ( R "sInChute" )

Network 13: Stop blade
// No release is active.
// Raise the blade.
// The blade stays down during a stop in the middle of a release, so it does not lift the part.

["FIORunning"] ----- [/"sRelease"] ----- ( "StopBlade" )

Network 14: Conveyors
// Entry: no part is at the vision sensor, or the part is released. Exit: always in run.
// Run the conveyors.
// A waiting part rests under the vision sensor. So the parts keep their distance.

["sRun"] ----- ( ["VisionSensor" == 0]  OR  ["sRelease"] ----- [/"sGone"] ) ----- ( "EntryConveyor" )
["sRun"] ----- ( "ExitConveyor" )

Network 15: Sorter arms
// The colour of the part is stored.
// Turn the arm of this chute over the belt.
// The arm keeps its position during a stop.

["sBlue"] ----- ( "Sorter1Turn" )
["sGreen"] ----- ( "Sorter2Turn" )
["sMetal"] ----- ( "Sorter3Turn" )

Network 16: Sorter belts
// The colour of the part is stored and the scene is running.
// Run the belt on the arm.
// The belt moves the part into the chute.

["sRun"] ----- ["sBlue"] ----- ( "Sorter1Belt" )
["sRun"] ----- ["sGreen"] ----- ( "Sorter2Belt" )
["sRun"] ----- ["sMetal"] ----- ( "Sorter3Belt" )

Network 17: Button lights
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
4. In Factory I/O, open the built-in scene **Sorting Station** from the scene library. In the scene, open the emitter and select only these parts: raw material blue, green and metal. The template gives other parts and no metal.
5. Open **File -> Drivers**, select the **Siemens S7-1200/1500** driver and set the model to **S7-1500**.
6. In the driver configuration set the offset of **Bool Inputs** to **50**. Map `FACTORY I/O (Running)` to the address of `FIO_Running`. Map also: `Vision sensor` to `%ID100`.
7. Press **Connect**, compare the points with the I/O map, then press **Run** in Factory I/O and put the PLC in RUN.
8. Turn the selector on the panel to **Auto** and press **Start**.

## Status

Done. Test list: [TESTS.md](TESTS.md). Notes: [PROCESS.md](PROCESS.md).
