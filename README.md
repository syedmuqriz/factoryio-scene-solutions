<p align="center">
  <img src="assets/hero.jpg" alt="Factory I/O Scene Solutions: 21 factory scenes, solved in ladder logic" width="100%" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/scenes-21%20of%2021-2ea44f" alt="scenes 21 of 21" />
  <img src="https://img.shields.io/badge/live%20tests-133%20passed-2ea44f" alt="live tests 133 passed" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="license MIT" /></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/TIA%20Portal-V16-009999?logo=siemens&logoColor=white" alt="TIA Portal V16" />
  <img src="https://img.shields.io/badge/SIMATIC-S7--1500-009999" alt="SIMATIC S7--1500" />
  <img src="https://img.shields.io/badge/language-LAD-f2b632" alt="language LAD" />
  <img src="https://img.shields.io/badge/S7--PLCSIM-Advanced-444444" alt="S7--PLCSIM Advanced" />
  <img src="https://img.shields.io/badge/Factory%20I%2FO-2.5.10-444444" alt="Factory I/O 2.5.10" />
</p>

<div align="center">

<table aria-label="Main links">
<tr>
<td width="33%" align="center">
  <a href="#quick-start"><strong>Quick start</strong></a><br />
  Open the project and run a scene
</td>
<td width="33%" align="center">
  <a href="#scene-gallery"><strong>Scene gallery</strong></a><br />
  All 21 scenes with pictures
</td>
<td width="33%" align="center">
  <a href="#how-the-programs-are-built"><strong>Program design</strong></a><br />
  Steps, faults, stop and restart
</td>
</tr>
</table>

</div>

# Factory I/O Scene Solutions

PLC programs for the 21 built-in scenes of Factory I/O, written in ladder logic (LAD) in TIA Portal V16 for an S7-1500. The scenes start with one conveyor and end with an automated warehouse.

```text
design -> build -> compile -> test -> record
```

A scene that only works on a good day is not finished. So the tests from scene 03 also cover, where the scene allows it, a stop in the middle of a movement, a restart with a part still inside, and a blocked or stuck sensor.

| Included | Count | What you get |
|---|---:|---|
| Scenes | 21 | One folder and one TIA project for each scene |
| Ladder networks | 469 | A title on every network of scenes 03 to 21, and a comment that says why it is there |
| Live tests | 133 | Tested in the running Factory I/O scene, with the result in `TESTS.md` |
| Demo clips | 21 | A GIF of the running scene in every README |

<p align="center">
  <img src="21-automated-warehouse/docs/demo.gif" alt="Scene 21: a stacker crane stores pallets in a rack and takes them out again" width="100%" />
  <br />Scene 21, Automated Warehouse, at 2 times the real speed.
</p>

## Quick Start

> [!IMPORTANT]
> Plain S7-PLCSIM does not work here. The Factory I/O driver connects over Ethernet, and only **S7-PLCSIM Advanced** gives it an address to connect to.

