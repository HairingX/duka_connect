# The Duka One's protocol

The unit answers UDP on port 4000. This page sets out the packet format and every point the
library reads, as the manufacturer's connection guide describes them:
`docs/models/protocol/vento-smart-home-connection-guide.pdf`, with its parameter table in
`docs/models/protocol/parameters.csv`. A point read on a Duka One by this library, as what the
guide says it is, is `Certainty.VERIFIED`, and says so below; every other is
`Certainty.REPORTED`.

## Packets

```text
FD FD                 header
02                    protocol type
n  <device id>        the id's length, then the id (16 characters)
n  <password>         the password's length, then the password ("1111" unless changed)
f                     function: 01 read, 02 write, 03 write and answer, 04 increase, 05 decrease, 06 answer
<parameters>
lo hi                 checksum: the sum of every byte after the header, low byte first
```

Each parameter is its number's low byte, followed in a write or an answer by its value, low byte
first. Markers before a parameter:

| Marker | Meaning |
|---|---|
| `FF p` | The parameters after it are on page `p`: their numbers are `p << 8` plus the byte. It holds until the next `FF`, within one packet; every packet starts on page 0. |
| `FE n` | The next parameter's value is `n` bytes. Without it, the value is one byte, or the size the parameter is known to have. |
| `FD x` | In an answer: the unit does not have parameter `x`. The point is `Quality.MISSING`. |
| `FC f` | In an answer: the function changes to `f`. Skipped. |

A unit does not answer a wrong password, nor a write with function 02.

## Points

