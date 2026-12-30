# Buffer Station

## Objective

Keep boxes in a buffer and release them one by one.

Lesson: Analog values. The potentiometer sets the speed of the buffer conveyor.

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
| At buffer entry | `%I50.0` | Input | Diffuse sensor. TRUE when item detected. |
| At buffer exit | `%I50.1` | Input | Retroreflective sensor. TRUE when beam clear, FALSE when item detected. |
| At exit | `%I50.2` | Input | Retroreflective sensor. TRUE when beam clear, FALSE when item detected. |
| Start | `%I50.3` | Input | Push button, NO. TRUE while pressed. |
| Reset | `%I50.4` | Input | Push button, NO. TRUE while pressed. |
| Stop | `%I50.5` | Input | Push button, NC. TRUE when not pressed, FALSE when pressed. |
| Auto | `%I50.6` | Input | Selector. TRUE in position Auto. |
| Emergency stop | `%I50.7` | Input | Emergency stop, NC. TRUE when not pressed, FALSE when pressed. |
| FIO_Running | `%I51.0` | Input | Factory I/O status. TRUE while the simulation runs. |
| Stop blade | `%Q0.0` | Output | Stop blade. TRUE raises the blade and stops the item. |
| Start light | `%Q0.1` | Output | Button light. TRUE switches it on. |
| Reset light | `%Q0.2` | Output | Button light. TRUE switches it on. |
| Stop light | `%Q0.3` | Output | Button light. TRUE switches it on. |
| Buffer Vel. | `%ID100` | Input (Real) | Potentiometer, 0.0 to 10.0 V. Speed of the buffer conveyor. |
| Buffer conveyor | `%QD100` | Output (Real) | Speed of the buffer conveyor, 0.0 to 10.0 V. |
| Exit conveyor | `%QD104` | Output (Real) | Speed of the exit conveyor, 0.0 to 10.0 V. |
| Counter | `%QD108` | Output (DInt) | Digital display. Number of released boxes. |

Full tag table: [`src/PLC_Tags.xlsx`](src/PLC_Tags.xlsx).

## Sequence

1. **Speed from the potentiometer:** Every cycle. Scale 0 to 10 V of the potentiometer to 1 to 5 V for the conveyor.
2. **Empty the exit conveyor first:** Running after a reset or a PLC start. Run the exit conveyor for 8 s before the first release.
3. **Release one box:** A box rests at the blade (beam blocked, FALSE) and the exit conveyor is empty. Set the release memory. The blade goes down.
4. **Box has left the buffer:** The beam before the blade is clear for the first time in a release. Wait the PassTime, then reset the release memory and count the box.
5. **Box has left the exit conveyor:** The box blocks the exit beam and then the beam is clear. Reset the memory of the exit conveyor.
6. **Jam timers:** Conveyors run, but a box does not move on. Measure the time at the blade, on the exit conveyor and at the entry sensor.
7. **Stop blade:** No release is active. Raise the blade.
8. **Buffer conveyor:** Stopped: 0 V. Running: speed from the potentiometer. Release: fixed speed. Move the speed to the output. The last active line wins.
9. **Exit conveyor:** Scene is running. Move the exit speed to the output, else 0 V.

## Interlocks

- A box is released only when the exit conveyor is empty.
- The blade goes up again before the next box reaches it.
- The blade stays down during a stop in the middle of a release, so it does not lift a box.

## Faults

| Code | Cause | What to do |
|---|---|---|
| 10 | A box does not leave the blade, or the beam at the blade is stuck | Free the box, Reset, Start |
| 20 | A box does not leave the exit conveyor | Free the box, Reset, Start |
| 30 | The entry beam stays blocked | Free the box, Reset, Start |

## Stop, restart and reset

- Stop, E-stop, the selector in Manual, a fault or a stopped simulation end the run. A new Start press is always needed.
- Machine parts hold their position during a stop. Nothing falls and nothing moves by itself.
- Reset works only while the scene is stopped. It clears the fault and the sequence, but it never moves a machine part.
- After a reset the scene first looks for parts that are still inside and clears them.

## Settings

These values are in `DB_BufferStation`. They can be changed online.

| Name | Start value | Meaning |
|---|---|---|
| `ReleaseSpeed` | 2.0 | Buffer speed while a box leaves, V |
| `ExitSpeed` | 3.0 | Exit conveyor speed, V |
| `PassTime` | T#250MS | Time from the beam to behind the blade. Tune here. |

## Logic

`Main` [OB1] calls `FB_BufferStation` with the instance `DB_BufferStation`. All tags are connected at this call.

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

Network 3: Speed from the potentiometer
// Every cycle.
// Scale 0 to 10 V of the potentiometer to 1 to 5 V for the conveyor.
// The conveyor never stands still in run, and a box does not hit the blade at full speed.

----- [ NORM_X + SCALE_X "BufferVel" (0.0 to 10.0) -> "sSpeed" (1.0 to 5.0) ]

Network 4: Empty the exit conveyor first
// Running after a reset or a PLC start.
// Run the exit conveyor for 8 s before the first release.
// A box could still be on it, but the memory is cleared.

