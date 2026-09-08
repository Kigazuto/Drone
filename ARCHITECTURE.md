# Architecture

## System overview

```
                        ┌────────────────────┐
  Ground station ◀─────▶│  SIYI MK15         │  RC + video + telemetry
                        └─────────┬──────────┘
                                  │
                        ┌─────────▼──────────────────────────────┐
                        │  Pixhawk 6X  flight controller         │
                        │  TELEM2 · CAN2 · PWM outputs           │
                        └───┬───────────────┬─────────────┬──────┘
                            │               │             │
              ┌─────────────▼───┐   ┌───────▼──────┐  ┌───▼──────────┐
              │ Control Part    │   │ Power module │  │ Pump port    │
              │ V1.1            │◀─▶│ CAN sense    │  │ Pump_PWM     │
              │ (breakout)      │   │ 5 V + CAN    │  └──────────────┘
              └────────┬────────┘   └──────────────┘
                       │  Motor_PWM_1..4 · Atomizer_Signal_PWM_1..4
                       ▼
              ┌─────────────────────────────────────┐
              │ Power Part V1.0  ·  72 V bus        │
              │ XT connectors · SuperPowerConnector │
              └──┬──────────┬──────────┬──────────┬─┘
                 ▼          ▼          ▼          ▼
              Arm 1      Arm 2      Arm 3      Arm 4
          XRotor X11   XRotor X11  XRotor X11  XRotor X11
          + atomizer   + atomizer  + atomizer  + atomizer
```

Two boards split the job cleanly: **Control Part** is signal — it fans the flight
controller's outputs out to connectors and consolidates the return paths.
**Power Part** is energy — it takes the 18S pack and distributes 72 V to the four
arms, carrying each arm's PWM pair alongside its power so one harness per arm
leaves the centre bay.

That split is what makes the in-tube routing practical. Each arm needs exactly one
bundle: two conductors of 72 V, and four signal wires (motor PWM + ground,
atomizer PWM + ground).

## Signal map

Net names below are taken from the schematics.

### Per-arm signals — `Control_Part_V1.1_Page1` and `Power_Part_V1.0`

| Net | ×4 | Destination |
|---|---|---|
| `Motor_PWM_n` | 1–4 | XRotor X11 Max ESC throttle input |
| `Motor_Signal_GND_n` | 1–4 | ESC signal return |
| `Atomizer_Signal_PWM_n` | 1–4 | centrifugal atomizer speed |
| `Atomizer_Signal_GND_n` | 1–4 | atomizer signal return |

Motor and atomizer signals are kept as separate ground-referenced pairs rather
than sharing a return. The atomizer sits at the arm tip next to the motor, and a
shared return would put ESC switching current through the spray control reference.

### Buses and power sense

| Net | Function |
|---|---|
| `CAN2_H` / `CAN2_L` | Pixhawk CAN2 bus |
| `PWR_Sense_CAN_H` / `PWR_Sense_CAN_L` | CAN power module — voltage and current telemetry |
| `PWR_Sense_5V` / `PWR_Sense_GND` | power module supply rail to the flight controller |
| `72V` | main bus from the 18S pack |
| `12V`, `5V` | derived accessory rails |

### Datalink and accessories — `Control_Part_V1.1_Page2`

| Net | Function |
|---|---|
| `TELEM2_TX` / `TELEM2_RX` / `TELEM2_CTS` / `TELEM2_RTS` / `TELEM2_VCC` | Pixhawk TELEM2 to the MK15 air unit |
| `Pump_Port`, `Pump_PWM` | diaphragm pump for the spray circuit |
| `CON1` (`XT30`) | accessory power tap |

## Connectors

| Type | Count / use |
|---|---|
| `HDR-1X4` (4-pin) | 8 on the control board — per-arm signal pairs |
| `HDR-1X6` (6-pin) | 3 on page 1, 4 on page 2 |
| `HDR-1X8` (8-pin) | 4 on the power board — arm outputs |
| `Header 10X2` | Pixhawk 6X interface |
| XT-series | pack and accessory power |
| `SuperPowerConnector` | high-current main bus |
| `CAN-L4-BM` | CAN drop |
| M3 mounting holes | 4 per board, copper-plated |

