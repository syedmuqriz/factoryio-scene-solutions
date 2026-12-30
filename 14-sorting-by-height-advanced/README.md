# Sorting by Height (Advanced)

## Objective

Send low loads left and high loads right with a turntable.

Lesson: Step sequence with a turntable.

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
| At entry | `%I50.0` | Input | Diffuse sensor. TRUE when item detected. |
| Low box | `%I50.1` | Input | Light array, low beam. Meaning of TRUE is set by BeamTrueIsClear in the DB. |
| High box | `%I50.2` | Input | Light array, high beam. Meaning of TRUE is set by BeamTrueIsClear in the DB. |
| At turntable entry | `%I50.3` | Input | Diffuse sensor. TRUE when item detected. |
| At load position | `%I50.4` | Input | TRUE when the turntable is in line with the entry. |
| At unload position | `%I50.5` | Input | TRUE when the turntable is in line with the side conveyors. |
| At front | `%I50.6` | Input | Capacitive sensor. TRUE when the pallet is at the front of the turntable. |
| At right entry | `%I50.7` | Input | Diffuse sensor. TRUE when item detected. |
| At left entry | `%I51.0` | Input | Diffuse sensor. TRUE when item detected. |
| At right exit | `%I51.1` | Input | Diffuse sensor. TRUE when item detected. |
| At left exit | `%I51.2` | Input | Diffuse sensor. TRUE when item detected. |
| Start | `%I51.3` | Input | Push button, NO. TRUE while pressed. |
| Reset | `%I51.4` | Input | Push button, NO. TRUE while pressed. |
| Stop | `%I51.5` | Input | Push button, NC. TRUE when not pressed, FALSE when pressed. |
| Emergency stop | `%I51.6` | Input | Emergency stop, NC. TRUE when not pressed, FALSE when pressed. |
| Auto | `%I51.7` | Input | Selector. TRUE in position Auto. |
| FIO_Running | `%I52.0` | Input | Factory I/O status. TRUE while the simulation runs. |
| Feeder conveyor | `%Q0.0` | Output | Conveyor motor. TRUE runs the conveyor. |
| Entry conveyor | `%Q0.1` | Output | Conveyor motor. TRUE runs the conveyor. |
| Load | `%Q0.2` | Output | Rollers of the turntable forward. |
| Unload | `%Q0.3` | Output | Rollers of the turntable backward. |
| Turn | `%Q0.4` | Output | TRUE turns the table to the side conveyors, FALSE turns it back. |
| Left conveyor | `%Q0.5` | Output | Conveyor motor. TRUE runs the conveyor. |
| Right conveyor | `%Q0.6` | Output | Conveyor motor. TRUE runs the conveyor. |
| Green indicator | `%Q0.7` | Output | Light. TRUE switches it on. |
| Yellow indicator | `%Q1.0` | Output | Light. TRUE switches it on. |
| Red indicator | `%Q1.1` | Output | Light. TRUE switches it on. |
| Start light | `%Q1.2` | Output | Button light. TRUE switches it on. |
| Reset light | `%Q1.3` | Output | Button light. TRUE switches it on. |
| Stop light | `%Q1.4` | Output | Button light. TRUE switches it on. |
| Counter | `%QD100` | Output (DInt) | Digital display. Number of sorted pallets. |

Full tag table: [`src/PLC_Tags.xlsx`](src/PLC_Tags.xlsx).

## Sequence

| Step | Name | What happens | Next |
|---|---|---|---|
| 0 | Wait for Start | Scene is running. | Go to step 10. |
| 10 | Clear the table | The rollers of the table run for 4 s. | Then go to step 15. |
| 15 | Table to the entry | A pallet is on the table: go to step 40 or 50, it goes left. Else turn the table back. | Go to step 17 at the load position. |
| 17 | Clear the entry conveyor | The entry conveyor runs for 15 s or until a pallet is at the table. | Pallet: set the zone memory. Then go to step 20. |
| 20 | Wait for a pallet | A pallet is at the turntable entry. | Go to step 30. |
| 30 | Load the table | Entry conveyor and table rollers run. | Go to step 40 when the pallet is at the front. Give the height to the table. |
| 40 | Turn the table | The table turns. | Go to step 50 at the unload position. |
| 50 | Unload the table | The rollers run to the stored side. | Count the pallet and go to step 60 when the side sensor was on and is clear. |
| 60 | Turn the table back | The table turns back. | Go to step 20 at the load position. |

