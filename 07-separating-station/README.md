# Separating Station

## Objective

Send blue parts to lane 1 and green parts to lane 2.

Lesson: Step sequence with a vision sensor and two pushers.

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
| Sensor 1 | `%I50.0` | Input | Capacitive sensor of lane 1. TRUE when a part is at the belt joint. |
| Pusher 1 front | `%I50.1` | Input | Pusher limit. TRUE when the pusher is there. |
| Pusher 1 back | `%I50.2` | Input | Pusher limit. TRUE when the pusher is there. |
| At pusher 1 exit | `%I50.3` | Input | Diffuse sensor. TRUE when item detected. |
| Sensor 2 | `%I50.4` | Input | Capacitive sensor of lane 2. TRUE when a part is at the belt joint. |
| Pusher 2 front | `%I50.5` | Input | Pusher limit. TRUE when the pusher is there. |
| Pusher 2 back | `%I50.6` | Input | Pusher limit. TRUE when the pusher is there. |
| At pusher 2 exit | `%I50.7` | Input | Diffuse sensor. TRUE when item detected. |
| Start | `%I51.0` | Input | Push button, NO. TRUE while pressed. |
| Reset | `%I51.1` | Input | Push button, NO. TRUE while pressed. |
| Stop | `%I51.2` | Input | Push button, NC. TRUE when not pressed, FALSE when pressed. |
| Emergency stop | `%I51.3` | Input | Emergency stop, NC. TRUE when not pressed, FALSE when pressed. |
| FIO_Running | `%I51.4` | Input | Factory I/O status. TRUE while the simulation runs. |
| Entry conveyor 1 | `%Q0.0` | Output | Conveyor motor. TRUE runs the conveyor. |
| Pusher 1 | `%Q0.1` | Output | Pusher. TRUE moves it to the front. |
| Conveyor 1 | `%Q0.2` | Output | Conveyor motor. TRUE runs the conveyor. |
| Entry conveyor 2 | `%Q0.3` | Output | Conveyor motor. TRUE runs the conveyor. |
| Pusher 2 | `%Q0.4` | Output | Pusher. TRUE moves it to the front. |
| Conveyor 2 | `%Q0.5` | Output | Conveyor motor. TRUE runs the conveyor. |
| Start light | `%Q0.6` | Output | Button light. TRUE switches it on. |
| Reset light | `%Q0.7` | Output | Button light. TRUE switches it on. |
| Stop light | `%Q1.0` | Output | Button light. TRUE switches it on. |
| Vision sensor 1 | `%ID100` | Input (DInt) | Vision sensor of lane 1. 0 = nothing, 1 = blue raw material, 4 = green raw material. |
| Vision sensor 2 | `%ID104` | Input (DInt) | Vision sensor of lane 2. 0 = nothing, 1 = blue raw material, 4 = green raw material. |
| Counter 1 | `%QD100` | Output (DInt) | Digital display. Parts on lane 1. |
| Counter 2 | `%QD104` | Output (DInt) | Digital display. Parts on lane 2. |

Full tag table: [`src/PLC_Tags.xlsx`](src/PLC_Tags.xlsx).

## Sequence

