# Production Line

## Objective

Make the same number of lids and bases with two machining centers.

Lesson: Two machines that work at the same time, with one common conveyor.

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
| Lids at entry | `%I50.0` | Input | Retroreflective sensor. TRUE when beam clear, FALSE when item detected. |
| Lids center (busy) | `%I50.1` | Input | TRUE while the lid center works. |
| Lids center (has error) | `%I50.2` | Input | TRUE when a wrong item is at the entry of the center. |
| Lids at exit | `%I50.3` | Input | Retroreflective sensor. TRUE when beam clear, FALSE when item detected. |
| Bases at entry | `%I50.4` | Input | Retroreflective sensor. TRUE when beam clear, FALSE when item detected. |
| Bases center (busy) | `%I50.5` | Input | TRUE while the base center works. |
| Bases center (has error) | `%I50.6` | Input | TRUE when a wrong item is at the entry of the center. |
| Bases at exit | `%I50.7` | Input | Retroreflective sensor. TRUE when beam clear, FALSE when item detected. |
| FIO_Running | `%I51.0` | Input | Factory I/O status. TRUE while the simulation runs. |
| Lids raw conveyor | `%Q0.0` | Output | Conveyor motor. TRUE runs the conveyor. |
| Lids center (produce lids) | `%Q0.1` | Output | TRUE = the center makes lids, FALSE = it makes bases. |
| Lids center (start) | `%Q0.2` | Output | Start signal of the lid center. |
| Lids center (reset) | `%Q0.3` | Output | Reset signal of the lid center. |
| Lids center (stop) | `%Q0.4` | Output | Stop signal of the lid center. |
| Lids exit conveyor 1 | `%Q0.5` | Output | Conveyor motor. TRUE runs the conveyor. |
| Lids exit conveyor 2 | `%Q0.6` | Output | Conveyor motor. TRUE runs the conveyor. |
| Bases raw conveyor | `%Q0.7` | Output | Conveyor motor. TRUE runs the conveyor. |
| Bases center (produce lids) | `%Q1.0` | Output | TRUE = the center makes lids, FALSE = it makes bases. |
| Bases center (start) | `%Q1.1` | Output | Start signal of the base center. |
| Bases center (reset) | `%Q1.2` | Output | Reset signal of the base center. |
| Bases center (stop) | `%Q1.3` | Output | Stop signal of the base center. |
| Bases exit conveyor 1 | `%Q1.4` | Output | Conveyor motor. TRUE runs the conveyor. |
| Bases exit conveyor 2 | `%Q1.5` | Output | Conveyor motor. TRUE runs the conveyor. |
| Exit conveyor | `%Q1.6` | Output | Conveyor motor. TRUE runs the conveyor. |
| Lids counter | `%QD100` | Output (DInt) | Digital display. Number of finished lids. |
| Bases counter | `%QD104` | Output (DInt) | Digital display. Number of finished bases. |

Full tag table: [`src/PLC_Tags.xlsx`](src/PLC_Tags.xlsx).

## Sequence

1. **Fault of the lid center:** The center works on one part for 60 s, or it reports an error for 2 s. Or a part blocks the exit beam for 10 s. Set the fault memory and the code: 10 time, 11 wrong item, 12 exit.
2. **Fault of the base center:** The center works on one part for 60 s, or it reports an error for 2 s. Or a part blocks the exit beam for 10 s. Set the fault memory and the code: 20 time, 21 wrong item, 22 exit.
3. **Run the lid center:** The simulation runs and the center has no fault. Give the start signal, else the stop signal. Reset while the simulation is off.
4. **Run the base center:** The simulation runs and the center has no fault. Give the start signal, else the stop signal. Reset while the simulation is off.
5. **Raw conveyor of the lid center:** No raw part is at the entry beam (TRUE = clear), or the center is free. Run the raw conveyor.
6. **Raw conveyor of the base center:** No raw part is at the entry beam (TRUE = clear), or the center is free. Run the raw conveyor.
7. **Count the lids:** A lid blocks the exit beam and then the beam is clear. Count the lid and remember that it has just left.
8. **Count the bases:** A base blocks the exit beam and then the beam is clear. Count the base and remember that it has just left.
9. **First exit conveyors:** The other lane has not sent a part in the last 1.5 s. Run the first exit conveyor. The lids have priority when both parts come together.
10. **Other exit conveyors:** The simulation runs. Run the second exit conveyors and the common conveyor.

## Interlocks

- Each center has its own fault. The other center goes on.
- The two lanes do not send a part to the common conveyor at the same time.

## Faults

| Code | Cause | What to do |
|---|---|---|
| 10 / 20 | Lid / base center works on one part for 60 s | Free the part, stop and run the scene |
| 11 / 21 | Lid / base center reports an error for 2 s | Check the raw part, stop and run the scene |
| 12 / 22 | Lid / base stays in the exit beam for 10 s | Free the exit, stop and run the scene |

