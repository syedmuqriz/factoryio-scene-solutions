# Sorting by Height (Basic)

## Objective

Send low loads left and high loads right.

Lesson: Remember a measurement (height) and use it later at the transfer.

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
| High sensor | `%I50.0` | Input | Light array, high beam. Meaning of TRUE is set by BeamTrueIsClear in the DB. |
| Low sensor | `%I50.1` | Input | Light array, low beam. Meaning of TRUE is set by BeamTrueIsClear in the DB. |
| Pallet sensor | `%I50.2` | Input | Light array, pallet beam. Meaning of TRUE is set by BeamTrueIsClear in the DB. |
| Loaded | `%I50.3` | Input | Capacitive sensor. TRUE when the pallet is fully on the transfer. |
| At left entry | `%I50.4` | Input | Retroreflective sensor. TRUE when beam clear, FALSE when item detected. |
| At left exit | `%I50.5` | Input | Retroreflective sensor. TRUE when beam clear, FALSE when item detected. |
| At right entry | `%I50.6` | Input | Retroreflective sensor. TRUE when beam clear, FALSE when item detected. |
| At right exit | `%I50.7` | Input | Retroreflective sensor. TRUE when beam clear, FALSE when item detected. |
| Start | `%I51.0` | Input | Push button, NO. TRUE while pressed. |
| Reset | `%I51.1` | Input | Push button, NO. TRUE while pressed. |
| Stop | `%I51.2` | Input | Push button, NC. TRUE when not pressed, FALSE when pressed. |
| Emergency stop | `%I51.3` | Input | Emergency stop, NC. TRUE when not pressed, FALSE when pressed. |
| Auto | `%I51.4` | Input | Selector. TRUE in position Auto. |
| FIO_Running | `%I51.5` | Input | Factory I/O status. TRUE while the simulation runs. |
| Conveyor entry | `%Q0.0` | Output | Conveyor motor. TRUE runs the conveyor. |
| Load | `%Q0.1` | Output | Rollers of the transfer forward. |
| Unload | `%Q0.2` | Output | Rollers of the transfer backward. Not used. |
| Transf. left | `%Q0.3` | Output | Chains of the transfer to the left conveyor. |
| Transf. right | `%Q0.4` | Output | Chains of the transfer to the right conveyor. |
| Conveyor left | `%Q0.5` | Output | Conveyor motor. TRUE runs the conveyor. |
| Conveyor right | `%Q0.6` | Output | Conveyor motor. TRUE runs the conveyor. |
| Start light | `%Q0.7` | Output | Button light. TRUE switches it on. |
| Reset light | `%Q1.0` | Output | Button light. TRUE switches it on. |
| Stop light | `%Q1.1` | Output | Button light. TRUE switches it on. |
| Counter | `%QD100` | Output (DInt) | Digital display. Number of sorted pallets. |

Full tag table: [`src/PLC_Tags.xlsx`](src/PLC_Tags.xlsx).

## Sequence

1. **Read the light array:** Every cycle. Make two signals: high load and pallet. BeamTrueIsClear turns the meaning.
2. **Measure the height:** A pallet moves through the light array. Remember the pallet, and remember the high beam.
3. **Pallet has passed the array:** The light array is clear for 0.4 s. Give the height to the transfer and clear the measurement.
4. **Pallet from before the restart:** Running, a pallet is on the transfer, but no pallet is known. Take it as a low pallet, it goes left.
5. **Start the chains:** The pallet is fully on the transfer for 0.3 s. Set the move memory.
6. **Pallet is out:** The side beam was blocked (FALSE) and is clear for 0.5 s. Count the pallet and free the transfer.
7. **Entry conveyor:** No pallet is on the way to the transfer, or no pallet is in the light array. Run the entry conveyor.
8. **Transfer:** Load phase: rollers. Move phase: chains to the stored side. Run rollers or chains, never both.
9. **Side conveyors:** Scene is running. Run both side conveyors.

## Interlocks

