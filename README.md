# Automated Parking System with PLC and HMI

We built a two-floor garage prototype with separate entry and exit gates. An Allen-Bradley programmable logic controller (PLC) assigns each arriving vehicle to a floor. A PanelView 5510 touchscreen shows available spaces and lets drivers select their floor on the way out.

**[Demo](demo/)** · **[PLC project](plc/)** · **[HMI project](hmi/)**

<!-- Optional video embed. In GitHub's editor, drag the recording to a blank line below this comment or use a public video link. The Demo link above also opens the demo folder. -->

| Operator panel | Entry gate | Exit gate |
|:---:|:---:|:---:|
| [![PanelView controls showing one free space per floor](hmi/screens/overview.webp)](hmi/screens/overview.webp) | [![Entry screen prompting the driver to press the green button](hmi/screens/entry.webp)](hmi/screens/entry.webp) | [![Exit screen offering a choice of Floor 1 or Floor 2](hmi/screens/exit.webp)](hmi/screens/exit.webp) |
| Check capacity and faults | Request entry | Select the departure floor |

## What happens to the last space?

In the [Studio 5000 example](plc/screenshots/04-floor-assignment.webp), Floor 1 is full and Floor 2 has one vacancy. The PLC assigns the next vehicle to **Floor 2**. It updates the count only after the vehicle clears the entry sensor.

| Event | Floor 1 occupied | Floor 2 occupied | Spaces left | Tower light |
|:---|:---:|:---:|:---:|:---|
| Entry request accepted | 2 of 2 | 1 of 2 | 1 | Yellow |
| Vehicle clears the entry sensor | 2 of 2 | 2 of 2 | 0 | Red |
| A vehicle leaves Floor 2 | 2 of 2 | 1 of 2 | 1 | Yellow |

The first row uses the recorded counts for [Floor 1](plc/screenshots/02-inputs-and-control.webp) and [Floor 2](plc/screenshots/03-capacity-and-admission.webp). The next two rows show the expected changes. When both floors are full, the controller blocks new entries.

## How the controller avoids counting twice

A button press starts a request. The lane sensor confirms a passage. Separating these events lets the PLC handle a held button, a slow vehicle and a blocked gate differently.

- **Held button.** A one-shot instruction registers a single request even if the driver keeps pressing.
- **Completed passage.** The PLC waits for the sensor to detect the vehicle and then clear. It updates the floor count and advances to the next step in the same scan.
- **Blocked lane.** If either sensor stays blocked for **7 seconds** during a monitored step, the PLC latches a fault and stops the sequence. The affected sensor must clear and the emergency-stop flag must be inactive before the operator can reset that fault.

[Trace the entry count](plc/screenshots/05-entry-count.webp) · [Inspect the exit count](plc/screenshots/08-exit-count.webp) · [View the fault timers](plc/screenshots/11-obstruction-timers.webp)

## Project files

The walkthrough, ladder rungs and panel photos open directly on GitHub.

| Folder | What to explore | File format and software |
|:---|:---|:---|
| [Demo](demo/) | Follow an arrival and departure through both gates | Video · Media player |
| [PLC](plc/) | Trace five ladder routines, controller tags and I/O | `.ACD` · Studio 5000 Logix Designer |
| [HMI](hmi/) | Inspect operator controls, entry prompts and exit selection | `.VPD` · Studio 5000 View Designer |

On the lab bench, a PowerFlex 525 variable-frequency drive controls an AC motor. The prototype also uses a pneumatic actuator, proximity sensors, push buttons and a three-color tower light.