## Power tree

```
18S 28000 mAh  ──▶  72 V bus  ─┬─▶ Power Part V1.0 ─┬─▶ Arm 1 ESC + atomizer
                               │                    ├─▶ Arm 2 ESC + atomizer
                               │                    ├─▶ Arm 3 ESC + atomizer
                               │                    └─▶ Arm 4 ESC + atomizer
                               │
                               ├─▶ CAN power module ──▶ 5 V ──▶ Pixhawk 6X
                               │                     └─▶ CAN telemetry (V, I)
                               │
                               └─▶ accessory converters ──▶ 12 V ──▶ pump
                                                          └─▶ 5 V ──▶ MK15, camera, lidar
```

The flight controller never touches the 72 V bus. It is fed only from the CAN
power module's regulated 5 V output, and the same module reports pack voltage and
current back over CAN — one device for both supply and sensing, so the telemetry
matches what the autopilot is actually running on.

## Harness routing

All wiring runs inside the frame tubes; nothing is exposed to spray or to blade
wash. The centre bay is the hub.

```
   nose group                       arm tubes (×4)
  ┌──────────────┐                ┌──────────────────┐
  │ camera       │                │ 72 V pair        │
  │ lidar        │──┐          ┌──│ motor PWM + GND  │
  │ pump         │  │          │  │ atomizer PWM+GND │
  └──────────────┘  │          │  └──────────────────┘
                    ▼          ▼
              ┌──────────────────────────┐
              │  centre control bay      │
              │  Pixhawk 6X              │
              │  Control Part V1.1       │
              │  Power Part V1.0         │
              │  MK15 air unit           │
              └──────────────────────────┘
                         ▲
                         │ M10 rod
              ┌──────────┴───────────┐
              │  50 L spray tank     │
              └──────────────────────┘
```

Camera, lidar and pump are all mounted at the nose and merged into a single loom
before entering the frame — one penetration instead of three.

## Mechanical stack-up

| Element | Material / size | Chosen because |
|---|---|---|
| Arm | Ø50 × 2 mm carbon tube, 711 mm | 50 mm is the X11 Max mount bore; 711 mm clears the 617.5 mm prop radius |
| Folding joint | Ø50 mm inner bore | transport width; placed inboard to shorten the cantilever past the joint |
| Round-to-square fitting | machined aluminium | the frame is square tube and the arm is round; a dedicated part keeps the joint stiff |
| Frame | 40 × 40 mm aluminium square tube | flat faces for bracket clamping and internal routing volume |
| Landing gear | Ø30 × 3 mm aluminium tube | height set by tank clearance; 3 mm wall resists splay |
| Gear joints | tee fittings + landing brackets | ties the gear into the frame at two points per leg |
| Battery bay | 4 aluminium angle brackets + fibreglass plate | non-conductive floor under a 72 V pack |
| Tank mount | M10 threaded rod and nuts, 4 tube-wall brackets | the tank is the single heaviest item and shifts as it drains |

## File map

| Path | Contents |
|---|---|
| `Hardware/Control_Part_V1.1/*.SchDoc` | two-sheet schematic: Pixhawk breakout, arm signals, MK15, pump |
| `Hardware/Control_Part_V1.1/*.PcbDoc` | control board layout |
| `Hardware/Power_Part_V1.0/*.SchDoc` | 72 V distribution schematic |
| `Hardware/Power_Part_V1.0/PCB.RUL` | layout rules — clearance and width for the high-current nets |
| `Mechanical structure/整机装配.zip` | complete airframe as STEP |
| `Mechanical structure/铝管工程图/*.SLDDRW` | 40 × 40 tube drawings, four variants |
| `Mechanical structure/赤羽A-60生产手册/` | build manual, 15 figures, Chinese |

## Notes

- The schematics are Altium binary (`Composite Document File V2`) and only open in
  Altium Designer; there is no text export in the repository.
- `Control_Part_V1.1` has no exported PDF. `Power_Part_V1.0` has no `__Previews`
  for Sheet 1 or 2.
- Nothing in this repository configures the Pixhawk. Airframe type, mixer, ESC
  calibration and spray-system parameters are set in PX4/ArduPilot and are not
  captured here.