- Only one pallet is between the light array and the end of the transfer.
- Rollers and chains never run together.
- The next pallet waits at the light array.

## Faults

| Code | Cause | What to do |
|---|---|---|
| 10 | The pallet does not reach the transfer | Free the pallet, Reset, Start |
| 20 | The pallet does not leave the transfer | Free the pallet, Reset, Start |

## Stop, restart and reset

- Stop, E-stop, the selector in Manual, a fault or a stopped simulation end the run. A new Start press is always needed.
- Machine parts hold their position during a stop. Nothing falls and nothing moves by itself.
- Reset works only while the scene is stopped. It clears the fault and the sequence, but it never moves a machine part.
- After a reset the scene first looks for parts that are still inside and clears them.

## Settings

These values are in `DB_SortByHeightBasic`. They can be changed online.

| Name | Start value | Meaning |
|---|---|---|
| `BeamTrueIsClear` | false | Light array: TRUE = beam clear. FALSE = beam blocked. |

## Logic

`Main` [OB1] calls `FB_SortByHeightBasic` with the instance `DB_SortByHeightBasic`. All tags are connected at this call.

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

Network 3: Read the light array
// Every cycle.
// Make two signals: high load and pallet. BeamTrueIsClear turns the meaning.
// All other networks use only these two signals.

( ["HighSensor"] ----- [/"BeamTrueIsClear"]  OR  [/"HighSensor"] ----- ["BeamTrueIsClear"] ) ----- ( "tHigh" )
( ( ["PalletSensor"]  OR  ["LowSensor"] ) ----- [/"BeamTrueIsClear"]  OR  ( [/"PalletSensor"]  OR  [/"LowSensor"] ) ----- ["BeamTrueIsClear"] ) ----- ( "tPallet" )

Network 4: Measure the height
// A pallet moves through the light array.
// Remember the pallet, and remember the high beam.
// The load is narrower than the pallet, so the height must be stored.

["sRun"] ----- ["tPallet"] ----- [/"sPalletIn"] ----- ( S "sPalletSeen" )
["sRun"] ----- ["sPalletSeen"] ----- ["tHigh"] ----- [/"sPalletIn"] ----- ( S "sHigh" )

Network 5: Pallet has passed the array
// The light array is clear for 0.4 s.
// Give the height to the transfer and clear the measurement.
// The time ignores the gaps between the feet of the pallet.

