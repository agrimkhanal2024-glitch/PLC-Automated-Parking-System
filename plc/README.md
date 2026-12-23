# PLC ladder logic

[Project overview](../README.md) · [Demo](../demo/) · [HMI screens](../hmi/)

The control program uses separate entry and exit sequences in Studio 5000 Logix Designer. Each sequence keeps track of its current step so a vehicle that spans many PLC scans changes the count only once.

## Scan order and rung index

The [main routine](screenshots/01-routine-calls.webp) calls the five routines in the order below. The names match the Studio 5000 project.

| Routine | Purpose | Rung screenshots |
|:---|:---|:---|
| `main_logic` | Detect button presses, manage run state and calculate vacancies | [0–6](screenshots/02-inputs-and-control.webp) · [7–9](screenshots/03-capacity-and-admission.webp) |
| `routine_exit` | Validate the selected floor, count a departure and reset the gate | [0–5](screenshots/07-exit-selection.webp) · [7–11](screenshots/08-exit-count.webp) · [12](screenshots/09-exit-reset.webp) |
| `tower_lights` | Show availability on each floor and the garage-full condition | [0–2](screenshots/10-tower-lights.webp) |
| `entry_logic` | Assign a floor, count an arrival and control the entry gate | [0–5](screenshots/04-floor-assignment.webp) · [6–11](screenshots/05-entry-count.webp) · [12–13](screenshots/06-entry-gate.webp) |
| `fault_handeling` | Monitor both lanes and latch or clear obstruction faults | [0–5](screenshots/11-obstruction-timers.webp) |

The exit screenshots skip rung 6. The example below follows Floor 2, whose subtraction instruction is visible in rung 7.

## Floor selection

For each index `i`, the controller calculates `floorAvailable[i] = floorCapacity[i] − floorCount[i]`. Floor 1 uses index 0 and Floor 2 uses index 1. If both results are zero or negative, `garagefull` blocks new admissions.

The capture below shows an accepted assignment of **Floor 2**. The value `assignedFloor = 2` selects `floorCount[1]` when the crossing finishes.

[![Entry routine at step 20 with Floor 2 assigned](screenshots/04-floor-assignment.webp)](screenshots/04-floor-assignment.webp)

## Following a crossing

| Step | Entry | Exit |
|:---:|:---|:---|
| 0 | Wait for a valid floor assignment. | Wait for a valid floor selection with a positive count. |
| 10 | Begin the entry gate sequence. | Latch the exit gate command. |
| 20 | Wait for input `Pt12` to detect the vehicle. | Wait for input `Pt13` to detect the vehicle. |
| 30 | When the sensor clears, add one to the assigned floor. | When the sensor clears, subtract one from the selected floor. |
| 40 | Complete the entry cycle once the lane conditions allow it. | Run the one-second exit timer, then clear the exit command and selection. |
| 50 | If the sensor activates again during step 40, wait for clearance and return to step 40. | Apply the same clearance check to the exit sensor. |

In the [Floor 2 entry logic](screenshots/05-entry-count.webp), rung 6 increments the counter at step 30. Rung 7 advances the sequence to step 40 in the same scan. On the next scan, the step 30 condition is false, so a clear sensor cannot increment the counter again.

## Obstruction detection

Each lane has an independent on-delay timer with a 7,000 ms preset. A blocked sensor starts its timer at step 30 or 50 while the system is running. A sustained blockage sets the corresponding fault output. The run logic clears `systemRunning`. The operator can clear the fault with Reset after the affected sensor clears and `estopActive` is false.

[![Independent entry and exit timers and the conditions for clearing each fault](screenshots/11-obstruction-timers.webp)](screenshots/11-obstruction-timers.webp)

## Tag and I/O references

- [Sequence tags](screenshots/12-sequence-tags.webp) include `entryStep`, `exitStep`, floor arrays and timer tags.
- [Local I/O and control tags](screenshots/13-io-and-system-tags.webp) include the module definitions and operator commands.
