# PanelView 5510 operator interface

[Project overview](../README.md) · [Demo](../demo/) · [PLC logic](../plc/)

We used Studio 5000 View Designer for the three touchscreen views. The operator manages the system from the overview screen. Drivers use separate entry and exit screens.

## Operator panel

The operator can start, stop or reset the sequence, check the fault message and compare each floor’s capacity with its remaining spaces. Here the panel shows two spaces on each floor and one vacancy on each.

[![Start, reset and stop controls, navigation buttons, floor capacities and availability](screens/overview.webp)](screens/overview.webp)

## Driver screens

| Entry | Exit |
|:---|:---|
| [![Vehicle entering screen with green push-button prompt](screens/entry.webp)](screens/entry.webp) | [![Vehicle exit screen with floor choices and yellow push-button prompt](screens/exit.webp)](screens/exit.webp) |
| The driver presses the green button. The PLC selects the first floor with an available space. | The driver selects Floor 1 or Floor 2 and follows the yellow button prompt. The PLC checks occupancy on that floor. |

## How the HMI and PLC share information

| Screen function | PLC tags | Meaning |
|:---|:---|:---|
| Operator controls | `Start`, `Stop`, `Reset` | Requests to the controller |
| Capacity and availability | `floorCapacity[i]`, `floorAvailable[i]` | Maximum and remaining spaces on floor index `i` |
| Entry assignment | `assignedFloor` | Floor chosen by the PLC for the arriving vehicle |
| Exit selection | `exitFloorSelect`, `exitFloor` | Driver’s selection and the floor accepted for the current exit cycle |

The array indices are zero-based. Floor 1 maps to index 0 and Floor 2 maps to index 1. The driver sees the actual floor numbers.

[Inspect the floor and sequence tags](../plc/screenshots/12-sequence-tags.webp) · [Inspect the operator controls](../plc/screenshots/13-io-and-system-tags.webp)