| Key | Parameter | Bytes | Meaning | Write | Read on a Duka One |
|---|---|---|---|---|---|
| `power` | `01` | 1 | 0 off, 1 on | yes | verified: on |
| `speed` | `02` | 1 | 1, 2 or 3, or 255 for the manual speed | yes | verified: 1 |
| `boost` | `06` | 1 | boost runs | | verified: off |
| `timer_mode` | `07` | 1 | 0 off, 1 reduced, 2 boost | yes | verified: 0 |
| `timer_countdown` | `0B` | 3 | seconds, minutes, hours left of the timer | | verified: 0 s |
| `humidity_sensor_enabled` | `0F` | 1 | the humidity sensor may start boost | yes | verified: on |
| `humidity_threshold` | `19` | 1 | %RH that starts boost, 40 to 80 | yes | verified: 60 % |
| `rtc_battery_voltage` | `24` | 2 | the clock's battery, 0 to 5000 mV; a flat CR1220 read 90 mV, a new one 3330 mV | | verified: 3284 mV |
| `humidity` | `25` | 1 | %RH | | verified: 46 %, while another unit in the house read 47 % |
| `manual_speed` | `44` | 1 | 0 to 255, used while `speed` is 255 | yes | verified: 39 |
| `fan_rpm` | `4A` | 2 | the fan's speed, 0 to 5000 rpm | | verified: 240 rpm at speed 1 |
| `filter_timer` | `64` | 3 | minutes, hours, days until the filter is due | | verified: 63 days, 8 h, 48 min, which fits the manual's 90-day filter cycle |
| `reset_filter_timer` | `65` | 1 | command: start the filter timer again | command | |
| `boost_off_delay` | `66` | 1 | minutes boost runs on, 0 to 60 | yes | verified: 30 min |
| `operating_time` | `7E` | 4 | minutes, hours, and days in two bytes the unit has run | | verified: 1038 days, 21 h, 2 min |
| `reset_alarms` | `80` | 1 | command: clear the alarms | command | |
| `alarm` | `83` | 1 | 0 none, 1 alarm, 2 warning | | verified: 0 |
| `firmware_version`, `firmware_date` | `86` | 6 | major, minor, day, month, year in two bytes | | verified: 0.7 of 2021-10-04 |
| `filter_replace` | `88` | 1 | 0 the filter is fine, 1 replace it | | verified: 0 |
| `ventilation_mode` | `B7` | 1 | 0 ventilation, 1 heat recovery, 2 supply | yes | verified: 1 |
| `unit_type` | `B9` | 2 | the kind of unit | | verified: 3 |
| `relay_sensor_enabled` | `14` | 1 | the relay sensor may start boost | yes | verified: off |
| `analog_sensor_enabled` | `16` | 1 | the 0-10 V sensor may start boost | yes | verified: off |
| `analog_sensor_level` | `2D` | 1 | the 0-10 V sensor's signal, 0 to 100 % | | verified: 0 % |
| `relay_sensor_active` | `32` | 1 | the relay sensor is on | | verified: off |
| `supply_speed_1` … `exhaust_speed_3` | `3A`-`3F` | 1 each | supply and exhaust fan speed at speeds 1 to 3, 10 to 255 | yes | not present (`FD`) |
| `fan2_rpm` | `4B` | 2 | the second fan's speed, 0 to 5000 rpm | | read, 1500 at speed 1 while `fan_rpm` read 240: what it measures on a Duka One is not known |
| `filter_interval` | `63` | 2 | days between filter changes, 70 to 365 | yes | not present (`FD`) |
| `clock_time` | `6F` | 3 | the unit's clock: seconds, minutes, hours. A write is answered with the time the clock had before it, so the write is judged by reading the clock again: taken within 5 s of the time written, moved on | yes | verified: the time it was read at; a write answered with the time before it (written 12:18:10, answered 12:18:24; written 12:18:31, answered 12:18:30), and the clock then set |
| `clock_date` | `70` | 4 | the unit's calendar: day, weekday 1 (Monday) to 7, month, year in the century | yes | verified: the day it was read on |
| `weekly_schedule` | `72` | 1 | the weekly schedule runs | yes | verified: off |
| `cloud_enabled` | `85` | 1 | the unit may use Duka's cloud | yes | verified: off |
| `ip_address` | `A3` | 4 | the unit's current IP address, its numbers in order | | verified |
| `analog_sensor_threshold` | `B8` | 1 | the 0-10 V signal that starts boost, 5 to 100 % | yes | verified: 50 % |
| `restore_fan_speeds` | `012A` | 1 | command: the fan speeds of every speed back to the factory's, by the value 1 | command | |
| `reduced_duration`, `boost_duration` | `0302`, `0303` | 2 each | how long the reduced and boost timer modes run: minutes, hours | yes | verified: 8 h and 4 h, the manual's night and party mode |
| `humidity_over_threshold` | `0304` | 1 | the humidity is over its threshold | | verified: off |
| `analog_sensor_over_threshold` | `0305` | 1 | the 0-10 V signal is over its threshold | | verified: off |

*Read on a Duka One* is what the owner's Duka One answered on 2026-11-19, read by this library
with quality `GOOD` ([the reading](readings/duka-one-2026-11-19.md)); its address is
left out. Every point marked verified there is `Certainty.VERIFIED`, which says it has been read
on a Duka One: of the points that can be written, only the clock's time has been written on a
unit, so for every other one only reading it is. `fan2_rpm` was read as well but stays `Certainty.REPORTED`, as what it
measures on a Duka One is not known. The commands cannot be read, and stay `Certainty.REPORTED`
until one is seen to work.

A command is sent with function 02, which the unit does not answer, so nothing says when it has
carried it out: the points it changes are read a second later. A setting is written with function
03, and the unit answers with the value it then has, so it needs no wait.

**Points read again.** The unit sends nothing by itself, and its points are polled at different
rates, so one point can change long before another that follows from it is read again. A point
names what its change affects (`on_change`), and a command what it changes (`on_write`): those
are read after a wait, and, where it says so, again at that interval while they still change, up
to a limit - two reads in a row that agree end it, the fans' speeds within 20 rpm and the battery
within 10 mV of each other. A change read in turn sets off its own. A written setting's answer is
read as any other, so its change sets off the same. Every wait here is a first estimate, set in
the model, `DUKA_ONE`, and marked there as a guess; `tools/measure.py` measures the fans' on a
Duka One.

