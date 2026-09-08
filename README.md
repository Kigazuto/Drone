# Chiyu A-60 Spray Drone

Design files for **赤羽 A-60 (Chiyu A-60)**, a large agricultural spraying
quadcopter in the ~90 kg all-up-weight class carrying a 50 L tank. The repository
holds the mechanical design — full CAD assembly, tube drawings and the build
manual — together with the two custom Altium boards that wire the airframe to a
Pixhawk 6X flight controller.

This is an airframe integration project. Flight control is Pixhawk/PX4; nothing
here modifies flight-controller firmware.

Demo video: [`Robotics Project Showreel`](https://github.com/pengyu-jing/Robotics-Project-Showreel)
→ `Drone-Demostration Video.mp4`

## Specification

| | |
|---|---|
| **Configuration** | Quadcopter, four arms at 90°, folding |
| **All-up weight** | ~90 kg fully loaded |
| **Payload** | 50 L agricultural spray tank, slung under the frame |
| **Power system** | Hobbywing XRotor X11 Max integrated agricultural drive (motor + ESC + prop matched) |
| **Propellers** | 48 in, ~617.5 mm radius |
| **Arms** | Ø50 mm × 2 mm carbon tube, ~711 mm long, with an inboard folding joint |
| **Frame** | 40 × 40 mm aluminium square tube, with machined round-to-square transition fittings |
| **Landing gear** | Ø30 mm × 3 mm aluminium tube on tee fittings |
| **Battery** | 18S 28000 mAh (≈72 V bus) |
| **Endurance** | 10–30 min depending on load |
| **Flight controller** | Pixhawk 6X |
| **Datalink** | SIYI MK15 |
| **Spray system** | Pump plus four atomizers, one per arm, all PWM-controlled |
| **Other payloads** | Camera, downward-facing lidar, both nose-mounted |

## Design rationale

The build order in `建模步骤及注意事项.docx` runs outward from the powertrain, and
each choice constrains the next:

1. **Motors first.** The ~90 kg loaded weight sets the thrust requirement, which
   picks the X11 Max — enough margin to fly, not so much that the drone carries
   dead weight and cost.
2. **Arm diameter follows the motor.** The X11 Max lower mount has a 50 mm bore,
   so the arm is a Ø50 mm carbon tube; 2 mm wall balances stiffness against mass.
3. **Arm length follows the prop.** A 48 in propeller sweeps a 617.5 mm radius, so
   arms run 650–700 mm to keep blades clear of the fuselage. The built arm is
   711 mm.
4. **Folding joint placement.** The drone is too wide to transport unfolded, so
   each arm gets a folding joint — placed as far inboard as possible, because the
   joint is the weakest point in the arm and the shorter the cantilever beyond it,
   the less it matters.
5. **Square layout.** The four motors sit on a square so thrust is symmetric,
   which means each arm's centreline must project through the frame centre. A
   concept top view was drawn first to lay this out before any solid modelling.
6. **Landing gear height follows the tank.** The 50 L tank hangs below the frame,
   so gear height is whatever clears it. Ø30 × 3 mm aluminium resists the splay
   loads of a heavy landing.
7. **Tank mounting.** M10 threaded rod and nuts hang the tank from the frame, with
   four purpose-made aluminium brackets clamped to the tube walls.

Everything electronic lives in an enclosed centre bay — nothing is left exposed —
which also makes it the wiring hub. All harnesses run *inside* the tubes: the pump,
camera and lidar are grouped at the nose, bundled into one loom, and routed through
the aluminium frame into the bay.

## Repository layout

```
Hardware/
  Control_Part_V1.1/           Altium project — flight-controller interface board
    Control_Part_V1.1_Page1.SchDoc   Pixhawk 6X breakout, per-arm motor and atomizer
                                     signals, CAN2, power-module sense
    Control_Part_V1.1_Page2.SchDoc   MK15 datalink, TELEM2, pump port, 72 V input
    Control_Part_V1.1.PcbDoc         PCB layout
    Control_Part_V1.1.{SchLib,PcbLib}  symbol and footprint libraries
  Power_Part_V1.0/             Altium project — 72 V distribution board
    Power_Part_V1.0.SchDoc           four arm outputs, XT connectors, CAN power sense
    Power_Part_V1.0.PcbDoc           PCB layout
    PCB.RUL                          design rules

Mechanical structure/
  整机装配.zip                  full airframe assembly, STEP (≈200 MB uncompressed)
  赤羽A-60生产手册/
    建模步骤及注意事项.docx      build manual: modelling order and cautions (Chinese)
  铝管工程图/                   aluminium tube drawings, SolidWorks
    40x40铝方管1.SLDDRW, 40x40铝方管1-左.SLDDRW
    40x40铝方管2.SLDDRW, 40x40铝方管2-后.SLDDRW
```

## Getting the files (Git LFS)

This repository tracks its files with Git LFS, and `.gitattributes` itself was
committed *through* the LFS filter — the rule is `* filter=lfs diff=lfs merge=lfs
-text`, and `*` matches `.gitattributes` too. On clone, Git reads the pointer text
as attribute rules, prints

```
https://git-lfs.github.com/spec/v1 is not a valid attribute name: .gitattributes:1
```

and then skips the smudge filter entirely — so every file arrives as a pointer
stub even when `git-lfs` is installed. Recover the real content with:

```sh
git clone git@github.com:pengyu-jing/Chiyu-A60-Spray-Drone.git
cd Chiyu-A60-Spray-Drone
git lfs install --local
git lfs pull                       # or --include="<path>" for one file
```

The assembly archive is the big one: 49 MB compressed, ~200 MB of STEP inside.

A pointer stub is a short text file starting with
`version https://git-lfs.github.com/spec/v1`; if you see that where a source file
or a video should be, the pull has not run.

To fix this permanently, exclude `.gitattributes` from its own wildcard — add a
line such as `.gitattributes -filter -diff -merge text` after the `*` rule and
re-commit it as a plain file.

## Opening the files

Open the Altium projects (`.PrjPcb`) in Altium Designer, the `.SLDDRW` drawings in
SolidWorks, and the extracted `整机装配.STEP` in any CAD package. The STEP file is
large; expect a slow import.

See [ARCHITECTURE.md](ARCHITECTURE.md) for the signal map, power tree and harness
routing.

## Related repositories

- [`Robocon2023-Elephant-Robot`](https://github.com/pengyu-jing/Robocon2023-Elephant-Robot) — ABU Robocon 2023 competition robot
- [`Calligraphy-Writing-Robot`](https://github.com/pengyu-jing/Calligraphy-Writing-Robot) — brush calligraphy robot
- [`Seesaw-Balancing-Robot`](https://github.com/pengyu-jing/Seesaw-Balancing-Robot) — seesaw balancing robot
- [`Robotics-Project-Showreel`](https://github.com/pengyu-jing/Robotics-Project-Showreel) — demonstration videos

## Safety

This is a 90 kg aircraft with 48-inch blades on a 72 V bus. Propeller strike,
arc-flash on the main connectors and tank sway during a landing are all capable of
serious injury. Anyone rebuilding from these files is responsible for their own
airworthiness assessment and for local regulations on agricultural UAV operation.