| Step | Name | What happens | Next |
|---|---|---|---|
| 0 | Wait for Start | Scene is running. | Go to step 10. |
| 10 | Pushers back | Both pushers are off. | Go to step 15 when both back limits are on. |
| 15 | Clear the lanes | Conveyors 1 and 2 run for 4 s. | Then go to step 20. |
| 20 | Wait for a part | A part is under a vision sensor (not 0). | Go to step 110 for lane 1 or 210 for lane 2. |
| 110 | Read colour lane 1 | The part rests for 0.3 s under the vision sensor. | Blue (1) goes to step 120, green (4) goes to step 130. |
| 120 | Straight on lane 1 | Entry conveyor and lane conveyor run. | Go to step 125 when the part is at the sensor after the pusher. |
| 125 | Part leaves lane 1 | The sensor after the pusher is clear again. | Count the part of lane 1 and go to step 20. |
| 130 | Move to pusher 1 | The part moves from the vision sensor to the pusher. The time starts at the belt joint. | Go to step 140 after the travel time. |
| 140 | Push to lane 2 | Pusher 1 moves out. Both lanes stand still. | Go to step 150 at the front limit. |
| 150 | Pusher 1 back | Pusher 1 moves back. | Go to step 160 at the back limit. |
| 160 | Move away on lane 2 | Conveyor 2 runs. | Go to step 165 when the part is at the sensor after the pusher. |
| 165 | Pushed part leaves lane 2 | The sensor after the pusher is clear again. | Count the part of lane 2 and go to step 20. |
| 210 | Read colour lane 2 | The part rests for 0.3 s under the vision sensor. | Green (4) goes to step 220, blue (1) goes to step 230. |
| 220 | Straight on lane 2 | Entry conveyor and lane conveyor run. | Go to step 225 when the part is at the sensor after the pusher. |
| 225 | Part leaves lane 2 | The sensor after the pusher is clear again. | Count the part of lane 2 and go to step 20. |
| 230 | Move to pusher 2 | The part moves from the vision sensor to the pusher. The time starts at the belt joint. | Go to step 240 after the travel time. |
| 240 | Push to lane 1 | Pusher 2 moves out. Both lanes stand still. | Go to step 250 at the front limit. |
| 250 | Pusher 2 back | Pusher 2 moves back. | Go to step 260 at the back limit. |
| 260 | Move away on lane 1 | Conveyor 1 runs. | Go to step 265 when the part is at the sensor after the pusher. |
| 265 | Pushed part leaves lane 1 | The sensor after the pusher is clear again. | Count the part of lane 1 and go to step 20. |

## Interlocks

- One sequence controls both pushers, so they never move out together.
- Both lanes stand still while a pusher is out.
- The next part waits under the vision sensor, before the belt joint.

## Faults

| Code | Cause | What to do |
|---|---|---|
| 10, 110, 120, 125, 130, 140, 150, 160, 165, 210, 220, 225, 230, 240, 250, 260, 265 | The movement of this step did not finish in 10 s | Free the part, press Reset, then Start |

## Stop, restart and reset

- Stop, E-stop, the selector in Manual, a fault or a stopped simulation end the run. A new Start press is always needed.
- Machine parts hold their position during a stop. Nothing falls and nothing moves by itself.
- Reset works only while the scene is stopped. It clears the fault and the sequence, but it never moves a machine part.
- After a reset the scene first looks for parts that are still inside and clears them.

## Settings

These values are in `DB_SeparatingStation`. They can be changed online.

| Name | Start value | Meaning |
|---|---|---|
| `T_StepLimit` | T#10S | Longest time for a movement |
| `T_ToPusher` | T#100MS | Travel time from the belt joint to the pusher. Tune here. |

## Logic

`Main` [OB1] calls `FB_SeparatingStation` with the instance `DB_SeparatingStation`. All tags are connected at this call.

Block exports: [`src/`](src/).