You need TIA Portal V16, S7-PLCSIM Advanced, Factory I/O and [Git LFS](https://git-lfs.com). The TIA archives and GIFs are stored with Git LFS.

```bash
git lfs install
git clone https://github.com/syedmuqriz/factoryio-scene-solutions.git
```

1. In TIA Portal, use **Project -> Retrieve** and open the `.zap16` file from the `tia/` folder of a scene.
2. Start an S7-1500 in PLCSIM Advanced on the **Siemens PLCSIM Virtual Ethernet Adapter**.
3. Compile and download the program.
4. Open the same scene in Factory I/O and select the driver **Siemens S7-1200/1500**.
5. Connect, compare the points with the I/O map in the scene README, and press **Run**.

Each scene README has the exact driver settings.

## Scene Gallery

<table aria-label="Scene gallery" width="100%">
<tr>
<td width="33%" align="center">
<a href="01-from-a-to-b/">
<img src="assets/scenes/01.jpg" width="270" alt="From A to B" /><br />
<strong>01 From A to B</strong>
</a>
<br />One sensor, one conveyor
</td>
<td width="33%" align="center">
<a href="02-from-a-to-b-set-reset/">
<img src="assets/scenes/02.jpg" width="270" alt="From A to B (Set and Reset)" /><br />
<strong>02 From A to B (Set and Reset)</strong>
</a>
<br />Set and reset
</td>
<td width="33%" align="center">
<a href="03-filling-tank-timers/">
<img src="assets/scenes/03.jpg" width="270" alt="Filling Tank (Timers)" /><br />
<strong>03 Filling Tank (Timers)</strong>
</a>
<br />Timers (TON)
</td>
</tr>
<tr>
<td width="33%" align="center">
<a href="04-queue-of-items-counters/">
<img src="assets/scenes/04.jpg" width="270" alt="Queue of Items (Counters)" /><br />
<strong>04 Queue of Items (Counters)</strong>
</a>
<br />Counter (CTUD)
</td>
<td width="33%" align="center">
<a href="05-buffer-station/">
<img src="assets/scenes/05.jpg" width="270" alt="Buffer Station" /><br />
<strong>05 Buffer Station</strong>
</a>
<br />Analog speed from a potentiometer
</td>
<td width="33%" align="center">
<a href="06-converge-station/">
<img src="assets/scenes/06.jpg" width="270" alt="Converge Station" /><br />
<strong>06 Converge Station</strong>
</a>
<br />Priority of two lanes
</td>
</tr>
<tr>
<td width="33%" align="center">
<a href="07-separating-station/">
<img src="assets/scenes/07.jpg" width="270" alt="Separating Station" /><br />
<strong>07 Separating Station</strong>
</a>
<br />Step sequence with a vision sensor
</td>
<td width="33%" align="center">
<a href="08-sorting-by-height-basic/">
<img src="assets/scenes/08.jpg" width="270" alt="Sorting by Height (Basic)" /><br />
<strong>08 Sorting by Height (Basic)</strong>
</a>
<br />Remember a measured height
</td>
<td width="33%" align="center">
<a href="09-sorting-by-weight/">
<img src="assets/scenes/09.jpg" width="270" alt="Sorting by Weight" /><br />
<strong>09 Sorting by Weight</strong>
</a>
<br />Analog scaling and compare
</td>
</tr>
<tr>
<td width="33%" align="center">
<a href="10-pick-and-place-basic/">
<img src="assets/scenes/10.jpg" width="270" alt="Pick & Place (Basic)" /><br />
<strong>10 Pick & Place (Basic)</strong>
</a>
<br />Two-axis arm
</td>
<td width="33%" align="center">
<a href="11-elevator-basic/">
<img src="assets/scenes/11.jpg" width="270" alt="Elevator (Basic)" /><br />
<strong>11 Elevator (Basic)</strong>
</a>
<br />Two sequences at the same time
</td>
<td width="33%" align="center">
<a href="12-assembler/">
<img src="assets/scenes/12.jpg" width="270" alt="Assembler" /><br />
<strong>12 Assembler</strong>
</a>
<br />Clamps and a two-axis arm
</td>
</tr>
<tr>
<td width="33%" align="center">
<a href="13-sorting-station/">
<img src="assets/scenes/13.jpg" width="270" alt="Sorting Station" /><br />
<strong>13 Sorting Station</strong>
</a>
<br />Number from a vision sensor
</td>
<td width="33%" align="center">
<a href="14-sorting-by-height-advanced/">
<img src="assets/scenes/14.jpg" width="270" alt="Sorting by Height (Advanced)" /><br />
<strong>14 Sorting by Height (Advanced)</strong>
</a>
<br />Turntable
</td>
<td width="33%" align="center">
<a href="15-elevator-advanced/">
<img src="assets/scenes/15.jpg" width="270" alt="Elevator (Advanced)" /><br />
<strong>15 Elevator (Advanced)</strong>
</a>
<br />Elevator with several stops
</td>
</tr>
<tr>
<td width="33%" align="center">
<a href="16-pick-and-place-xyz/">
<img src="assets/scenes/16.jpg" width="270" alt="Pick & Place XYZ" /><br />
<strong>16 Pick & Place XYZ</strong>
</a>
<br />Analog X, Y and Z positions
</td>
<td width="33%" align="center">
<a href="17-assembler-analog/">
<img src="assets/scenes/17.jpg" width="270" alt="Assembler (Analog)" /><br />
<strong>17 Assembler (Analog)</strong>
</a>
<br />Analog axes and stop blades
</td>
<td width="33%" align="center">
<a href="18-level-control-pid/">
<img src="assets/scenes/18.jpg" width="270" alt="Level Control" /><br />
<strong>18 Level Control</strong>
</a>
<br />PID control (PID_Compact)
</td>
</tr>
<tr>
<td width="33%" align="center">
<a href="19-palletizer/">
<img src="assets/scenes/19.jpg" width="270" alt="Palletizer" /><br />
<strong>19 Palletizer</strong>
</a>
<br />Rows, layers and an elevator
</td>
<td width="33%" align="center">
<a href="20-production-line/">
<img src="assets/scenes/20.jpg" width="270" alt="Production Line" /><br />
<strong>20 Production Line</strong>
</a>
<br />Two machines, one conveyor
</td>
<td width="33%" align="center">
<a href="21-automated-warehouse/">
<img src="assets/scenes/21.jpg" width="270" alt="Automated Warehouse" /><br />
<strong>21 Automated Warehouse</strong>
</a>
<br />Stacker crane with cell numbers
</td>
</tr>
</table>

<details>
<summary><strong>Table with difficulty and tests</strong></summary>

| No | Scene | Difficulty | Live tests | Link |
|---|---|---|---|---|
| 01 | 1 - From A to B | Beginner | No test list | [01-from-a-to-b](01-from-a-to-b/) |
| 02 | 2 - From A to B (Set and Reset) | Beginner | No test list | [02-from-a-to-b-set-reset](02-from-a-to-b-set-reset/) |
| 03 | 3 - Filling Tank (Timers) | Beginner | 7 passed | [03-filling-tank-timers](03-filling-tank-timers/) |
| 04 | 4 - Queue of Items (Counters) | Beginner | 7 passed | [04-queue-of-items-counters](04-queue-of-items-counters/) |
| 05 | Buffer Station | Intermediate | 7 passed | [05-buffer-station](05-buffer-station/) |
| 06 | Converge Station | Intermediate | 7 passed | [06-converge-station](06-converge-station/) |
| 07 | Separating Station | Intermediate | 7 passed | [07-separating-station](07-separating-station/) |
| 08 | Sorting by Height (Basic) | Intermediate | 7 passed | [08-sorting-by-height-basic](08-sorting-by-height-basic/) |
| 09 | Sorting by Weight | Intermediate | 7 passed | [09-sorting-by-weight](09-sorting-by-weight/) |
| 10 | Pick & Place (Basic) | Intermediate | 7 passed | [10-pick-and-place-basic](10-pick-and-place-basic/) |
| 11 | Elevator (Basic) | Intermediate | 7 passed | [11-elevator-basic](11-elevator-basic/) |
| 12 | Assembler | Intermediate | 7 passed | [12-assembler](12-assembler/) |
| 13 | Sorting Station | Advanced | 7 passed | [13-sorting-station](13-sorting-station/) |
| 14 | Sorting by Height (Advanced) | Advanced | 7 passed | [14-sorting-by-height-advanced](14-sorting-by-height-advanced/) |
| 15 | Elevator (Advanced) | Advanced | 7 passed | [15-elevator-advanced](15-elevator-advanced/) |
| 16 | Pick & Place XYZ | Advanced | 7 passed | [16-pick-and-place-xyz](16-pick-and-place-xyz/) |
| 17 | Assembler (Analog) | Advanced | 7 passed | [17-assembler-analog](17-assembler-analog/) |
| 18 | Level Control | Advanced | 7 passed | [18-level-control-pid](18-level-control-pid/) |
| 19 | Palletizer | Advanced | 7 passed | [19-palletizer](19-palletizer/) |
| 20 | Production Line | Advanced | 6 passed | [20-production-line](20-production-line/) |
| 21 | Automated Warehouse | Advanced | 8 passed | [21-automated-warehouse](21-automated-warehouse/) |

The difficulty levels were set by hand. They do not come from Factory I/O.

</details>

## Where to Start

| You want to learn | Open |
|---|---|
| The first contact and coil | [01](01-from-a-to-b/), then [02](02-from-a-to-b-set-reset/) |
| Timers and counters | [03](03-filling-tank-timers/) and [04](04-queue-of-items-counters/) |
| Analog values | [05](05-buffer-station/), [09](09-sorting-by-weight/) and [16](16-pick-and-place-xyz/) |
| A step sequence | [07](07-separating-station/), then [10](10-pick-and-place-basic/) |
| Two sequences at the same time | [11](11-elevator-basic/) and [20](20-production-line/) |
| PID control | [18](18-level-control-pid/) |
| A large sequence | [19](19-palletizer/) and [21](21-automated-warehouse/) |

## How the Programs Are Built

Scenes 01 to 04 are small and have all logic in OB1. From scene 05 the logic is in one function block with its own data block. Scene 18 also uses a cyclic interrupt (OB30) for the PID.

- **One step at a time.** Longer sequences use step numbers with gaps of 10, so a new step fits in between.
- **One writer for each output.** An output has one place in the program where it is written.
- **A stop needs a new Start.** Releasing the E-stop does not start anything.
- **Reset never moves the machine.** It clears the fault and the sequence.
- **Faults have a number.** From scene 05 the README lists the cause and what to do.

<details>
<summary><strong>Example: the ladder of scene 02</strong></summary>

Ladder is written as text, so it can be read and compared on GitHub.

```text
[/"Retroreflective Sensor A"] ----- ["FIO_Running"] ----- ( S "Conveyor" )
[/"Retroreflective Sensor B"] ----- ( R "Conveyor" )
[/"FIO_Running"] ----- ( R "Conveyor" )
```

The reset networks come last, so reset wins when both are active.

</details>

## What's Inside

```text
NN-scene-name/
|-- README.md      # objective, I/O map, logic, faults, how to run it
|-- TESTS.md       # test list with results (scenes 03 to 21)
|-- PROCESS.md     # choices, problems and changes (scenes 03 to 21)
|-- src/           # tag table and block exports
|-- tia/           # TIA Portal V16 project archive (.zap16)
|-- docs/          # demo.gif
```

The `.factoryio` scene files are not included. They belong to Real Games and are installed with Factory I/O. Open them from the scene library in the program.

## Known Gaps

- Scene 08: one pallet jam in the first run has no known cause. It did not come back in the later tests. See its [`TESTS.md`](08-sorting-by-height-basic/TESTS.md).
- Scene 02: the comments of the tags `Conveyor` and `FIO_Running` are swapped in the tag table.
- Scene 18: fault 30 (error of the PID block) could not be made by a test.
- Everything was tested in simulation, not on a real machine.

## License

MIT, see [LICENSE](LICENSE). Factory I/O is a product of Real Games. TIA Portal, SIMATIC and PLCSIM are products of Siemens. This is an independent project and not connected to these companies.