## Interlocks

- Only one pallet is between the light array and the table.
- The table turns only when the pallet is fully on it.
- The next pallet comes only when the table is back and empty.

## Faults

| Code | Cause | What to do |
|---|---|---|
| 10, 15, 30, 40, 50, 60 | The movement of this step did not finish in 20 s | Free the part, press Reset, then Start |
| 91 | High beam without low beam, a sensor is stuck | Check the light array, Reset, Start |
| 92 | A pallet stays 10 s at a side exit | Free the exit, Reset, Start |

## Stop, restart and reset

- Stop, E-stop, the selector in Manual, a fault or a stopped simulation end the run. A new Start press is always needed.
- Machine parts hold their position during a stop. Nothing falls and nothing moves by itself.
- Reset works only while the scene is stopped. It clears the fault and the sequence, but it never moves a machine part.
- After a reset the scene first looks for parts that are still inside and clears them.

## Settings

These values are in `DB_SortByHeightAdv`. They can be changed online.

| Name | Start value | Meaning |
|---|---|---|
| `T_StepLimit` | T#20S | Longest time for a movement |
| `BeamTrueIsClear` | false | Light array: TRUE = beam clear. FALSE = beam blocked. |
| `LoadIsLeft` | true | Turned table: TRUE = Load rolls to the left, FALSE = to the right |

## Logic

`Main` [OB1] calls `FB_SortByHeightAdv` with the instance `DB_SortByHeightAdv`. All tags are connected at this call.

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
// Make two signals: high load and low load. BeamTrueIsClear turns the meaning.
// All other networks use only these two signals.

( ["HighBox"] ----- [/"BeamTrueIsClear"]  OR  [/"HighBox"] ----- ["BeamTrueIsClear"] ) ----- ( "tHigh" )
( ["LowBox"] ----- [/"BeamTrueIsClear"]  OR  [/"LowBox"] ----- ["BeamTrueIsClear"] ) ----- ( "tLow" )

Network 4: Let one pallet in
// The zone is free and a pallet is at the entry sensor.
// Set the zone and the feed memory.
// Only one pallet is between the light array and the table, so its height is always known.

["sRun"] ----- ["sStep" >= 20] ----- [/"sZone"] ----- ["AtEntry"] ----- ( S "sZone" )
["sRun"] ----- ["sStep" >= 20] ----- [/"sZone"] ----- ["AtEntry"] ----- ( S "sFeed" )
["sFeed"] ----- [/"AtEntry"] ----- ( R "sFeed" )

Network 5: Measure the height
// The pallet moves through the light array.
// Remember the beams that were blocked.
// The load is shorter than the pallet, so the height must be stored.

["sRun"] ----- ["sZone"] ----- ["tHigh"] ----- ( S "sHigh" )
["sRun"] ----- ["sZone"] ----- ["tLow"] ----- ( S "sLow" )

Network 6: Table and side sensors
// The pallet is at the front of the table, or it leaves on a side.
// Measure 0.3 s and 0.5 s.
// The time ignores the gaps between the feet of the pallet.

