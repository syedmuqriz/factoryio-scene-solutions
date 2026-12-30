# Level Control

## Objective

Hold the level of a tank at the set point.

Lesson: PID control with `PID_Compact` in a cyclic interrupt (OB30).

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
| Start | `%I50.0` | Input | Push button, NO. TRUE while pressed. |
| Reset | `%I50.1` | Input | Push button, NO. TRUE while pressed. |
| Stop | `%I50.2` | Input | Push button, NC. TRUE when not pressed, FALSE when pressed. |
| FIO_Running | `%I50.3` | Input | Factory I/O status. TRUE while the simulation runs. |
| Start light | `%Q0.0` | Output | Button light. TRUE switches it on. |
| Reset light | `%Q0.1` | Output | Button light. TRUE switches it on. |
| Stop light | `%Q0.2` | Output | Button light. TRUE switches it on. |
| Level meter | `%ID100` | Input (Real) | Level in the tank, 0.0 to 10.0 V = 0 to 3 m. |
| Flow meter | `%ID104` | Input (Real) | Flow meter of the tank, in V. Not used by the logic. |
| Setpoint | `%ID108` | Input (Real) | Potentiometer, 0.0 to 10.0 V = 0 to 100 percent. |
| Fill valve | `%QD100` | Output (Real) | Fill valve, 0.0 to 10.0 V. |
| Discharge valve | `%QD104` | Output (Real) | Discharge valve, 0.0 to 10.0 V. |
| SP | `%QD108` | Output (DInt) | Digital display. Set point in percent. |
| PV | `%QD112` | Output (DInt) | Digital display. Level in percent. |

Full tag table: [`src/PLC_Tags.xlsx`](src/PLC_Tags.xlsx).

## Sequence

1. **Scale level and set point:** Every cycle. Change 0 to 10 V to 0 to 100 percent. Limit the set point.
2. **Displays:** Every cycle. Send set point and level to the displays as whole numbers.
3. **PID mode:** Running: 3 = automatic. Stopped: 0 = inactive. Move the wanted mode. OB PID_Cyclic starts it.
4. **Fill valve:** Stopped: 0 V. Running: PID output in percent, divided by 10. Move the value to the fill valve. The last active line wins.
5. **Discharge valve:** Stopped: 0 V. Running, or fault 20 with a level above the highest set point: fixed opening. Move the value to the discharge valve.

## Interlocks

- Both valves close when the scene does not run.
- The set point is limited to 90 %.
- A level above 97 % stops the scene. Then only the discharge valve opens, until the level is below 90 %.

## Faults

| Code | Cause | What to do |
|---|---|---|
| 10 | Fill valve fully open for 3 minutes without effect | Check the level sensor, Reset, Start |
| 20 | Level above 97 % | Wait until the tank is below 90 %, Reset, Start |
| 30 | `PID_Compact` reports an error | Check the block online, Reset, Start |

## Stop, restart and reset

The panel of this scene has no E-stop and no selector. Stop, a fault or a stopped simulation close both valves and switch the PID to inactive. A new Start press is always needed. Reset clears the fault and never opens a valve.

## Settings

These values are in `DB_LevelControl`. They can be changed online.

| Name | Start value | Meaning |
|---|---|---|
| `DischargeOpen` | 5.0 | Discharge valve in run, V. This is the load of the control loop. |
| `SetMax` | 90.0 | Highest set point in percent |
| `PidGain` | 10.0 | PID gain. Tune here. |
| `PidTi` | 12.0 | PID integral time in s. Tune here. |
| `PidTd` | 0.0 | PID derivative time in s. Tune here. |
| `LevelMax` | 97.0 | Level in percent that gives a fault |

## Logic

`Main` [OB1] calls `FB_LevelControl` with the instance `DB_LevelControl`. All tags are connected at this call. The PID runs in `PID_Cyclic` [OB30].

Block exports: [`src/`](src/).

