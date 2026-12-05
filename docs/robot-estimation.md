# Robot motion estimated from the PLC

The robots and the PLC only exchange digital handshake signals, so the PLC
never knows where an arm is. It does know which part of its task each robot
is doing. The website uses that to animate the robots between taught poses,
with no runtime connection to the robot controllers.

Code: `src/estimator/` (engine, task definitions, objects) and `src/model/poses.ts`.
The tasks follow the whiteboard application ([whiteboard-application.md](whiteboard-application.md)).

## How it works

1. Each robot task is a loop of **segments**. A segment moves the robot along
   a list of poses and ends on a PLC signal event.
2. When the event arrives, the next segment starts from wherever the robot is
   drawn, so the animation never jumps.
3. If the robot reaches the end of a segment before the event, it holds the
   pose and the UI shows "waiting for <signal>".
4. Segment durations start from defaults and are **learned** from the
   observed time between events (moving average). After 2–3 cycles the
   animation follows the real cell speed.
5. E-stop, cell not running (`Jaka DI2` low) or stale data freeze the
   robots where they are (a gripped object stays in the gripper). When the cell runs
   again, each robot restarts from its first segment.

## Motion inside a segment

- **Timing by motion size.** Each move gets a share of the segment time
  proportional to how long it takes at the robot's nominal joint speeds
  (`jointSpeeds` in `src/estimator/tasks.ts`). A 120 mm descent of the
  Stäubli J3 is short; a 100° swing of J1 is long.
- **Lift before travel (Stäubli).** If the SCARA has J3 down and needs to
  move J1/J2/J4, it first raises J3 to the top, then travels, then descends
  at the target. This is what the approach points of a VAL3 pick-and-place
  program do.
- **Gripper.** Each pick segment closes the gripper when it reaches the pick
  pose; the release/place segment opens it at the release pose.

- **Pen down (Stäubli drawing).** Drawing segments keep J3 where it is
  between points (`noLift`), so the pen stays on the board. Each edge of a
  square is split into several points so the joint interpolation stays
  close to the straight `movel` line of the real program.

The `Jaka DI2` byte is the "cell running" flag: `TwinSender` sends
`LIGA_JAKA` there, TRUE only while a cycle runs (the real `Jaka_DI2` is a
1 s start pulse). When it drops (cycle finished or stop) the robots show
**Idle**. A run counts as completed when the PLC's cycle counter changed;
otherwise (E-stop) the cycle panel resets like the HMI.

`Jaka DI3` stays TRUE for the whole cycle, so the Jaka task starts on its
rise. `Stäubli DI12` is a 1 s pulse at the start of step 2, enough for the
200 ms packets to catch it.

## Objects and ink

`src/estimator/items.ts` tracks the plate, the parts (`PART_COUNT`, one for now), the marker and the ink:

| Object | Moves when |
|---|---|
| Plate: Jaka table → Jaka gripper | Jaka gripper closes in "Picking the plate" |
| Plate: → conveyor | Jaka gripper opens on the conveyor |
| Plate: along the conveyor | Conveyor output on; speed learned from "conveyor on" → `Sensor Stäubli` |
| Plate: → Stäubli gripper → table | Stäubli gripper closes at the conveyor end / opens on the Stäubli table |
| Part n: plate → gripper → board | Stäubli gripper closes at hole n / opens at board slot n. Parts still in the plate move with it |
| Marker: holder → gripper → holder | Stäubli gripper closes / opens at the marker holder |
| Ink of square n | Recorded while the Stäubli holds the marker in "Drawing square n", its tool is at drawing height and inside square n |

A new run (rising `Jaka DI3`) puts the plate with its part back at the
Jaka, the marker in its holder and clears the ink, as the operator does on
the real cell.

## Tasks

### Jaka Minicobo (6-axis cobot)

