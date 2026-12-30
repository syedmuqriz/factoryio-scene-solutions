# Converge Station

## Objective

Bring pallets from two lanes on one exit conveyor.

Lesson: Priority logic. The exit belongs to one lane at a time.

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
| At entry 1 | `%I50.0` | Input | Diffuse sensor. TRUE when item detected. |
| At entry 2 | `%I50.1` | Input | Diffuse sensor. TRUE when item detected. |
| At transfer 1 | `%I50.2` | Input | Capacitive sensor. TRUE when a pallet is at the far side of transfer 1. |
| At transfer 2 | `%I50.3` | Input | Capacitive sensor. TRUE when a pallet is at the end of transfer 2. |
| At exit | `%I50.4` | Input | Diffuse sensor. TRUE when item detected. |
| Start | `%I50.5` | Input | Push button, NO. TRUE while pressed. |
| Reset | `%I50.6` | Input | Push button, NO. TRUE while pressed. |
| Stop | `%I50.7` | Input | Push button, NC. TRUE when not pressed, FALSE when pressed. |
| Emergency stop | `%I51.0` | Input | Emergency stop, NC. TRUE when not pressed, FALSE when pressed. |
| Auto | `%I51.1` | Input | Selector. TRUE in position Auto. |
| FIO_Running | `%I51.2` | Input | Factory I/O status. TRUE while the simulation runs. |
| Conveyor 1 | `%Q0.0` | Output | Conveyor motor. TRUE runs the conveyor. |
| Load 1 | `%Q0.1` | Output | Rollers of transfer 1 forward, to the exit. |
| Unload 1 | `%Q0.2` | Output | Rollers of transfer 1 backward. Not used. |
| Transfer right 1 | `%Q0.3` | Output | Chains of transfer 1, away from the exit lane. Not used. |
| Transfer left 1 | `%Q0.4` | Output | Chains of transfer 1, from lane 2 to the exit lane. |
| Conveyor 2 | `%Q0.5` | Output | Conveyor motor. TRUE runs the conveyor. |
| Load 2 | `%Q0.6` | Output | Rollers of transfer 2 forward. |
| Unload 2 | `%Q0.7` | Output | Rollers of transfer 2 backward. Not used. |
| Transfer right 2 | `%Q1.0` | Output | Chains of transfer 2, away from the exit lane. Not used. |
| Transfer left 2 | `%Q1.1` | Output | Chains of transfer 2, from lane 2 to the exit lane. |
| Exit conveyor | `%Q1.2` | Output | Conveyor motor. TRUE runs the conveyor. |
| Start light | `%Q1.3` | Output | Button light. TRUE switches it on. |
| Reset light | `%Q1.4` | Output | Button light. TRUE switches it on. |
| Stop light | `%Q1.5` | Output | Button light. TRUE switches it on. |
| Counter | `%QD100` | Output (DInt) | Digital display. Number of pallets. |

Full tag table: [`src/PLC_Tags.xlsx`](src/PLC_Tags.xlsx).

## Sequence

1. **Clear a pallet after a restart:** Running, no lane is active, but a pallet is already on a transfer. Give the lane to that pallet first.
2. **Give the exit to a lane:** The exit is free and a pallet waits at an entry sensor. Set the memory of one lane.
3. **Pallet is on transfer 1:** Lane 1 is active and entry 1 is clear for 0.3 s. Remember that the pallet left conveyor 1 and start the exit phase.
4. **Pallet is on transfer 2:** Lane 2 is active and the pallet is at the end of transfer 2 for 0.3 s. Remember that the pallet left conveyor 2 and start the chains.
5. **Pallet is across:** The pallet is at the far side of transfer 1. Stop the chains and start the exit phase.
6. **Pallet is out:** The exit sensor saw the pallet and is clear for 0.5 s. Count the pallet and free the exit.
7. **Lane conveyors:** Lane has the exit and its pallet is not in yet, or no pallet is at the entry sensor. Run the conveyor of the lane.
8. **Transfer rollers:** Lane 1 or the exit phase needs transfer 1. Lane 2 needs transfer 2. Run the rollers forward.
9. **Transfer chains:** The pallet moves from transfer 2 to transfer 1. Raise and run the chains of both transfers in the same direction.
10. **Exit conveyor:** Scene is running. Run the exit conveyor.

## Interlocks

- Only one lane can have the exit.
- Rollers and chains of one transfer never run together.
- The next pallet enters only when the pallet before it has left the exit sensor.