["sRun"] ----- ["sPurge"] ----- [/"sRelease"] ----- [ TON "T_Purge", PT = T#8S ]
["T_Purge.Q"] ----- ( R "sPurge" )
["T_Purge.Q"] ----- ( R "sOnExit" )

Network 5: Release one box
// A box rests at the blade (beam blocked, FALSE) and the exit conveyor is empty.
// Set the release memory. The blade goes down.
// Only one box is on the exit conveyor, the others stay in the buffer.

["sRun"] ----- [/"AtBufferExit"] ----- [/"sRelease"] ----- [ TON "T_AtBlade", PT = T#300MS ]
["T_AtBlade.Q"] ----- [/"sOnExit"] ----- [/"sPurge"] ----- ( S "sRelease" )
["T_AtBlade.Q"] ----- [/"sOnExit"] ----- [/"sPurge"] ----- ( S "sOnExit" )

Network 6: Box has left the buffer
// The beam before the blade is clear for the first time in a release.
// Wait the PassTime, then reset the release memory and count the box.
// The box needs this time from the beam past the blade. Then the blade goes up before the next box.

["sRun"] ----- ["sRelease"] ----- ["AtBufferExit"] ----- ( S "sPassed" )
["sRun"] ----- ["sPassed"] ----- [ TON "T_Clear", PT = "PassTime" ]
["T_Clear.Q"] ----- ( R "sRelease" )
["T_Clear.Q"] ----- ( R "sPassed" )
["T_Clear.Q"] ----- [ "Counter" + 1 ]

Network 7: Box has left the exit conveyor
// The box blocks the exit beam and then the beam is clear.
// Reset the memory of the exit conveyor.
// The next box can be released.

["sAtExit"] ----- ["AtExit"] ----- ( R "sAtExit" )
["sAtExit"] ----- ["AtExit"] ----- ( R "sOnExit" )
[/"AtExit"] ----- ["FIORunning"] ----- ( S "sAtExit" )

Network 8: Jam timers
// Conveyors run, but a box does not move on.
// Measure the time at the blade, on the exit conveyor and at the entry sensor.
// This finds a jammed box and also a sensor that is stuck on.

["sRun"] ----- ["sRelease"] ----- [/"AtBufferExit"] ----- [ TON "T_BladeJam", PT = T#5S ]
["sRun"] ----- ["sOnExit"] ----- [/"sRelease"] ----- [ TON "T_ExitJam", PT = T#12S ]
["sRun"] ----- ["AtBufferEntry"] ----- ["AtBufferExit"] ----- [/"sRelease"] ----- [ TON "T_EntryJam", PT = T#8S ]

Network 9: Set the fault
// One of the jam timers is done.
// Set the fault memory and the code: 10 blade, 20 exit conveyor, 30 entry.
// The scene stops. The code shows where to look.

["T_BladeJam.Q"] ----- ( S "sFault" )
["T_BladeJam.Q"] ----- [ MOVE 10 -> "sFaultCode" ]
["T_ExitJam.Q"] ----- ( S "sFault" )
["T_ExitJam.Q"] ----- [ MOVE 20 -> "sFaultCode" ]
["T_EntryJam.Q"] ----- ( S "sFault" )
["T_EntryJam.Q"] ----- [ MOVE 30 -> "sFaultCode" ]

Network 10: Reset the memories
// Reset signal is on.
// Go back to the start condition and clear the fault.
// This network is after the set networks, so reset wins.

["tReset"] ----- ( R "sFault" )
["tReset"] ----- [ MOVE 0 -> "sFaultCode" ]
["tReset"] ----- ( R "sOnExit" )
["tReset"] ----- ( R "sAtExit" )
["tReset"] ----- [ MOVE 0 -> "Counter" ]
["tReset"] ----- ( S "sPurge" )

Network 11: Clear without simulation
// The simulation is paused or stopped.
// Reset the memories of the moving parts.
// The Reset button does not clear them, so Reset never moves a machine part.

[/"FIORunning"] ----- ( R "sRelease" )
[/"FIORunning"] ----- ( R "sPassed" )

Network 12: Stop blade
// No release is active.
// Raise the blade.
// The blade stays down during a stop in the middle of a release, so it does not lift the box.

["FIORunning"] ----- [/"sRelease"] ----- ( "StopBlade" )

Network 13: Buffer conveyor
// Stopped: 0 V. Running: speed from the potentiometer. Release: fixed speed.
// Move the speed to the output. The last active line wins.
// The belt stops when a box is at the blade, so the gap between the boxes stays open.

----- [ MOVE 0.0 -> "BufferConveyor" ]
["sRun"] ----- [/"sRelease"] ----- ["AtBufferExit"] ----- [ MOVE "sSpeed" -> "BufferConveyor" ]
["sRun"] ----- ["sRelease"] ----- [ MOVE "ReleaseSpeed" -> "BufferConveyor" ]

Network 14: Exit conveyor
// Scene is running.
// Move the exit speed to the output, else 0 V.
// The box leaves the buffer and goes to the chute.

----- [ MOVE 0.0 -> "ExitConveyor" ]
["sRun"] ----- [ MOVE "ExitSpeed" -> "ExitConveyor" ]

Network 15: Button lights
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
4. In Factory I/O, open the built-in scene **Buffer Station** from the scene library.
5. Open **File -> Drivers**, select the **Siemens S7-1200/1500** driver and set the model to **S7-1500**.
6. In the driver configuration set the offset of **Bool Inputs** to **50**. Map `FACTORY I/O (Running)` to the address of `FIO_Running`.
7. Press **Connect**, compare the points with the I/O map, then press **Run** in Factory I/O and put the PLC in RUN.
8. Turn the selector on the panel to **Auto** and press **Start**.

## Status

Done. Test list: [TESTS.md](TESTS.md). Notes: [PROCESS.md](PROCESS.md).