["sRun"] ----- ["sPalletSeen"] ----- [/"tPallet"] ----- [/"sPalletIn"] ----- [ TON "T_PalletOff", PT = T#400MS ]
["T_PalletOff.Q"] ----- ["sHigh"] ----- ( S "sGoRight" )
["T_PalletOff.Q"] ----- ( S "sPalletIn" )
["T_PalletOff.Q"] ----- ( R "sPalletSeen" )
["T_PalletOff.Q"] ----- ( R "sHigh" )

Network 6: Pallet from before the restart
// Running, a pallet is on the transfer, but no pallet is known.
// Take it as a low pallet, it goes left.
// After a reset the height is lost, so the short way out is used.

["sRun"] ----- ["Loaded"] ----- [/"sPalletIn"] ----- [/"sPalletSeen"] ----- ( S "sPalletIn" )

Network 7: Start the chains
// The pallet is fully on the transfer for 0.3 s.
// Set the move memory.
// The rollers stop first, then the chains lift the pallet.

["sRun"] ----- ["sPalletIn"] ----- ["Loaded"] ----- [/"sMove"] ----- [ TON "T_Loaded", PT = T#300MS ]
["T_Loaded.Q"] ----- ( S "sMove" )

Network 8: Pallet is out
// The side beam was blocked (FALSE) and is clear for 0.5 s.
// Count the pallet and free the transfer.
// The next pallet may leave the light array.

( ["sGoRight"] ----- [/"AtRightEntry"]  OR  [/"sGoRight"] ----- [/"AtLeftEntry"] ) ----- ( "tSide" )
["sRun"] ----- ["sMove"] ----- ["tSide"] ----- ( S "sSeen" )
["sRun"] ----- ["sMove"] ----- ["sSeen"] ----- [/"tSide"] ----- [ TON "T_Out", PT = T#500MS ]
["T_Out.Q"] ----- ( "tDone" )
["tDone"] ----- [ "Counter" + 1 ]
["tDone"] ----- ( R "sMove" )
["tDone"] ----- ( R "sSeen" )
["tDone"] ----- ( R "sPalletIn" )
["tDone"] ----- ( R "sGoRight" )

Network 9: Set the fault
// The pallet does not reach or does not leave the transfer in time.
// Set the fault memory and the code: 10 way in, 20 way out.
// A pallet is jammed or a sensor is stuck.

["sRun"] ----- ( ["sPalletSeen"]  OR  ["sPalletIn"] ) ----- [/"sMove"] ----- [ TON "T_In", PT = T#20S ]
["sRun"] ----- ["sMove"] ----- [ TON "T_Move", PT = T#12S ]
["T_In.Q"] ----- ( S "sFault" )
["T_In.Q"] ----- [ MOVE 10 -> "sFaultCode" ]
["T_Move.Q"] ----- ( S "sFault" )
["T_Move.Q"] ----- [ MOVE 20 -> "sFaultCode" ]

Network 10: Reset the memories
// Reset signal is on.
// Go back to the start condition and clear the fault.
// This network is after the set networks, so reset wins.

["tReset"] ----- ( R "sFault" )
["tReset"] ----- [ MOVE 0 -> "sFaultCode" ]
["tReset"] ----- ( R "sPalletSeen" )
["tReset"] ----- ( R "sHigh" )
["tReset"] ----- ( R "sPalletIn" )
["tReset"] ----- ( R "sGoRight" )
["tReset"] ----- ( R "sMove" )
["tReset"] ----- ( R "sSeen" )
["tReset"] ----- [ MOVE 0 -> "Counter" ]

Network 11: Entry conveyor
// No pallet is on the way to the transfer, or no pallet is in the light array.
// Run the entry conveyor.
// The next pallet waits at the light array until the transfer is free.

["sRun"] ----- ( [/"sPalletIn"]  OR  [/"tPallet"] ) ----- ( "ConveyorEntry" )

Network 12: Transfer
// Load phase: rollers. Move phase: chains to the stored side.
// Run rollers or chains, never both.
// The height decides left or right.

["sRun"] ----- [/"sMove"] ----- [/"Loaded"] ----- ( "Load" )
["sRun"] ----- ["sMove"] ----- [/"sGoRight"] ----- ( "TransfLeft" )
["sRun"] ----- ["sMove"] ----- ["sGoRight"] ----- ( "TransfRight" )

Network 13: Side conveyors
// Scene is running.
// Run both side conveyors.
// They carry the sorted pallets away.

["sRun"] ----- ( "ConveyorLeft" )
["sRun"] ----- ( "ConveyorRight" )

Network 14: Button lights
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
4. In Factory I/O, open the built-in scene **Sorting by Height (Basic)** from the scene library.
5. Open **File -> Drivers**, select the **Siemens S7-1200/1500** driver and set the model to **S7-1500**.
6. In the driver configuration set the offset of **Bool Inputs** to **50**. Map `FACTORY I/O (Running)` to the address of `FIO_Running`.
7. Press **Connect**, compare the points with the I/O map, then press **Run** in Factory I/O and put the PLC in RUN.
8. Turn the selector on the panel to **Auto** and press **Start**.

## Status

Done. Test list: [TESTS.md](TESTS.md). Notes: [PROCESS.md](PROCESS.md).

## Known problem

- In the first test round one pallet got stuck in the light array. The scene stopped with fault 10, as it should. I did not find the reason. It did not come back in the repeat (14 pallets, all tests PASS) or in a long run of 7 minutes (59 pallets, 38 stops, 0 wrong). If it happens: remove the pallet, Reset, Start.