| A change of | Reads | After | Until settled, at most |
|---|---|---|---|
| `alarm` | `rtc_battery_voltage`, `filter_replace`, `filter_timer` - what raises and clears it | 10 s | 2 min |
| `power` | `fan_rpm`, `fan2_rpm`, `boost` - a fan takes seconds to reach a new speed | 3 s | 30 s |
| `speed`, `manual_speed` | `fan_rpm`, `fan2_rpm` | 3 s | 30 s |
| `boost` | `fan_rpm`, `fan2_rpm`, `humidity`, `humidity_over_threshold` | 3 s | 30 s |
| `timer_mode` | `timer_countdown`, `fan_rpm`, `fan2_rpm` | 3 s | 30 s |
| `humidity` | `humidity_over_threshold`, `boost` | at once | |
| `humidity_threshold`, `humidity_sensor_enabled` | `humidity_over_threshold`, `boost` | 1 s | |
| `filter_replace` | `filter_timer`, `alarm` | at once | |
| `filter_interval` | `filter_timer`, `filter_replace` | 1 s | |
| `analog_sensor_level` | `analog_sensor_over_threshold` | at once | |
| `analog_sensor_threshold` | `analog_sensor_over_threshold` | 1 s | |
| `reset_filter_timer` (sent) | `filter_timer`, `filter_replace`, `alarm` | 1 s | |
| `reset_alarms` (sent) | `alarm`, `filter_replace` | 1 s | |
| `restore_fan_speeds` (sent) | `supply_speed_1` … `exhaust_speed_3` | 1 s | |

**Ventilation modes.** Ventilation moves air one way all the time; whether in or out is set by
the unit's DIP switch, and Duka recommends half of a home's units set each way, so that the
ventilation is balanced (DUKA One Pro 50 S Wi-Fi user manual, pages 12 and 14). Heat recovery
alternates, 70 seconds in and 70 seconds out, through the ceramic heat exchanger. Supply only
brings air in.

**Timer modes.** Reduced runs the unit at speed I, boost at speed III, for as long as their
durations `0302` and `0303` are set to; then it goes back to how it ran before, and a press of any
of its buttons ends the mode at once. The guide and Duka's manual call them night mode and party
mode; the manual gives 8 hours for the first and 4 for the second, and the app sets both (DUKA One
Pro 50 S Wi-Fi user manual, pages 15 and 20).

The guide gives the separate fan speeds `3A`-`3F`, the filter interval `63` and the restore
command `012A` for some models only; a unit without them answers `FD`, and they are `MISSING`. A
Duka One answers `FD` for `3A`-`3F` and `63`.

Left out on purpose: the password `7D` and the Wi-Fi settings `94`-`A2`, as writing them can
lock out every client or take the unit off the network; restoring the factory settings `87`;
the schedule periods `77`, which are a feature of their own; and `32A`-`32B`, for another model
only.

## Not known yet

- **Whether every Duka One reports unit type 3.** The owner's Duka One, with firmware 0.7 of
  2021-10-04, reports 3, which the guide lists for Blauberg's VENTO Expert A50-1/A85-1/A100-1 W
  V.2; it lists 4, 5, 14 and 26-28 for other units of Blauberg's own. Until other Duka Ones,
  models and firmware are known to report 3 as well, `connect()` accepts any unit that reports a
  unit type; the live test prints it.
- **The battery voltage at which the app reports a flat battery.** Duka's app reports a CR1220
  to replace; `rtc_battery_voltage` read 90 mV while it did, and a new cell 3330 mV, but no
  document gives the threshold in between.
- **Which parameters a Duka One has.** The guide's table is for Blauberg's VENTO units; a unit
  without a parameter answers `FD`, and the point is `MISSING`. The owner's Duka One has every
  point above but `3A`-`3F` and `63`; the commands have not been sent to it.
- **What `fan2_rpm` measures on a Duka One.** It read 1500 at speed 1, while `fan_rpm` read 240.
- **Whether writes work as the guide says.** Every point that can be written has been read on a
  Duka One, but only the clock's time has been written.
