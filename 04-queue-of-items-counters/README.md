# 4 - Queue of Items (Counters)

## Objective

Load three boxes on the buffer conveyor, then unload all three.

Lesson: Counter (CTUD). Boxes count up at the entry and down at the exit.

## Difficulty

Beginner

## Software

- TIA Portal V16
- SIMATIC S7-1500 (software controller target in simulation)
- S7-PLCSIM Advanced, over the Siemens PLCSIM Virtual Ethernet Adapter
- Factory I/O
- Factory I/O driver: Siemens S7-1200/1500

## I/O Map

| Tag | Address | Type | Description |
|---|---|---|---|
| Item ready | `%I50.0` | Input | Retroreflective sensor. TRUE when beam clear, FALSE when item detected. |
| At entry | `%I50.1` | Input | Retroreflective sensor. TRUE when beam clear, FALSE when item detected. |
| At exit | `%I50.2` | Input | Retroreflective sensor. TRUE when beam clear, FALSE when item detected. |
| FIO_Running | `%I50.3` | Input | Factory I/O status. TRUE while the simulation runs. |
| Entry conveyor | `%Q0.0` | Output | Conveyor motor. TRUE runs the conveyor. |
| Buffer conveyor | `%Q0.1` | Output | Conveyor motor. TRUE runs the conveyor. |

Full tag table: [`src/PLC_Tags.xlsx`](src/PLC_Tags.xlsx).

## Sequence

1. **Box passes the entry:** At entry sees a box (beam blocked, FALSE). Remember that a box is entering. Start the gap time when the beam is clear.
2. **Box passes the exit:** At exit sees a box (beam blocked, FALSE). Remember the box. When the beam is clear again, the box is out.
3. **Count the boxes:** Box in counts up, box out counts down. The counter value is the number of boxes on the buffer conveyor.
4. **Start and stop unloading:** Three boxes are on the conveyor (QU). Set unloading. Reset it when the conveyor is empty (QD) for 1.5 s.
5. **Empty the conveyor at start:** Simulation was off or the PLC was started. Run the buffer conveyor until the exit is clear for 10 s.
6. **Jam:** The conveyor runs, but the entry or the exit stays blocked for 5 s. Set the jam memory and stop both conveyors.
7. **Entry conveyor:** Loading: not unloading, not emptying, no jam. Run the entry conveyor.
8. **Buffer conveyor:** A box is entering, or the conveyor unloads or empties. Run the buffer conveyor.

## Interlocks

- The entry conveyor stops while the buffer unloads.
- Loading starts again only when the count is 0 and the last box is out.
- A jam stops both conveyors.

## Faults

| Code | Cause | What to do |
|---|---|---|
| jam memory | Entry or exit beam blocked for 5 s while the conveyor runs | Stop the scene, remove the box, run the scene again |

## Stop, restart and reset

The scene has no buttons. It starts with Run and stops with Stop in Factory I/O. After every start the buffer runs until the exit was clear for 10 s, because old boxes are not in the counter.

## Settings

These values are in `DB_QueueOfItems`. They can be changed online.

| Name | Start value | Meaning |
|---|---|---|
| `BoxLimit` | 3 | Boxes in one batch |

## Logic

All logic is in `Main` [OB1]. The memories are in `DB_QueueOfItems`.

Block exports: [`src/`](src/).