## Faults

| Code | Cause | What to do |
|---|---|---|
| 10 | A pallet of lane 1 needs longer than 20 s | Free the pallet, Reset, Start |
| 20 | A pallet of lane 2 needs longer than 20 s | Free the pallet, Reset, Start |

## Stop, restart and reset

- Stop, E-stop, the selector in Manual, a fault or a stopped simulation end the run. A new Start press is always needed.
- Machine parts hold their position during a stop. Nothing falls and nothing moves by itself.
- Reset works only while the scene is stopped. It clears the fault and the sequence, but it never moves a machine part.
- After a reset the scene first looks for parts that are still inside and clears them.

## Logic

`Main` [OB1] calls `FB_ConvergeStation` with the instance `DB_ConvergeStation`. All tags are connected at this call.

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

Network 3: Clear a pallet after a restart
// Running, no lane is active, but a pallet is already on a transfer.
// Give the lane to that pallet first.
// After a reset the memory is empty, the sensors tell what is still inside.

["sRun"] ----- [/"sLane1"] ----- [/"sLane2"] ----- ( ["AtTransfer1"]  OR  ["AtExit"] ) ----- ( S "sLane1" )
["sRun"] ----- [/"sLane1"] ----- [/"sLane2"] ----- ( ["AtTransfer1"]  OR  ["AtExit"] ) ----- ( S "sIn1" )
["sRun"] ----- [/"sLane1"] ----- [/"sLane2"] ----- ( ["AtTransfer1"]  OR  ["AtExit"] ) ----- ( S "sOut" )
["sRun"] ----- [/"sLane1"] ----- [/"sLane2"] ----- ["AtTransfer2"] ----- ( S "sLane2" )
["sRun"] ----- [/"sLane1"] ----- [/"sLane2"] ----- ["AtTransfer2"] ----- ( S "sIn2" )

Network 4: Give the exit to a lane
// The exit is free and a pallet waits at an entry sensor.
// Set the memory of one lane.
// Only one lane can have the exit. When both wait, the lanes take turns.

["sRun"] ----- [/"sLane1"] ----- [/"sLane2"] ----- ( "tFree" )
["tFree"] ----- ["AtEntry1"] ----- ( [/"AtEntry2"]  OR  [/"sLast1"] ) ----- ( S "sLane1" )
["tFree"] ----- ["AtEntry1"] ----- ( [/"AtEntry2"]  OR  [/"sLast1"] ) ----- ( S "sLast1" )
["tFree"] ----- ["AtEntry2"] ----- ( [/"AtEntry1"]  OR  ["sLast1"] ) ----- [/"sLane1"] ----- ( S "sLane2" )
["tFree"] ----- ["AtEntry2"] ----- ( [/"AtEntry1"]  OR  ["sLast1"] ) ----- [/"sLane1"] ----- ( R "sLast1" )

Network 5: Pallet is on transfer 1
// Lane 1 is active and entry 1 is clear for 0.3 s.
// Remember that the pallet left conveyor 1 and start the exit phase.
// The next pallet stops at the entry sensor and waits.