```
Network 1: Start and stop
// Start button pressed. Stop are NC and healthy, no fault.
// Set the run memory. Any stop condition resets it.
// The reset is after the set, so stop always wins. A new Start press is needed after every stop.

----- [ R_TRIG "R_Start", CLK = "Start" ]
["Stop"] ----- ["FIORunning"] ----- ( "tOK" )
["R_Start.Q"] ----- ["tOK"] ----- [/"sFault"] ----- ( S "sRun" )
( [/"tOK"]  OR  ["sFault"] ) ----- ( R "sRun" )

Network 2: Reset request
// Reset button pressed while stopped, or the simulation is off.
// Make one reset signal for the whole block.
// Reset never starts a motion. It clears the memories at the end of the block.

( ["Reset"] ----- [/"sRun"]  OR  [/"FIORunning"] ) ----- ( "tReset" )

Network 3: Scale level and set point
// Every cycle.
// Change 0 to 10 V to 0 to 100 percent. Limit the set point.
// The PID works in percent. The limit keeps the tank from overflowing.

----- [ NORM_X + SCALE_X "LevelMeter" (0.0 to 10.0) -> "sLevelPct" (0.0 to 100.0) ]
----- [ NORM_X + SCALE_X "Setpoint" (0.0 to 10.0) -> "sSetPct" (0.0 to 100.0) ]
["sSetPct" > "SetMax"] ----- [ MOVE "SetMax" -> "sSetPct" ]

Network 4: Displays
// Every cycle.
// Send set point and level to the displays as whole numbers.
// The operator can compare both values.

----- [ MOVE "sSetPct" -> "SP" ]
----- [ MOVE "sLevelPct" -> "PV" ]

Network 5: PID mode
// Running: 3 = automatic. Stopped: 0 = inactive.
// Move the wanted mode. OB PID_Cyclic starts it.
// In inactive mode the integral part does not run away.

----- [ MOVE 0 -> "sModeReq" ]
["sRun"] ----- [ MOVE 3 -> "sModeReq" ]

Network 6: Set the fault
// Level too high, valve fully open without effect for 3 minutes, or PID error.
// Set the fault memory and the code: 20 high level, 10 no filling, 30 PID.
// The fill valve closes. This also finds a level sensor that is stuck.

----- [ "sSetPct" - 10.0 -> "sLowPct" ]
["sRun"] ----- ["sPidOut" >= 99.0] ----- ["sLevelPct" < "sLowPct"] ----- [ TON "T_NoFill", PT = T#3M ]
["T_NoFill.Q"] ----- ( S "sFault" )
["T_NoFill.Q"] ----- [ MOVE 10 -> "sFaultCode" ]
["sRun"] ----- ["sLevelPct" >= "LevelMax"] ----- ( S "sFault" )
["sRun"] ----- ["sLevelPct" >= "LevelMax"] ----- [ MOVE 20 -> "sFaultCode" ]
["sRun"] ----- ["sPidError"] ----- ( S "sFault" )
["sRun"] ----- ["sPidError"] ----- [ MOVE 30 -> "sFaultCode" ]

Network 7: Reset the memories
// Reset signal is on.
// Go back to the start condition and clear the fault.
// This network is after the set networks, so reset wins.

["tReset"] ----- ( R "sFault" )
["tReset"] ----- [ MOVE 0 -> "sFaultCode" ]

Network 8: Fill valve
// Stopped: 0 V. Running: PID output in percent, divided by 10.
// Move the value to the fill valve. The last active line wins.
// The PID opens the valve more when the level is too low.

----- [ MOVE 0.0 -> "FillValve" ]
["sRun"] ----- [ "sPidOut" / 10.0 -> "FillValve" ]

Network 9: Discharge valve
// Stopped: 0 V. Running, or fault 20 with a level above the highest set point: fixed opening.
// Move the value to the discharge valve.
// In run the PID then has something to do. After fault 20 the tank empties to 90 %, or nobody could start again.

----- [ MOVE 0.0 -> "DischargeValve" ]
( ["sRun"]  OR  ["FIORunning"] ----- ["sFaultCode" == 20] ----- ["sLevelPct" > "SetMax"] ) ----- [ MOVE "DischargeOpen" -> "DischargeValve" ]

Network 10: Button lights
// Run memory and fault memory.
// Start light = running, Stop light = stopped, Reset light = fault.
// The operator sees the state on the panel.

["sRun"] ----- ( "StartLight" )
[/"sRun"] ----- ( "StopLight" )
["sFault"] ----- ( "ResetLight" )
```

## Demo

![Demo](docs/demo.gif)

The clip plays at 3 times the real speed.

## How to Run

1. In TIA Portal V16, use **Project -> Retrieve** and select the `.zap16` archive in `tia/`.
2. Compile the PLC program (hardware configuration and software).
3. Start **S7-PLCSIM Advanced**, set its instance to use the **Siemens PLCSIM Virtual Ethernet Adapter**, and download the program to the simulated S7-1500. Plain PLCSIM will not work here — the Factory I/O driver needs a real Ethernet endpoint to connect to.
4. In Factory I/O, open the built-in scene **Level Control** from the scene library.
5. Open **File -> Drivers**, select the **Siemens S7-1200/1500** driver and set the model to **S7-1500**.
6. In the driver configuration set the offset of **Bool Inputs** to **50**. Map `FACTORY I/O (Running)` to the address of `FIO_Running`.
7. Press **Connect**, compare the points with the I/O map, then press **Run** in Factory I/O and put the PLC in RUN.

## Status

Done. Test list: [TESTS.md](TESTS.md). Notes: [PROCESS.md](PROCESS.md).