```
Network 1: Box passes the entry
// At entry sees a box (beam blocked, FALSE).
// Remember that a box is entering. Start the gap time when the beam is clear.
// The gap keeps the boxes apart, so the exit sensor can count them.

[/"At entry"] ----- ["FIO_Running"] ----- [/"sUnload"] ----- [/"sPurge"] ----- ( S "sBoxEntering" )
["sBoxEntering"] ----- ["At entry"] ----- [ TON "T_Gap", PT = T#400MS ]
["T_Gap.Q"] ----- ( "sBoxIn" )
["sBoxIn"] ----- ( R "sBoxEntering" )

Network 2: Box passes the exit
// At exit sees a box (beam blocked, FALSE).
// Remember the box. When the beam is clear again, the box is out.
// One pulse for each box goes to the counter.

["sBoxLeaving"] ----- ["At exit"] ----- ( "sBoxOut" )
["sBoxOut"] ----- ( R "sBoxLeaving" )
[/"At exit"] ----- ["FIO_Running"] ----- ( S "sBoxLeaving" )

Network 3: Count the boxes
// Box in counts up, box out counts down.
// The counter value is the number of boxes on the buffer conveyor.
// This is the lesson of the scene: one CTUD for load and unload.

( [/"FIO_Running"]  OR  ["sPurge"] ) ----- ( "sClear" )
----- [ CTUD "C_Boxes", CU = "sBoxIn", CD = "sBoxOut", R = "sClear", PV = "BoxLimit" ]

Network 4: Start and stop unloading
// Three boxes are on the conveyor (QU).
// Set unloading. Reset it when the conveyor is empty (QD) for 1.5 s.
// The extra time pushes the last box on the chute.

["C_Boxes.QU"] ----- ( S "sUnload" )
["sUnload"] ----- ["C_Boxes.QD"] ----- [ TON "T_Empty", PT = T#1S500MS ]
( ["T_Empty.Q"]  OR  [/"FIO_Running"] ) ----- ( R "sUnload" )

Network 5: Empty the conveyor at start
// Simulation was off or the PLC was started.
// Run the buffer conveyor until the exit is clear for 10 s.
// Old boxes on the conveyor are not in the counter, so they must leave first.

["sPurge"] ----- ["At exit"] ----- ["FIO_Running"] ----- [ TON "T_Purge", PT = T#10S ]
["T_Purge.Q"] ----- ( R "sPurge" )
[/"FIO_Running"] ----- ( S "sPurge" )

Network 6: Jam
// The conveyor runs, but the entry or the exit stays blocked for 5 s.
// Set the jam memory and stop both conveyors.
// A box is stuck or the sensor is stuck. Stop the scene to clear it.

[/"sJam"] ----- ["FIO_Running"] ----- ( [/"At entry"] ----- [/"sUnload"] ----- [/"sPurge"]  OR  [/"At exit"] ----- ( ["sUnload"]  OR  ["sPurge"] ) ) ----- [ TON "T_Jam", PT = T#5S ]
["T_Jam.Q"] ----- ( S "sJam" )
[/"FIO_Running"] ----- ( R "sJam" )

Network 7: Entry conveyor
// Loading: not unloading, not emptying, no jam.
// Run the entry conveyor.
// It stops at three boxes, so box four waits.

["FIO_Running"] ----- [/"sUnload"] ----- [/"sPurge"] ----- [/"sJam"] ----- ( "Entry conveyor" )

Network 8: Buffer conveyor
// A box is entering, or the conveyor unloads or empties.
// Run the buffer conveyor.
// It moves one box length for each new box, so the queue grows step by step.

["FIO_Running"] ----- [/"sJam"] ----- ( ["sBoxEntering"]  OR  ["sUnload"]  OR  ["sPurge"] ) ----- ( "Buffer conveyor" )
```

## Demo

![Demo](docs/demo.gif)

## How to Run

1. In TIA Portal V16, use **Project -> Retrieve** and select the `.zap16` archive in `tia/`.
2. Compile the PLC program (hardware configuration and software).
3. Start **S7-PLCSIM Advanced**, set its instance to use the **Siemens PLCSIM Virtual Ethernet Adapter**, and download the program to the simulated S7-1500. Plain PLCSIM will not work here — the Factory I/O driver needs a real Ethernet endpoint to connect to.
4. In Factory I/O, open the built-in scene **4 - Queue of Items (Counters)** from the scene library.
5. Open **File -> Drivers**, select the **Siemens S7-1200/1500** driver and set the model to **S7-1500**.
6. In the driver configuration set the offset of **Bool Inputs** to **50**. Map `FACTORY I/O (Running)` to the address of `FIO_Running`.
7. Press **Connect**, compare the points with the I/O map, then press **Run** in Factory I/O and put the PLC in RUN.

## Status

Done. Test list: [TESTS.md](TESTS.md). Notes: [PROCESS.md](PROCESS.md).