| Segment | Poses | Ends on |
|---|---|---|
| Home, waiting for the PLC | home | `Jaka DI3` high (PLC step 0) |
| Picking the plate | abovePlate → pickPlate → abovePlate | `Jaka DO5` rises *(optional)* |
| Putting the plate on the conveyor | aboveConveyor → placeConveyor | time (`Sensor Jaka` is not waited for: the PLC never reads it, so the cell runs even when it misses the plate) |
| Releasing the plate | placeConveyor (gripper opens) → aboveConveyor | `Jaka DO7` rises, or the Jaka → Stäubli conveyor turns on (the PLC starts it on `Jaka DO7`; it catches a DO7 pulse shorter than one 200 ms packet) |
| Returning home | aboveConveyor → home | time |

### Stäubli TS60 (4-axis SCARA)

| Segment | Poses | Ends on |
|---|---|---|
| Home, waiting for the plate | home | `Stäubli DI12` high (PLC step 2) |
| Picking the plate | above / pick at the conveyor end | `Sensor Stäubli` falls |
| Putting the plate on the table | above / place on the table | time |
| Picking the part | above / pick at hole 1 | time |
| Placing the part on the board | above / place at the board slot → home | `Stäubli DO4` rises |
| Home, waiting for the PLC | home | `Stäubli DI14` high (PLC step 4) |
| Picking the marker | above / pick at the holder | time |
| Drawing the square | square path around the board slot | `Stäubli DO7` rises *(optional)* |
| Storing the marker | above / place at the holder → home | `Stäubli DO5` rises |

## What is exact and what is approximate

| Item | Quality today |
|---|---|
| Which segment each robot is in | Exact at every PLC event; between events it is an estimate |
| Jaka plate hand-off, Stäubli plate pick, "parts done", "drawing done" | Exact (handshake signals and sensors) |
| End of the square | Exact if the Stäubli program pulses `Stäubli DO7`, otherwise timed |
| Poses and square paths | **Placeholders** computed from the placeholder layout |
| Robot geometry | **Placeholder** link lengths, see `src/model/kinematics.ts` |
| Cell layout | **Placeholder** positions, see `src/model/layout.ts` |
| Path between poses | Joint interpolation with the SCARA lift rule, not the real trajectory |
| Ink | Follows the taught square corners, not what the pen really drew |

## Optional pulses

The pulses come from robot outputs that are already wired. Setting them in
the robot programs makes the twin exact for every part and square:

| Robot output | Pulse when |
|---|---|
| Jaka DO5 | The gripper closes on the plate |
| Stäubli DO6 | A part is released on the board |
| Stäubli DO7 | A square is finished |

Pulse each bit for about 200 ms. The estimator detects them automatically:
once a bit has been seen, its segment waits for it instead of advancing on
time. The PLC uses `Stäubli DO6` / `DO7` for the HMI counters too.

## Recording the real poses

Do this once with the cell in manual mode:

1. Move each robot to every pose listed above (or open the taught points in
   its program).
2. Jaka: copy J1–J6 in degrees from the Jaka app on the cell tablet.
3. Stäubli: on the SP2 pendant in joint mode, copy J1, J2, J4 in degrees and
   J3 in mm.
4. Write them in `src/model/poses.ts` and set `POSES_ARE_PLACEHOLDERS = false`.

## Drawing to scale

The 2D view is a top view drawn in millimetres from `src/model/layout.ts`.
Arms come from forward kinematics (`src/model/kinematics.ts`): the Stäubli
from J1/J2 (L1, L2) with the gripper rotated by J4, the Jaka from its six
joints (standard DH, UR-style). The tool height, which a top view cannot
show, is on the Z gauge next to each robot.

The placeholder poses are computed from the layout with inverse kinematics,
so the tools land on the conveyor, part source, board slots, square
corners, plate drop spot and marker holder. With real
values the order is:

1. Measure the layout (robot bases, conveyor ends, board,
   plate start and drop spot, marker holder, heights) and update `src/model/layout.ts`.
2. Confirm the robot models and update the link lengths in
   `src/model/kinematics.ts` (Stäubli L1/L2/stroke, Jaka DH).
3. Copy the real poses into `src/model/poses.ts` as plain numbers.
4. If a tool does not land on its point in the drawing, the base `yaw` or a
   joint zero differs between the robot and the model: adjust `yaw` in the
   layout first.