## Stop, restart and reset

The scene has no operator panel. It starts with Run and stops with Stop in Factory I/O. Stopping the scene also clears a fault.

## Settings

These values are in `DB_ProductionLine`. They can be changed online.

| Name | Start value | Meaning |
|---|---|---|
| `LidsCenterMakesLids` | true | Product of the lids center, TRUE = lids |
| `BasesCenterMakesLids` | false | Product of the bases center, FALSE = bases |
| `MergeTime` | T#1S500MS | Smallest time between a lid and a base. Tune here. |
| `BusyLimit` | T#60S | Longest time for one part |

## Logic

`Main` [OB1] calls `FB_ProductionLine` with the instance `DB_ProductionLine`. All tags are connected at this call.

Block exports: [`src/`](src/).

```
Network 1: Fault of the lid center
// The center works on one part for 60 s, or it reports an error for 2 s.
// Or a part blocks the exit beam for 10 s. Set the fault memory and the code: 10 time, 11 wrong item, 12 exit.
// The center and its exit stop. The other center goes on.

["FIORunning"] ----- ["LidsCenterBusy"] ----- [ TON "T_LidsBusy", PT = "BusyLimit" ]
["FIORunning"] ----- ["LidsCenterHasError"] ----- [ TON "T_LidsError", PT = T#2S ]
["FIORunning"] ----- [/"LidsAtExit"] ----- [ TON "T_LidsJam", PT = T#10S ]
["T_LidsJam.Q"] ----- ( S "sLidsFault" )
["T_LidsJam.Q"] ----- [ MOVE 12 -> "sFaultCode" ]
["T_LidsBusy.Q"] ----- ( S "sLidsFault" )
["T_LidsBusy.Q"] ----- [ MOVE 10 -> "sFaultCode" ]
["T_LidsError.Q"] ----- ( S "sLidsFault" )
["T_LidsError.Q"] ----- [ MOVE 11 -> "sFaultCode" ]
[/"FIORunning"] ----- ( R "sLidsFault" )
[/"FIORunning"] ----- [ MOVE 0 -> "sFaultCode" ]

Network 2: Fault of the base center
// The center works on one part for 60 s, or it reports an error for 2 s.
// Or a part blocks the exit beam for 10 s. Set the fault memory and the code: 20 time, 21 wrong item, 22 exit.
// The center and its exit stop. The other center goes on.

["FIORunning"] ----- ["BasesCenterBusy"] ----- [ TON "T_BasesBusy", PT = "BusyLimit" ]
["FIORunning"] ----- ["BasesCenterHasError"] ----- [ TON "T_BasesError", PT = T#2S ]
["FIORunning"] ----- [/"BasesAtExit"] ----- [ TON "T_BasesJam", PT = T#10S ]
["T_BasesJam.Q"] ----- ( S "sBasesFault" )
["T_BasesJam.Q"] ----- [ MOVE 22 -> "sFaultCode" ]
["T_BasesBusy.Q"] ----- ( S "sBasesFault" )
["T_BasesBusy.Q"] ----- [ MOVE 20 -> "sFaultCode" ]
["T_BasesError.Q"] ----- ( S "sBasesFault" )
["T_BasesError.Q"] ----- [ MOVE 21 -> "sFaultCode" ]
[/"FIORunning"] ----- ( R "sBasesFault" )
[/"FIORunning"] ----- [ MOVE 0 -> "sFaultCode" ]

Network 3: Run the lid center
// The simulation runs and the center has no fault.
// Give the start signal, else the stop signal. Reset while the simulation is off.
// Produce lids is TRUE, so this center makes lids.

["FIORunning"] ----- [/"sLidsFault"] ----- ( "LidsCenterStart" )
( [/"FIORunning"]  OR  ["sLidsFault"] ) ----- ( "LidsCenterStop" )
[/"FIORunning"] ----- ( "LidsCenterReset" )
["LidsCenterMakesLids"] ----- ( "LidsCenterProduceLids" )

Network 4: Run the base center
// The simulation runs and the center has no fault.
// Give the start signal, else the stop signal. Reset while the simulation is off.
// Produce lids is FALSE, so this center makes bases.

["FIORunning"] ----- [/"sBasesFault"] ----- ( "BasesCenterStart" )
( [/"FIORunning"]  OR  ["sBasesFault"] ) ----- ( "BasesCenterStop" )
[/"FIORunning"] ----- ( "BasesCenterReset" )
["BasesCenterMakesLids"] ----- ( "BasesCenterProduceLids" )

Network 5: Raw conveyor of the lid center
// No raw part is at the entry beam (TRUE = clear), or the center is free.
// Run the raw conveyor.
// While the center works, the next raw part waits at the beam.

["FIORunning"] ----- [/"sLidsFault"] ----- ( ["LidsAtEntry"]  OR  [/"LidsCenterBusy"] ) ----- ( "LidsRawConveyor" )

Network 6: Raw conveyor of the base center
// No raw part is at the entry beam (TRUE = clear), or the center is free.
// Run the raw conveyor.
// While the center works, the next raw part waits at the beam.

["FIORunning"] ----- [/"sBasesFault"] ----- ( ["BasesAtEntry"]  OR  [/"BasesCenterBusy"] ) ----- ( "BasesRawConveyor" )

Network 7: Count the lids
// A lid blocks the exit beam and then the beam is clear.
// Count the lid and remember that it has just left.
// The other lane waits a short time, so both parts do not meet.

["sLidsSeen"] ----- ["LidsAtExit"] ----- [ "LidsCounter" + 1 ]
["sLidsSeen"] ----- ["LidsAtExit"] ----- ( S "sLidsGone" )
["sLidsSeen"] ----- ["LidsAtExit"] ----- ( R "sLidsSeen" )
["FIORunning"] ----- [/"LidsAtExit"] ----- ( S "sLidsSeen" )
["FIORunning"] ----- ["sLidsGone"] ----- [ TON "T_LidsGap", PT = "MergeTime" ]
["T_LidsGap.Q"] ----- ( R "sLidsGone" )
[/"FIORunning"] ----- ( R "sLidsSeen" )
[/"FIORunning"] ----- ( R "sLidsGone" )
[/"FIORunning"] ----- [ MOVE 0 -> "LidsCounter" ]

Network 8: Count the bases
// A base blocks the exit beam and then the beam is clear.
// Count the base and remember that it has just left.
// The other lane waits a short time, so both parts do not meet.

["sBasesSeen"] ----- ["BasesAtExit"] ----- [ "BasesCounter" + 1 ]
["sBasesSeen"] ----- ["BasesAtExit"] ----- ( S "sBasesGone" )
["sBasesSeen"] ----- ["BasesAtExit"] ----- ( R "sBasesSeen" )
["FIORunning"] ----- [/"BasesAtExit"] ----- ( S "sBasesSeen" )
["FIORunning"] ----- ["sBasesGone"] ----- [ TON "T_BasesGap", PT = "MergeTime" ]
["T_BasesGap.Q"] ----- ( R "sBasesGone" )
[/"FIORunning"] ----- ( R "sBasesSeen" )
[/"FIORunning"] ----- ( R "sBasesGone" )
[/"FIORunning"] ----- [ MOVE 0 -> "BasesCounter" ]

Network 9: First exit conveyors
// The other lane has not sent a part in the last 1.5 s.
// Run the first exit conveyor. The lids have priority when both parts come together.
// Lids and bases then reach the common conveyor one after the other. A lane with a fault does not block the other lane.

["FIORunning"] ----- [/"sLidsFault"] ----- ( ["LidsAtExit"]  OR  [/"sBasesGone"] ) ----- ( "LidsExitConveyor1" )
["FIORunning"] ----- [/"sBasesFault"] ----- ( ["BasesAtExit"]  OR  [/"sLidsGone"] ----- ( ["LidsAtExit"]  OR  ["sLidsFault"] ) ) ----- ( "BasesExitConveyor1" )

Network 10: Other exit conveyors
// The simulation runs.
// Run the second exit conveyors and the common conveyor.
// They only carry the parts away.

["FIORunning"] ----- ( "LidsExitConveyor2" )
["FIORunning"] ----- ( "BasesExitConveyor2" )
["FIORunning"] ----- ( "ExitConveyor" )
```

## Demo

![Demo](docs/demo.gif)

The clip plays at 2 times the real speed.

## How to Run

1. In TIA Portal V16, use **Project -> Retrieve** and select the `.zap16` archive in `tia/`.
2. Compile the PLC program (hardware configuration and software).
3. Start **S7-PLCSIM Advanced**, set its instance to use the **Siemens PLCSIM Virtual Ethernet Adapter**, and download the program to the simulated S7-1500. Plain PLCSIM will not work here — the Factory I/O driver needs a real Ethernet endpoint to connect to.
4. In Factory I/O, open the built-in scene **Production Line** from the scene library.
5. Open **File -> Drivers**, select the **Siemens S7-1200/1500** driver and set the model to **S7-1500**.
6. In the driver configuration set the offset of **Bool Inputs** to **50**. Map `FACTORY I/O (Running)` to the address of `FIO_Running`.
7. Press **Connect**, compare the points with the I/O map, then press **Run** in Factory I/O and put the PLC in RUN.

## Status

Done. Test list: [TESTS.md](TESTS.md). Notes: [PROCESS.md](PROCESS.md).
