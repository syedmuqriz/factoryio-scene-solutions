# Sorting by Weight

## Objective

Sort items by weight: light left, medium forward, heavy right.

Lesson: Analog scaling and compare.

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
| At scale entry | `%I50.0` | Input | Retroreflective sensor. TRUE when beam clear, FALSE when item detected. |
| At scale | `%I50.1` | Input | Diffuse sensor. TRUE when item detected. |
| At scale exit | `%I50.2` | Input | Diffuse sensor. TRUE when item detected. |
| At left entry | `%I50.3` | Input | Diffuse sensor. TRUE when item detected. |
| At exit left | `%I50.4` | Input | Retroreflective sensor. TRUE when beam clear, FALSE when item detected. |
| At forward entry | `%I50.5` | Input | Diffuse sensor. TRUE when item detected. |
| At exit front | `%I50.6` | Input | Retroreflective sensor. TRUE when beam clear, FALSE when item detected. |
| At right entry | `%I50.7` | Input | Diffuse sensor. TRUE when item detected. |
| At exit right | `%I51.0` | Input | Retroreflective sensor. TRUE when beam clear, FALSE when item detected. |
| Start | `%I51.1` | Input | Push button, NO. TRUE while pressed. |
| Reset | `%I51.2` | Input | Push button, NO. TRUE while pressed. |
| Stop | `%I51.3` | Input | Push button, NC. TRUE when not pressed, FALSE when pressed. |
| Auto | `%I51.4` | Input | Selector. TRUE in position Auto. |
| FIO_Running | `%I51.5` | Input | Factory I/O status. TRUE while the simulation runs. |
| Entry conveyor | `%Q0.0` | Output | Conveyor motor. TRUE runs the conveyor. |
| Load scale | `%Q0.1` | Output | Conveyor of the scale. TRUE runs it. |
| Send left | `%Q0.2` | Output | Turns the pop up wheels to the left. |
| Left conveyor | `%Q0.3` | Output | Conveyor motor. TRUE runs the conveyor. |
| Send right | `%Q0.4` | Output | Turns the pop up wheels to the right. |
| Right conveyor | `%Q0.5` | Output | Conveyor motor. TRUE runs the conveyor. |
| Send forward | `%Q0.6` | Output | Runs the pop up wheels. |
| Front conveyor | `%Q0.7` | Output | Conveyor motor. TRUE runs the conveyor. |
| Start light | `%Q1.0` | Output | Button light. TRUE switches it on. |
| Reset light | `%Q1.1` | Output | Button light. TRUE switches it on. |
| Stop light | `%Q1.2` | Output | Button light. TRUE switches it on. |
| Weight | `%ID100` | Input (Real) | Scale signal, 0.0 to 10.0 V = 0 to 20 kg. |
| Left count | `%QD100` | Output (DInt) | Digital display. Light items. |
| Forward count | `%QD104` | Output (DInt) | Digital display. Medium items. |
| Right count | `%QD108` | Output (DInt) | Digital display. Heavy items. |
| Weight display | `%QD112` | Output (DInt) | Digital display. Weight in kg, rounded. |
| Emergency stop | `%I51.6` | Input | Emergency stop, NC. TRUE when not pressed, FALSE when pressed. |

Full tag table: [`src/PLC_Tags.xlsx`](src/PLC_Tags.xlsx).

## Sequence

1. **Scale the weight:** Every cycle. Change 0 to 10 V to 0 to 20 kg and show it.
2. **Let one item in:** No item is inside and an item blocks the entry beam (FALSE). Set the busy and the feeding memory.
3. **Weigh the item:** The item is at the scale sensor for 1 s. The scale conveyor stands still. Store the weight.
4. **Choose the direction:** The weight is stored and no direction is set. Set one of the three directions.
5. **Item is out:** The sensor after the sorter saw the item and is clear for 0.3 s. The item is out of the sorter.
6. **Count and clear:** The item is out. Count it in its direction and clear the memories.
7. **Jam timers:** One item needs longer than 15 s, or an exit beam is blocked for 5 s. Measure both times.
8. **Entry and scale conveyor:** Entry: no item in the beam, or the item is let in. Scale: item comes or leaves. Run the conveyors.
9. **Sorter wheels:** A direction is set. Run the wheels. Turn them for left and right.
10. **Exit conveyors:** Scene is running. Run the three exit conveyors.

## Interlocks