["sRun"] ----- ["AtFront"] ----- [/"AtTurntableEntry"] ----- [ TON "T_Loaded", PT = T#300MS ]
( ["sGoRight"] ----- ["AtRightEntry"]  OR  [/"sGoRight"] ----- ["AtLeftEntry"] ) ----- ( "tSide" )
["sRun"] ----- ["sStep" == 50] ----- ["tSide"] ----- ( S "sSideSeen" )
["sRun"] ----- ["sStep" == 50] ----- ["sSideSeen"] ----- [/"tSide"] ----- [ TON "T_Out", PT = T#500MS ]

Network 7: Time in the step
// The scene runs and the step did not change.
// Measure how long the step is active.
// A step change or a stop restarts the time, so every wait gets its full time.

["sRun"] ----- ["sStep" == "sLastStep"] ----- [ TON "T_Step", PT = "T_StepLimit" ]
----- [ MOVE "sStep" -> "sLastStep" ]

Network 8: Copy the step
// Every cycle, before the step networks.
// Copy sStep to tStep. The step networks read only the copy.
// Only one step change is possible in one cycle.

----- [ MOVE "sStep" -> "tStep" ]
( ["tStep" == 10]  OR  ["tStep" == 15]  OR  ["tStep" == 30]  OR  ["tStep" == 40]  OR  ["tStep" == 50]  OR  ["tStep" == 60] ) ----- ( "tWatch" )

Network 9: Step 0: Wait for Start
// Scene is running.
// Go to step 10.
// After a reset or a PLC start the sequence begins here.

["tStep" == 0] ----- ["sRun"] ----- [ MOVE 10 -> "sStep" ]

Network 10: Step 10: Clear the table
// The rollers of the table run for 4 s.
// Then go to step 15.
// A pallet on the table moves to the front sensor, or leaves when the table is turned. Then a pallet may wait at the entry.

["tStep" == 10] ----- ["sRun"] ----- ["T_Step.ET" >= T#4S] ----- [/"AtTurntableEntry"] ----- [ MOVE 15 -> "sStep" ]
["tStep" == 10] ----- ["sRun"] ----- ["T_Step.ET" >= T#4S] ----- ["AtUnloadPosition"] ----- [ MOVE 15 -> "sStep" ]
["tStep" == 10] ----- ["sRun"] ----- ["T_Step.ET" >= T#4S] ----- ["AtFront"] ----- [ MOVE 15 -> "sStep" ]

Network 11: Step 15: Table to the entry
// A pallet is on the table: go to step 40 or 50, it goes left. Else turn the table back.
// Go to step 17 at the load position.
// After a restart the height is lost, so the pallet is taken as low.

["tStep" == 15] ----- ["sRun"] ----- ["AtFront"] ----- ["AtLoadPosition"] ----- [ MOVE 40 -> "sStep" ]
["tStep" == 15] ----- ["sRun"] ----- ["AtFront"] ----- ["AtLoadPosition"] ----- ( R "sGoRight" )
["tStep" == 15] ----- ["sRun"] ----- ["AtFront"] ----- ["AtUnloadPosition"] ----- [ MOVE 50 -> "sStep" ]
["tStep" == 15] ----- ["sRun"] ----- ["AtFront"] ----- ["AtUnloadPosition"] ----- ( R "sGoRight" )
["tStep" == 15] ----- ["sRun"] ----- ["AtFront"] ----- ["AtUnloadPosition"] ----- ( R "sSideSeen" )
["tStep" == 15] ----- ["sRun"] ----- [/"AtFront"] ----- ( R "sTurn" )
["tStep" == 15] ----- ["sRun"] ----- [/"AtFront"] ----- ["AtLoadPosition"] ----- [ MOVE 17 -> "sStep" ]

Network 12: Step 17: Clear the entry conveyor
// The entry conveyor runs for 15 s or until a pallet is at the table.
// Pallet: set the zone memory. Then go to step 20.
// A pallet from before the restart is taken as low.

["tStep" == 17] ----- ["sRun"] ----- ["AtTurntableEntry"] ----- [ MOVE 20 -> "sStep" ]
["tStep" == 17] ----- ["sRun"] ----- ["AtTurntableEntry"] ----- ( S "sZone" )
["tStep" == 17] ----- ["sRun"] ----- ["AtTurntableEntry"] ----- ( R "sHigh" )
["tStep" == 17] ----- ["sRun"] ----- ["T_Step.ET" >= T#15S] ----- [/"AtTurntableEntry"] ----- [ MOVE 20 -> "sStep" ]
["tStep" == 17] ----- ["sRun"] ----- ["T_Step.ET" >= T#15S] ----- [/"AtTurntableEntry"] ----- ( R "sZone" )

Network 13: Step 20: Wait for a pallet
// A pallet is at the turntable entry.
// Go to step 30.
// The table is empty and in line with the entry.

["tStep" == 20] ----- ["sRun"] ----- ["AtTurntableEntry"] ----- ["AtLoadPosition"] ----- [ MOVE 30 -> "sStep" ]

Network 14: Step 30: Load the table
// Entry conveyor and table rollers run.
// Go to step 40 when the pallet is at the front. Give the height to the table.
// The zone is free for the next pallet.

["tStep" == 30] ----- ["sRun"] ----- ["T_Loaded.Q"] ----- ["sHigh"] ----- ( S "sGoRight" )
["tStep" == 30] ----- ["sRun"] ----- ["T_Loaded.Q"] ----- [/"sHigh"] ----- ( R "sGoRight" )
["tStep" == 30] ----- ["sRun"] ----- ["T_Loaded.Q"] ----- [ MOVE 40 -> "sStep" ]
["tStep" == 30] ----- ["sRun"] ----- ["T_Loaded.Q"] ----- ( R "sZone" )
["tStep" == 30] ----- ["sRun"] ----- ["T_Loaded.Q"] ----- ( R "sHigh" )
["tStep" == 30] ----- ["sRun"] ----- ["T_Loaded.Q"] ----- ( R "sLow" )

Network 15: Step 40: Turn the table
// The table turns.
// Go to step 50 at the unload position.
// The rollers stand still during the turn.

["tStep" == 40] ----- ["sRun"] ----- ( S "sTurn" )
["tStep" == 40] ----- ["sRun"] ----- ["AtUnloadPosition"] ----- [ MOVE 50 -> "sStep" ]
["tStep" == 40] ----- ["sRun"] ----- ["AtUnloadPosition"] ----- ( R "sSideSeen" )

Network 16: Step 50: Unload the table
// The rollers run to the stored side.
// Count the pallet and go to step 60 when the side sensor was on and is clear.
// Low goes left, high goes right.

["tStep" == 50] ----- ["sRun"] ----- ["T_Out.Q"] ----- [ MOVE 60 -> "sStep" ]
["tStep" == 50] ----- ["sRun"] ----- ["T_Out.Q"] ----- [ "Counter" + 1 ]
["tStep" == 50] ----- ["sRun"] ----- ["T_Out.Q"] ----- ( R "sSideSeen" )

Network 17: Step 60: Turn the table back
// The table turns back.
// Go to step 20 at the load position.
// The table is ready for the next pallet.

["tStep" == 60] ----- ["sRun"] ----- ( R "sTurn" )
["tStep" == 60] ----- ["sRun"] ----- ["AtLoadPosition"] ----- [ MOVE 20 -> "sStep" ]

Network 18: Exit jam timer
// A pallet is at a side exit for 10 s.
// Start the jam timer.
// The exits are chutes, a pallet must not stay there.

["sRun"] ----- ( ["AtLeftExit"]  OR  ["AtRightExit"] ) ----- [ TON "T_ExitJam", PT = T#10S ]

Network 19: Set the fault
// A movement did not finish in time, or a special fault.
// Set the fault memory. The code is the number of the step that waited.
// The scene stops. The code shows where to look.

["tWatch"] ----- ["T_Step.Q"] ----- [/"sFault"] ----- ( S "sFault" )
["tWatch"] ----- ["T_Step.Q"] ----- [/"sFault"] ----- [ MOVE "sStep" -> "sFaultCode" ]
[/"sFault"] ----- ["sHigh"] ----- [/"sLow"] ----- ["AtTurntableEntry"] ----- ( S "sFault" )
[/"sFault"] ----- ["sHigh"] ----- [/"sLow"] ----- ["AtTurntableEntry"] ----- [ MOVE 91 -> "sFaultCode" ]
[/"sFault"] ----- ["T_ExitJam.Q"] ----- ( S "sFault" )
[/"sFault"] ----- ["T_ExitJam.Q"] ----- [ MOVE 92 -> "sFaultCode" ]

Network 20: Reset the memories
// Reset signal is on.
// Go back to the start condition and clear the fault.
// This network is after the set networks, so reset wins.

["tReset"] ----- [ MOVE 0 -> "sStep" ]
["tReset"] ----- ( R "sFault" )
["tReset"] ----- [ MOVE 0 -> "sFaultCode" ]
["tReset"] ----- ( R "sZone" )
["tReset"] ----- ( R "sFeed" )
["tReset"] ----- ( R "sHigh" )
["tReset"] ----- ( R "sLow" )
["tReset"] ----- ( R "sGoRight" )
["tReset"] ----- ( R "sSideSeen" )
["tReset"] ----- [ MOVE 0 -> "Counter" ]

Network 21: Clear without simulation
// The simulation is paused or stopped.
// Reset the memories of the moving parts.
// The Reset button does not clear them, so Reset never moves a machine part.

[/"FIORunning"] ----- ( R "sTurn" )

Network 22: Feeder and entry conveyor
// Feeder: no pallet waits, or the pallet is let in. Entry: a pallet is in the zone.
// Run the conveyors.
// The pallet waits at the table until the table is ready.

["sRun"] ----- ( [/"AtEntry"]  OR  ["sFeed"] ) ----- ( "FeederConveyor" )
["sRun"] ----- ( ["sStep" == 30]  OR  ["sStep" == 17]  OR  ["sStep" == 10] ----- ["AtTurntableEntry"] ----- ["AtLoadPosition"]  OR  ["sZone"] ----- [/"AtTurntableEntry"] ) ----- ( "EntryConveyor" )

Network 23: Turntable rollers
// Load in steps 10 and 30. In step 50 the stored side decides.
// Run the rollers in one direction.
// LoadIsLeft in the DB tells which direction goes left on the turned table.

["sRun"] ----- ( ["sStep" == 10]  OR  ["sStep" == 30] ----- [/"AtFront"]  OR  ["sStep" == 50] ----- ( [/"sGoRight"] ----- ["LoadIsLeft"]  OR  ["sGoRight"] ----- [/"LoadIsLeft"] ) ) ----- ( "Load" )
["sRun"] ----- ["sStep" == 50] ----- ( ["sGoRight"] ----- ["LoadIsLeft"]  OR  [/"sGoRight"] ----- [/"LoadIsLeft"] ) ----- ( "Unload" )

Network 24: Turn the table
// Turn memory.
// Turn the table to the sides. Without the memory it turns back.
// The memory holds during a stop and a reset, so the table keeps its position.

["sTurn"] ----- ( "Turn" )

Network 25: Side conveyors
// Scene is running.
// Run both side conveyors.
// They carry the pallets to the chutes.

["sRun"] ----- ( "LeftConveyor" )
["sRun"] ----- ( "RightConveyor" )

Network 26: Button lights
// Run memory and fault memory.
// Start light = running, Stop light = stopped, Reset light = fault.
// The operator sees the state on the panel.

["sRun"] ----- ( "StartLight" )
[/"sRun"] ----- ( "StopLight" )
["sFault"] ----- ( "ResetLight" )
["sRun"] ----- ["sStep" == 20] ----- ( "GreenIndicator" )
["sRun"] ----- ["sStep" <> 20] ----- ( "YellowIndicator" )
["sFault"] ----- ( "RedIndicator" )
```

## Demo

![Demo](docs/demo.gif)

The clip plays at 1.5 times the real speed.

## How to Run

1. In TIA Portal V16, use **Project -> Retrieve** and select the `.zap16` archive in `tia/`.
2. Compile the PLC program (hardware configuration and software).
3. Start **S7-PLCSIM Advanced**, set its instance to use the **Siemens PLCSIM Virtual Ethernet Adapter**, and download the program to the simulated S7-1500. Plain PLCSIM will not work here — the Factory I/O driver needs a real Ethernet endpoint to connect to.
4. In Factory I/O, open the built-in scene **Sorting by Height (Advanced)** from the scene library.
5. Open **File -> Drivers**, select the **Siemens S7-1200/1500** driver and set the model to **S7-1500**.
6. In the driver configuration set the offset of **Bool Inputs** to **50**. Map `FACTORY I/O (Running)` to the address of `FIO_Running`.
7. Press **Connect**, compare the points with the I/O map, then press **Run** in Factory I/O and put the PLC in RUN.
8. Turn the selector on the panel to **Auto** and press **Start**.

## Status

Done. Test list: [TESTS.md](TESTS.md). Notes: [PROCESS.md](PROCESS.md).