```
Network 1: Start and stop
// Start button pressed. Stop and E-stop are NC and healthy, no fault.
// Set the run memory. Any stop condition resets it.
// The reset is after the set, so stop always wins. A new Start press is needed after every stop.

----- [ R_TRIG "R_Start", CLK = "Start" ]
["Stop"] ----- ["EmergencyStop"] ----- ["FIORunning"] ----- ( "tOK" )
["R_Start.Q"] ----- ["tOK"] ----- [/"sFault"] ----- ( S "sRun" )
( [/"tOK"]  OR  ["sFault"] ) ----- ( R "sRun" )

Network 2: Reset request
// Reset button pressed while stopped, or the simulation is off.
// Make one reset signal for the whole block.
// Reset never starts a motion. It clears the memories at the end of the block.

( ["Reset"] ----- [/"sRun"]  OR  [/"FIORunning"] ) ----- ( "tReset" )

Network 3: Time in the step
// The scene runs and the step did not change.
// Measure how long the step is active.
// A step change or a stop restarts the time, so every wait gets its full time.

["sRun"] ----- ["sStep" == "sLastStep"] ----- [ TON "T_Step", PT = "T_StepLimit" ]
----- [ MOVE "sStep" -> "sLastStep" ]

Network 4: Copy the step
// Every cycle, before the step networks.
// Copy sStep to tStep. The step networks read only the copy.
// Only one step change is possible in one cycle.

----- [ MOVE "sStep" -> "tStep" ]
( ["tStep" == 10]  OR  ["tStep" == 110]  OR  ["tStep" == 120]  OR  ["tStep" == 125]  OR  ["tStep" == 130]  OR  ["tStep" == 140]  OR  ["tStep" == 150]  OR  ["tStep" == 160]  OR  ["tStep" == 165]  OR  ["tStep" == 210]  OR  ["tStep" == 220]  OR  ["tStep" == 225]  OR  ["tStep" == 230]  OR  ["tStep" == 240]  OR  ["tStep" == 250]  OR  ["tStep" == 260]  OR  ["tStep" == 265] ) ----- ( "tWatch" )

Network 5: Step 0: Wait for Start
// Scene is running.
// Go to step 10.
// After a reset or a PLC start the sequence begins here.

["tStep" == 0] ----- ["sRun"] ----- [ MOVE 10 -> "sStep" ]

Network 6: Step 10: Pushers back
// Both pushers are off.
// Go to step 15 when both back limits are on.
// The lanes are free only when both pushers are back.

["tStep" == 10] ----- ["sRun"] ----- ( R "sPush1" )
["tStep" == 10] ----- ["sRun"] ----- ( R "sPush2" )
["tStep" == 10] ----- ["sRun"] ----- ["Pusher1Back"] ----- ["Pusher2Back"] ----- [ MOVE 15 -> "sStep" ]

Network 7: Step 15: Clear the lanes
// Conveyors 1 and 2 run for 4 s.
// Then go to step 20.
// Parts that were left in the lanes after a stop leave first.

["tStep" == 15] ----- ["sRun"] ----- ["T_Step.ET" >= T#4S] ----- [ MOVE 20 -> "sStep" ]

Network 8: Step 20: Wait for a part
// A part is under a vision sensor (not 0).
// Go to step 110 for lane 1 or 210 for lane 2.
// When both lanes have a part, they take turns. Only one lane is chosen in a cycle.

["tStep" == 20] ----- ["sRun"] ----- ["VisionSensor1" > 0] ----- ( ["VisionSensor2" == 0]  OR  [/"sLast1"] ) ----- [ MOVE 110 -> "sStep" ]
["tStep" == 20] ----- ["sRun"] ----- ["VisionSensor1" > 0] ----- ( ["VisionSensor2" == 0]  OR  [/"sLast1"] ) ----- ( S "sLast1" )
["tStep" == 20] ----- ["sRun"] ----- ["VisionSensor1" > 0] ----- ( ["VisionSensor2" == 0]  OR  [/"sLast1"] ) ----- ( R "sGone" )
["tStep" == 20] ----- ["sRun"] ----- ["VisionSensor1" > 0] ----- ( ["VisionSensor2" == 0]  OR  [/"sLast1"] ) ----- ( R "sSeen" )
["tStep" == 20] ----- ["sRun"] ----- ["sStep" == 20] ----- ["VisionSensor2" > 0] ----- ( ["VisionSensor1" == 0]  OR  ["sLast1"] ) ----- [ MOVE 210 -> "sStep" ]
["tStep" == 20] ----- ["sRun"] ----- ["sStep" == 20] ----- ["VisionSensor2" > 0] ----- ( ["VisionSensor1" == 0]  OR  ["sLast1"] ) ----- ( R "sLast1" )
["tStep" == 20] ----- ["sRun"] ----- ["sStep" == 20] ----- ["VisionSensor2" > 0] ----- ( ["VisionSensor1" == 0]  OR  ["sLast1"] ) ----- ( R "sGone" )
["tStep" == 20] ----- ["sRun"] ----- ["sStep" == 20] ----- ["VisionSensor2" > 0] ----- ( ["VisionSensor1" == 0]  OR  ["sLast1"] ) ----- ( R "sSeen" )

Network 9: Step 110: Read colour lane 1
// The part rests for 0.3 s under the vision sensor.
// Blue (1) goes to step 120, green (4) goes to step 130.
// No valid colour in time gives a fault.

["tStep" == 110] ----- ["sRun"] ----- ["T_Step.ET" >= T#300MS] ----- ["VisionSensor1" == 1] ----- [ MOVE 120 -> "sStep" ]
["tStep" == 110] ----- ["sRun"] ----- ["T_Step.ET" >= T#300MS] ----- ["VisionSensor1" == 4] ----- [ MOVE 130 -> "sStep" ]

Network 10: Step 120: Straight on lane 1
// Entry conveyor and lane conveyor run.
// Go to step 125 when the part is at the sensor after the pusher.
// The colour is right, the part stays on its lane.

["tStep" == 120] ----- ["sRun"] ----- ["AtPusher1Exit"] ----- [ MOVE 125 -> "sStep" ]

Network 11: Step 125: Part leaves lane 1
// The sensor after the pusher is clear again.
// Count the part of lane 1 and go to step 20.
// The pusher area is empty for the next part.

["tStep" == 125] ----- ["sRun"] ----- [/"AtPusher1Exit"] ----- [ MOVE 20 -> "sStep" ]
["tStep" == 125] ----- ["sRun"] ----- [/"AtPusher1Exit"] ----- [ "Counter1" + 1 ]

Network 12: Step 130: Move to pusher 1
// The part moves from the vision sensor to the pusher. The time starts at the belt joint.
// Go to step 140 after the travel time.
// There is no sensor at the pusher, so the time decides.

["tStep" == 130] ----- ["sRun"] ----- ["T_Pos.Q"] ----- [ MOVE 140 -> "sStep" ]

Network 13: Step 140: Push to lane 2
// Pusher 1 moves out. Both lanes stand still.
// Go to step 150 at the front limit.
// The part changes the lane.

["tStep" == 140] ----- ["sRun"] ----- ( S "sPush1" )
["tStep" == 140] ----- ["sRun"] ----- ["Pusher1Front"] ----- [ MOVE 150 -> "sStep" ]

Network 14: Step 150: Pusher 1 back
// Pusher 1 moves back.
// Go to step 160 at the back limit.
// The lanes start only when the pusher is back.

["tStep" == 150] ----- ["sRun"] ----- ( R "sPush1" )
["tStep" == 150] ----- ["sRun"] ----- ["Pusher1Back"] ----- [ MOVE 160 -> "sStep" ]

Network 15: Step 160: Move away on lane 2
// Conveyor 2 runs.
// Go to step 165 when the part is at the sensor after the pusher.
// The part is now on its right lane.

["tStep" == 160] ----- ["sRun"] ----- ["AtPusher2Exit"] ----- [ MOVE 165 -> "sStep" ]

Network 16: Step 165: Pushed part leaves lane 2
// The sensor after the pusher is clear again.
// Count the part of lane 2 and go to step 20.
// The pusher area is empty for the next part.

["tStep" == 165] ----- ["sRun"] ----- [/"AtPusher2Exit"] ----- [ MOVE 20 -> "sStep" ]
["tStep" == 165] ----- ["sRun"] ----- [/"AtPusher2Exit"] ----- [ "Counter2" + 1 ]

Network 17: Step 210: Read colour lane 2
// The part rests for 0.3 s under the vision sensor.
// Green (4) goes to step 220, blue (1) goes to step 230.
// No valid colour in time gives a fault.

["tStep" == 210] ----- ["sRun"] ----- ["T_Step.ET" >= T#300MS] ----- ["VisionSensor2" == 4] ----- [ MOVE 220 -> "sStep" ]
["tStep" == 210] ----- ["sRun"] ----- ["T_Step.ET" >= T#300MS] ----- ["VisionSensor2" == 1] ----- [ MOVE 230 -> "sStep" ]

Network 18: Step 220: Straight on lane 2
// Entry conveyor and lane conveyor run.
// Go to step 225 when the part is at the sensor after the pusher.
// The colour is right, the part stays on its lane.

["tStep" == 220] ----- ["sRun"] ----- ["AtPusher2Exit"] ----- [ MOVE 225 -> "sStep" ]

Network 19: Step 225: Part leaves lane 2
// The sensor after the pusher is clear again.
// Count the part of lane 2 and go to step 20.
// The pusher area is empty for the next part.

["tStep" == 225] ----- ["sRun"] ----- [/"AtPusher2Exit"] ----- [ MOVE 20 -> "sStep" ]
["tStep" == 225] ----- ["sRun"] ----- [/"AtPusher2Exit"] ----- [ "Counter2" + 1 ]

Network 20: Step 230: Move to pusher 2
// The part moves from the vision sensor to the pusher. The time starts at the belt joint.
// Go to step 240 after the travel time.
// There is no sensor at the pusher, so the time decides.

["tStep" == 230] ----- ["sRun"] ----- ["T_Pos.Q"] ----- [ MOVE 240 -> "sStep" ]

Network 21: Step 240: Push to lane 1
// Pusher 2 moves out. Both lanes stand still.
// Go to step 250 at the front limit.
// The part changes the lane.

["tStep" == 240] ----- ["sRun"] ----- ( S "sPush2" )
["tStep" == 240] ----- ["sRun"] ----- ["Pusher2Front"] ----- [ MOVE 250 -> "sStep" ]

Network 22: Step 250: Pusher 2 back
// Pusher 2 moves back.
// Go to step 260 at the back limit.
// The lanes start only when the pusher is back.

["tStep" == 250] ----- ["sRun"] ----- ( R "sPush2" )
["tStep" == 250] ----- ["sRun"] ----- ["Pusher2Back"] ----- [ MOVE 260 -> "sStep" ]

Network 23: Step 260: Move away on lane 1
// Conveyor 1 runs.
// Go to step 265 when the part is at the sensor after the pusher.
// The part is now on its right lane.

["tStep" == 260] ----- ["sRun"] ----- ["AtPusher1Exit"] ----- [ MOVE 265 -> "sStep" ]

Network 24: Step 265: Pushed part leaves lane 1
// The sensor after the pusher is clear again.
// Count the part of lane 1 and go to step 20.
// The pusher area is empty for the next part.

["tStep" == 265] ----- ["sRun"] ----- [/"AtPusher1Exit"] ----- [ MOVE 20 -> "sStep" ]
["tStep" == 265] ----- ["sRun"] ----- [/"AtPusher1Exit"] ----- [ "Counter1" + 1 ]

Network 25: Part is over the joint
// The part is sent away. Its front, then its end, passes the capacitive sensor at the belt joint.
// Remember both. Start the travel time to the pusher.
// The entry conveyor then brings the next part only up to the vision sensor.

( ["sStep" == 120]  OR  ["sStep" == 130] ) ----- ["Sensor1"] ----- ( S "sSeen" )
( ["sStep" == 220]  OR  ["sStep" == 230] ) ----- ["Sensor2"] ----- ( S "sSeen" )
( ["sStep" == 120]  OR  ["sStep" == 125]  OR  ["sStep" == 130] ) ----- ["sSeen"] ----- [/"Sensor1"] ----- ( S "sGone" )
( ["sStep" == 220]  OR  ["sStep" == 225]  OR  ["sStep" == 230] ) ----- ["sSeen"] ----- [/"Sensor2"] ----- ( S "sGone" )
["sRun"] ----- ( ["sStep" == 130]  OR  ["sStep" == 230] ) ----- ["sGone"] ----- [ TON "T_Pos", PT = "T_ToPusher" ]

Network 26: Set the fault
// A movement did not finish in time.
// Set the fault memory. The code is the number of the step that waited.
// The scene stops. The code shows where to look.

["tWatch"] ----- ["T_Step.Q"] ----- [/"sFault"] ----- ( S "sFault" )
["tWatch"] ----- ["T_Step.Q"] ----- [/"sFault"] ----- [ MOVE "sStep" -> "sFaultCode" ]

Network 27: Reset the memories
// Reset signal is on.
// Go back to the start condition and clear the fault.
// This network is after the set networks, so reset wins.

["tReset"] ----- [ MOVE 0 -> "sStep" ]
["tReset"] ----- ( R "sFault" )
["tReset"] ----- [ MOVE 0 -> "sFaultCode" ]
["tReset"] ----- ( R "sGone" )
["tReset"] ----- ( R "sSeen" )
["tReset"] ----- ( R "sLast1" )
["tReset"] ----- [ MOVE 0 -> "Counter1" ]
["tReset"] ----- [ MOVE 0 -> "Counter2" ]

Network 28: Clear without simulation
// The simulation is paused or stopped.
// Reset the memories of the moving parts.
// The Reset button does not clear them, so Reset never moves a machine part.

[/"FIORunning"] ----- ( R "sPush1" )
[/"FIORunning"] ----- ( R "sPush2" )

Network 29: Entry conveyors
// No part is under the vision sensor, or the part is sent away.
// Run the entry conveyor of the lane.
// The next part waits under the vision sensor, before the belt joint.

["sRun"] ----- ( ["VisionSensor1" == 0]  OR  ["sStep" == 15] ----- ["Sensor1"]  OR  ( ["sStep" == 120]  OR  ["sStep" == 125]  OR  ["sStep" == 130] ) ----- [/"sGone"] ) ----- ( "EntryConveyor1" )
["sRun"] ----- ( ["VisionSensor2" == 0]  OR  ["sStep" == 15] ----- ["Sensor2"]  OR  ( ["sStep" == 220]  OR  ["sStep" == 225]  OR  ["sStep" == 230] ) ----- [/"sGone"] ) ----- ( "EntryConveyor2" )

Network 30: Lane conveyors
// Steps that move a part on the lane.
// Run the lane conveyor.
// Both lanes stand still while a pusher is out.

["sRun"] ----- ( ["sStep" == 15]  OR  ["sStep" == 120]  OR  ["sStep" == 125]  OR  ["sStep" == 130]  OR  ["sStep" == 260]  OR  ["sStep" == 265] ) ----- ( "Conveyor1" )
["sRun"] ----- ( ["sStep" == 15]  OR  ["sStep" == 220]  OR  ["sStep" == 225]  OR  ["sStep" == 230]  OR  ["sStep" == 160]  OR  ["sStep" == 165] ) ----- ( "Conveyor2" )

Network 31: Pushers
// Push memory of steps 140 and 240.
// Move the pusher out. It goes back in the next step.
// One sequence controls both pushers, so they never move out together.

["sPush1"] ----- ( "Pusher1" )
["sPush2"] ----- ( "Pusher2" )

Network 32: Button lights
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
4. In Factory I/O, open the built-in scene **Separating Station** from the scene library.
5. Open **File -> Drivers**, select the **Siemens S7-1200/1500** driver and set the model to **S7-1500**.
6. In the driver configuration set the offset of **Bool Inputs** to **50**. Map `FACTORY I/O (Running)` to the address of `FIO_Running`.
7. Press **Connect**, compare the points with the I/O map, then press **Run** in Factory I/O and put the PLC in RUN.

## Status

Done. Test list: [TESTS.md](TESTS.md). Notes: [PROCESS.md](PROCESS.md).
