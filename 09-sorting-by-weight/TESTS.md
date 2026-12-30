# Tests: Sorting by Weight

Done on 2026-12-30 in Factory I/O 2.5.10 with S7-PLCSIM Advanced. Buttons, and sensors that had to be stuck, were set by a script through the Factory I/O web API, not by hand.

| No | Action | Expected | Result |
|---|---|---|---|
| 1 | Press Start and watch a light item. | It stops on the scale, the display shows the weight, it goes left. | PASS. 3 kg items went left. |
| 2 | Watch a medium item. | It goes forward. | PASS. 5 kg items went forward. |
| 3 | Watch a heavy item. | It goes right. | PASS. 10 and 15 kg items went right. |
| 4 | Press Stop in the middle of a movement, wait 3 s, press Start. | Everything stops at once and holds its position. After Start the cycle goes on and no part is lost. | PASS. Stopped with an item on the way to the sorter. |
| 5 | Press E-stop, release it, wait 3 s. | The scene stops. Releasing the E-stop does not start anything. Start is needed. | PASS. Also tested with the selector away from Auto. |
| 6 | Hold an item in the sorter for more than 15 s. | Fault 20. Reset and Start continue. | PASS. The three sensors after the sorter were held off by the script, fault 20. |
| 7 | Watch ten items. | The three counters are the same as the real numbers. | PASS. The counters were compared with the sensors after the sorter. |