- Only one item is on the scale and the sorter.
- The scale conveyor stands still while it weighs.
- Only one direction of the sorter is active.

## Faults

| Code | Cause | What to do |
|---|---|---|
| 10 | The item does not reach the scale | Free the item, Reset, Start |
| 20 | The item does not leave the sorter | Free the item, Reset, Start |
| 30 | An exit beam is blocked for 5 s | Free the exit, Reset, Start |

## Stop, restart and reset

- Stop, E-stop, the selector in Manual, a fault or a stopped simulation end the run. A new Start press is always needed.
- Machine parts hold their position during a stop. Nothing falls and nothing moves by itself.
- Reset works only while the scene is stopped. It clears the fault and the sequence, but it never moves a machine part.
- After a reset the scene first looks for parts that are still inside and clears them.

## Settings

These values are in `DB_SortByWeight`. They can be changed online.

| Name | Start value | Meaning |
|---|---|---|
| `LimitMedium` | 4.0 | From this weight in kg the item is medium. Tune here. |
| `LimitHeavy` | 9.0 | From this weight in kg the item is heavy. Tune here. |
| `MinWeight` | 0.05 | Less than this in kg means no item |

## Logic

`Main` [OB1] calls `FB_SortByWeight` with the instance `DB_SortByWeight`. All tags are connected at this call.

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

Network 3: Scale the weight
// Every cycle.
// Change 0 to 10 V to 0 to 20 kg and show it.
// The range comes from the Factory I/O manual.

----- [ NORM_X + SCALE_X "Weight" (0.0 to 10.0) -> "sKg" (0.0 to 20.0) ]
----- [ MOVE "sKg" -> "WeightDisplay" ]

Network 4: Let one item in
// No item is inside and an item blocks the entry beam (FALSE).
// Set the busy and the feeding memory.
// Only one item is on the scale and the sorter.

["sRun"] ----- [/"sBusy"] ----- ( [/"AtScaleEntry"]  OR  ["AtScale"] ) ----- ( S "sBusy" )
["sRun"] ----- [/"sBusy"] ----- ( [/"AtScaleEntry"]  OR  ["AtScale"] ) ----- ( S "sFeeding" )
["sFeeding"] ----- ["AtScaleEntry"] ----- ( R "sFeeding" )

Network 5: Weigh the item
// The item is at the scale sensor for 1 s. The scale conveyor stands still.
// Store the weight.
// The signal is stable only when the item does not move.

