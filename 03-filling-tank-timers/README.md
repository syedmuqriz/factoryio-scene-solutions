# 3 - Filling Tank (Timers)

## Objective

Fill a tank and empty it again with two buttons and two timers.

Lesson: Timers (TON). The tank has no level sensor, so time decides when it is full and when it is empty.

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
| Fill | `%I50.0` | Input | Push button, NO. TRUE while pressed. |
| Discharge | `%I50.1` | Input | Push button, NC (stop type). TRUE when not pressed, FALSE when pressed. |
| FIO_Running | `%I50.2` | Input | Factory I/O status. TRUE while the simulation runs. |
| Fill valve | `%Q0.0` | Output | Fill valve of the tank. TRUE opens the valve. |
| Filling | `%Q0.1` | Output | Light of the Fill button. TRUE while the tank fills. |
| Discharge valve | `%Q0.2` | Output | Discharge valve of the tank. TRUE opens the valve. |
| Discharging | `%Q0.3` | Output | Light of the Discharge button. TRUE while the tank empties. |
| Timer | `%QD100` | Output (DInt) | Digital display. Seconds since the valve opened. |

Full tag table: [`src/PLC_Tags.xlsx`](src/PLC_Tags.xlsx).

## Sequence

1. **Start filling:** Fill button pressed, tank not filled yet, not emptying. Set the filling memory.
2. **Fill timer:** Filling memory is on. Run the timer for FillTime.
3. **Stop filling:** Fill timer is done. Reset the filling memory and remember that the tank is filled.
4. **Start emptying:** Discharge button pressed (NC, reads FALSE), not filling. Set the emptying memory.
5. **Discharge timer:** Emptying memory is on. Run the timer for DischargeTime.
6. **Stop emptying:** Discharge timer is done. Reset the emptying memory and the filled memory.
7. **Fill valve and light:** Filling memory is on. Open the fill valve and switch on the Fill light.
8. **Discharge valve and light:** Emptying memory is on. Open the discharge valve and switch on the Discharge light.
9. **Show seconds:** Every cycle. Move both timer values to ms numbers, add them, divide by 1000 for seconds.

## Interlocks

- Filling and emptying never run together.
- No second fill on a full tank, because the tank could overflow.
- Both valves close when the simulation stops or pauses.

## Faults

None.

## Stop, restart and reset

The panel has no Stop button. Stopping or pausing Factory I/O closes both valves. The memory `TankFilled` is then cleared, so press Discharge first if water is still in the tank.

## Settings

These values are in `DB_FillingTank`. They can be changed online.

| Name | Start value | Meaning |
|---|---|---|
| `FillTime` | T#10S | Time the fill valve stays open. Tune here. |
| `DischargeTime` | T#30S | Time the discharge valve stays open. Tune here. |

## Logic

All logic is in `Main` [OB1]. The memories are in `DB_FillingTank`.

Block exports: [`src/`](src/).

```
Network 1: Start filling
// Fill button pressed, tank not filled yet, not emptying.
// Set the filling memory.
// The tank fills after one short press. No second fill on a full tank.

["Fill"] ----- [/"TankFilled"] ----- [/"sDischarge"] ----- ["FIO_Running"] ----- ( S "sFill" )

Network 2: Fill timer
// Filling memory is on.
// Run the timer for FillTime.
// The tank has no level sensor, so the time decides when it is full.

["sFill"] ----- [ TON "T_Fill", PT = "FillTime" ]

Network 3: Stop filling
// Fill timer is done.
// Reset the filling memory and remember that the tank is filled.
// The memory blocks a second fill, so the tank does not overflow.

["T_Fill.Q"] ----- ( R "sFill" )
["T_Fill.Q"] ----- ( S "TankFilled" )

Network 4: Start emptying
// Discharge button pressed (NC, reads FALSE), not filling.
// Set the emptying memory.
// Works also with a half full tank, for example after a PLC restart.

[/"Discharge"] ----- [/"sFill"] ----- ["FIO_Running"] ----- ( S "sDischarge" )

Network 5: Discharge timer
// Emptying memory is on.
// Run the timer for DischargeTime.
// The time decides when the tank is empty.

["sDischarge"] ----- [ TON "T_Discharge", PT = "DischargeTime" ]

Network 6: Stop emptying
// Discharge timer is done.
// Reset the emptying memory and the filled memory.
// The next fill is allowed again.

["T_Discharge.Q"] ----- ( R "sDischarge" )
["T_Discharge.Q"] ----- ( R "TankFilled" )

Network 7: Stop when simulation not running
// Factory I/O is paused or stopped.
// Reset all memories.
// This network is after the set networks, so reset wins.

[/"FIO_Running"] ----- ( R "sFill" )
[/"FIO_Running"] ----- ( R "sDischarge" )
[/"FIO_Running"] ----- ( R "TankFilled" )

Network 8: Fill valve and light
// Filling memory is on.
// Open the fill valve and switch on the Fill light.
// One network writes each output.

["sFill"] ----- ( "Fill valve" )
["sFill"] ----- ( "Filling" )

Network 9: Discharge valve and light
// Emptying memory is on.
// Open the discharge valve and switch on the Discharge light.
// One network writes each output.

["sDischarge"] ----- ( "Discharge valve" )
["sDischarge"] ----- ( "Discharging" )

Network 10: Show seconds
// Every cycle.
// Move both timer values to ms numbers, add them, divide by 1000 for seconds.
// Only one timer runs at a time, the other one is 0.

----- [ MOVE "T_Fill.ET" -> "sMsFill" ]
----- [ MOVE "T_Discharge.ET" -> "sMsDischarge" ]
----- [ "sMsFill" + "sMsDischarge" -> "sMs" ]
----- [ "sMs" / 1000 -> "Timer" ]
```

## Demo

![Demo](docs/demo.gif)

The clip plays at 2 times the real speed.

## How to Run

1. In TIA Portal V16, use **Project -> Retrieve** and select the `.zap16` archive in `tia/`.
2. Compile the PLC program (hardware configuration and software).
3. Start **S7-PLCSIM Advanced**, set its instance to use the **Siemens PLCSIM Virtual Ethernet Adapter**, and download the program to the simulated S7-1500. Plain PLCSIM will not work here — the Factory I/O driver needs a real Ethernet endpoint to connect to.
4. In Factory I/O, open the built-in scene **3 - Filling Tank (Timers)** from the scene library.
5. Open **File -> Drivers**, select the **Siemens S7-1200/1500** driver and set the model to **S7-1500**.
6. In the driver configuration set the offset of **Bool Inputs** to **50**. Map `FACTORY I/O (Running)` to the address of `FIO_Running`. Map also: `Timer` to `%QD100`.
7. Press **Connect**, compare the points with the I/O map, then press **Run** in Factory I/O and put the PLC in RUN.

## Status

Done. Test list: [TESTS.md](TESTS.md). Notes: [PROCESS.md](PROCESS.md).