["sRun"] ----- ["sLane1"] ----- [/"AtEntry1"] ----- [ TON "T_In1", PT = T#300MS ]
["T_In1.Q"] ----- ( S "sIn1" )
["T_In1.Q"] ----- ( S "sOut" )

Network 6: Pallet is on transfer 2
// Lane 2 is active and the pallet is at the end of transfer 2 for 0.3 s.
// Remember that the pallet left conveyor 2 and start the chains.
// The rollers stop first, then the chains lift the pallet.

["sRun"] ----- ["sLane2"] ----- ["AtTransfer2"] ----- [/"sCross"] ----- [/"sOut"] ----- [ TON "T_In2", PT = T#300MS ]
["T_In2.Q"] ----- ( S "sIn2" )
["T_In2.Q"] ----- ( S "sCross" )

Network 7: Pallet is across
// The pallet is at the far side of transfer 1.
// Stop the chains and start the exit phase.
// The pallet leaves with the rollers of transfer 1.

["sCross"] ----- ["AtTransfer1"] ----- ( R "sCross" )
["sCross"] ----- ["AtTransfer1"] ----- ( S "sOut" )

Network 8: Pallet is out
// The exit sensor saw the pallet and is clear for 0.5 s.
// Count the pallet and free the exit.
// The time ignores the gaps between the feet of the pallet.

["sOut"] ----- ["AtExit"] ----- ( S "sSeen" )
["sRun"] ----- ["sOut"] ----- ["sSeen"] ----- [/"AtExit"] ----- [ TON "T_Out", PT = T#500MS ]
["T_Out.Q"] ----- ( "tDone" )
["tDone"] ----- [ "Counter" + 1 ]
["tDone"] ----- ( R "sLane1" )
["tDone"] ----- ( R "sIn1" )
["tDone"] ----- ( R "sSeen" )
["tDone"] ----- ( R "sLane2" )
["tDone"] ----- ( R "sIn2" )
["tDone"] ----- ( R "sOut" )

Network 9: Set the fault
// One pallet needs longer than 20 s.
// Set the fault memory and the code: 10 lane 1, 20 lane 2.
// A pallet is jammed, or a sensor is stuck on and there is no pallet.

["sRun"] ----- ( ["sLane1"]  OR  ["sLane2"] ) ----- [ TON "T_Lane", PT = T#20S ]
["T_Lane.Q"] ----- ["sLane1"] ----- ( S "sFault" )
["T_Lane.Q"] ----- ["sLane1"] ----- [ MOVE 10 -> "sFaultCode" ]
["T_Lane.Q"] ----- ["sLane2"] ----- ( S "sFault" )
["T_Lane.Q"] ----- ["sLane2"] ----- [ MOVE 20 -> "sFaultCode" ]

Network 10: Reset the memories
// Reset signal is on.
// Go back to the start condition and clear the fault.
// This network is after the set networks, so reset wins.

["tReset"] ----- ( R "sFault" )
["tReset"] ----- [ MOVE 0 -> "sFaultCode" ]
["tReset"] ----- ( R "sLane1" )
["tReset"] ----- ( R "sLane2" )
["tReset"] ----- ( R "sIn1" )
["tReset"] ----- ( R "sIn2" )
["tReset"] ----- ( R "sCross" )
["tReset"] ----- ( R "sOut" )
["tReset"] ----- ( R "sSeen" )
["tReset"] ----- ( R "sLast1" )
["tReset"] ----- [ MOVE 0 -> "Counter" ]

Network 11: Lane conveyors
// Lane has the exit and its pallet is not in yet, or no pallet is at the entry sensor.
// Run the conveyor of the lane.
// A waiting pallet stops at the entry sensor.

["sRun"] ----- ( [/"AtEntry1"]  OR  ["sLane1"] ----- [/"sIn1"] ) ----- ( "Conveyor1" )
["sRun"] ----- ( [/"AtEntry2"]  OR  ["sLane2"] ----- [/"sIn2"] ) ----- ( "Conveyor2" )

Network 12: Transfer rollers
// Lane 1 or the exit phase needs transfer 1. Lane 2 needs transfer 2.
// Run the rollers forward.
// Rollers and chains of one transfer never run together.

["sRun"] ----- ( ["sLane1"]  OR  ["sOut"] ) ----- [/"sCross"] ----- ( "Load1" )
["sRun"] ----- ["sLane2"] ----- [/"sCross"] ----- [/"sOut"] ----- [/"AtTransfer2"] ----- ( "Load2" )

Network 13: Transfer chains
// The pallet moves from transfer 2 to transfer 1.
// Raise and run the chains of both transfers in the same direction.
// Rollers of both transfers are off in this phase.

["sRun"] ----- ["sCross"] ----- ( "TransferLeft1" )
["sRun"] ----- ["sCross"] ----- ( "TransferLeft2" )

Network 14: Exit conveyor
// Scene is running.
// Run the exit conveyor.
// It carries every pallet away.

["sRun"] ----- ( "ExitConveyor" )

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
4. In Factory I/O, open the built-in scene **Converge Station** from the scene library.
5. Open **File -> Drivers**, select the **Siemens S7-1200/1500** driver and set the model to **S7-1500**.
6. In the driver configuration set the offset of **Bool Inputs** to **50**. Map `FACTORY I/O (Running)` to the address of `FIO_Running`.
7. Press **Connect**, compare the points with the I/O map, then press **Run** in Factory I/O and put the PLC in RUN.
8. Turn the selector on the panel to **Auto** and press **Start**.

## Status

Done. Test list: [TESTS.md](TESTS.md). Notes: [PROCESS.md](PROCESS.md).