["sRun"] ----- ["sBusy"] ----- ["AtScale"] ----- [/"sWeighed"] ----- [ TON "T_Weigh", PT = T#1S ]
["T_Weigh.Q"] ----- ["sKg" >= "MinWeight"] ----- [ MOVE "sKg" -> "sItemKg" ]
["T_Weigh.Q"] ----- ["sKg" >= "MinWeight"] ----- ( S "sWeighed" )

Network 6: Choose the direction
// The weight is stored and no direction is set.
// Set one of the three directions.
// The limits are in the DB and can be tuned.

["sWeighed"] ----- [/"sLeft"] ----- [/"sForward"] ----- [/"sRight"] ----- ["sItemKg" < "LimitMedium"] ----- ( S "sLeft" )
["sWeighed"] ----- [/"sLeft"] ----- [/"sForward"] ----- [/"sRight"] ----- ["sItemKg" >= "LimitHeavy"] ----- ( S "sRight" )
["sWeighed"] ----- [/"sLeft"] ----- [/"sForward"] ----- [/"sRight"] ----- ( S "sForward" )

Network 7: Item is out
// The sensor after the sorter saw the item and is clear for 0.3 s.
// The item is out of the sorter.
// The next item may come in.

( ["sLeft"] ----- ["AtLeftEntry"]  OR  ["sForward"] ----- ["AtForwardEntry"]  OR  ["sRight"] ----- ["AtRightEntry"] ) ----- ( "tOut" )
["tOut"] ----- ( S "sSeen" )
["sRun"] ----- ["sSeen"] ----- [/"tOut"] ----- [ TON "T_Out", PT = T#300MS ]
["T_Out.Q"] ----- ( "tDone" )

Network 8: Count and clear
// The item is out.
// Count it in its direction and clear the memories.
// Three displays show the three counters.

["tDone"] ----- ["sLeft"] ----- [ "LeftCount" + 1 ]
["tDone"] ----- ["sForward"] ----- [ "ForwardCount" + 1 ]
["tDone"] ----- ["sRight"] ----- [ "RightCount" + 1 ]
["tDone"] ----- ( R "sLeft" )
["tDone"] ----- ( R "sForward" )
["tDone"] ----- ( R "sRight" )
["tDone"] ----- ( R "sBusy" )
["tDone"] ----- ( R "sWeighed" )
["tDone"] ----- ( R "sSeen" )

Network 9: Jam timers
// One item needs longer than 15 s, or an exit beam is blocked for 5 s.
// Measure both times.
// This finds a jammed item and a sensor that is stuck on.

["sRun"] ----- ["sBusy"] ----- [ TON "T_Item", PT = T#15S ]
["sRun"] ----- ( [/"AtExitLeft"]  OR  [/"AtExitFront"]  OR  [/"AtExitRight"] ) ----- [ TON "T_ExitJam", PT = T#5S ]

Network 10: Set the fault
// A jam timer is done.
// Set the fault memory and the code: 10 no weight, 20 sorter, 30 exit.
// The scene stops. The code shows where to look.

["T_Item.Q"] ----- [/"sWeighed"] ----- ( S "sFault" )
["T_Item.Q"] ----- [/"sWeighed"] ----- [ MOVE 10 -> "sFaultCode" ]
["T_Item.Q"] ----- ["sWeighed"] ----- ( S "sFault" )
["T_Item.Q"] ----- ["sWeighed"] ----- [ MOVE 20 -> "sFaultCode" ]
["T_ExitJam.Q"] ----- ( S "sFault" )
["T_ExitJam.Q"] ----- [ MOVE 30 -> "sFaultCode" ]

Network 11: Reset the memories
// Reset signal is on.
// Go back to the start condition and clear the fault.
// This network is after the set networks, so reset wins.

["tReset"] ----- ( R "sFault" )
["tReset"] ----- [ MOVE 0 -> "sFaultCode" ]
["tReset"] ----- ( R "sBusy" )
["tReset"] ----- ( R "sFeeding" )
["tReset"] ----- ( R "sWeighed" )
["tReset"] ----- ( R "sLeft" )
["tReset"] ----- ( R "sForward" )
["tReset"] ----- ( R "sRight" )
["tReset"] ----- ( R "sSeen" )
["tReset"] ----- [ MOVE 0 -> "LeftCount" ]
["tReset"] ----- [ MOVE 0 -> "ForwardCount" ]
["tReset"] ----- [ MOVE 0 -> "RightCount" ]

Network 12: Entry and scale conveyor
// Entry: no item in the beam, or the item is let in. Scale: item comes or leaves.
// Run the conveyors.
// The scale conveyor stands still while the item is weighed.

["sRun"] ----- ( ["AtScaleEntry"]  OR  ["sFeeding"] ) ----- ( "EntryConveyor" )
["sRun"] ----- ["sBusy"] ----- ( [/"AtScale"]  OR  ["sWeighed"] ) ----- ( "LoadScale" )

Network 13: Sorter wheels
// A direction is set.
// Run the wheels. Turn them for left and right.
// Turning alone does not move the item, the wheels must also run.

["sRun"] ----- ( ["sLeft"]  OR  ["sForward"]  OR  ["sRight"] ) ----- ( "SendForward" )
["sRun"] ----- ["sLeft"] ----- ( "SendLeft" )
["sRun"] ----- ["sRight"] ----- ( "SendRight" )

Network 14: Exit conveyors
// Scene is running.
// Run the three exit conveyors.
// They carry the sorted items away.

["sRun"] ----- ( "LeftConveyor" )
["sRun"] ----- ( "FrontConveyor" )
["sRun"] ----- ( "RightConveyor" )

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
4. In Factory I/O, open the built-in scene **Sorting by Weight** from the scene library.
5. Open **File -> Drivers**, select the **Siemens S7-1200/1500** driver and set the model to **S7-1500**.
6. In the driver configuration set the offset of **Bool Inputs** to **50**. Map `FACTORY I/O (Running)` to the address of `FIO_Running`. Map also: `Emergency stop` to `%I51.6`.
7. Press **Connect**, compare the points with the I/O map, then press **Run** in Factory I/O and put the PLC in RUN.
8. Turn the selector on the panel to **Auto** and press **Start**.

## Status

Done. Test list: [TESTS.md](TESTS.md). Notes: [PROCESS.md](PROCESS.md).
