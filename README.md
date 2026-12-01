# Crank charger

A hand-crank USB phone charger built around a 3D-printed planetary gearbox and a stepper motor used as an alternator.

<p align="center">
  <img src="docs/img/assembled.jpg" width="100%" alt="Render of the assembled crank charger">
</p>

[Design document (PDF)](docs/design_document.pdf) · [Showcase video 16:9](video/crank_showcase_16x9_filmcraft.mp4) · [Showcase video 9:16](video/crank_showcase_9x16_filmcraft.mp4)

## At a glance

| | |
|---|---|
| Gearbox | Herringbone planetary, module 2.4, run as a star drive, 91/37/17 teeth |
| Ratio | 5.35:1 step-up (hand to motor) |
| Gearset | Ring, three planets and sun printed in one job, already meshed, 0.28 mm flank gap |
| Generator | NEMA23 stepper run as an alternator, torque ceiling about 0.335 N m |
| Electronics | Two SB560 Schottky bridges, 1000 uF 50 V bus capacitor, buck module to USB 5 V |
| Predicted output | 10 W into the phone for 17.5 W at the hand, at 90 rpm (57 % hand to phone) |
| Measured output | 10.12 W on a USB meter at about 100 rpm (single reading, 3 November 2026) |
| Crank load | About 1.85 N m, 19 N on the grip at 100 mm |
| Printing | PLA and PETG on a Bambu P1S, no supports |

## Status

Built and assembled in October 2026. On 12 October 2026 a phone showed the charging icon while the wheel was turned. On 3 November 2026 a USB meter read 10.12 W at about 100 rpm (single reading). The 60 s filmed test is still to do. The prediction is expected to be optimistic because iron loss is not modelled and mesh efficiency is estimated.

## How it works

- Winding inductance caps the alternator current at about 2.5 A, so the motor absorbs a fixed torque and extra power comes only from extra speed.
- The gear train therefore multiplies speed: the hand turns the ring, the sun on the motor shaft turns 5.35 times faster.
- The planet carrier is fixed. Planets run on 608 bearings on M8 pins tied to the frame, so side load from the hand bypasses the teeth.
- The buck converter needs about 7 V in. A NEMA17 behind a 5:1 stage cannot reach that after diode drops, which is why the design uses a NEMA23.
- Each motor phase feeds its own bridge; the two bridges share one DC bus that reaches about 24 V unloaded.

The full chain from 90 rpm to 10 W is worked through in the [design document](docs/design_document.pdf).

## Repository layout

| Path | Contents |
|---|---|
| `design.py` | Transmission scorer and prediction lock |
| `sim/` | SPICE sweep of the stepper as an alternator (ngspice) |
| `cad/` | CadQuery generators, geometric checks, render scripts; STLs in `cad/stl/` |
| `electronics/` | Wiring guide and expected bench readings |
| `cover/` | Electronics cover notes |
| `assembly/` | Nine-step build guide (PDF and images) |
| `docs/` | Design document and renders |
| `video/` | Showcase videos and build script |

## Getting started

Requires Python 3.12 with CadQuery 2.8, shapely and trimesh; ngspice for the sweep; Blender 5.2 for renders.

```sh
python3 design.py                 # score the chosen transmission
python3 design.py lock            # write the predicted watts to prediction.json
python3 sim/alternator_sweep.py   # SPICE sweep of the alternator
python3 cad/planetary.py          # build and check the parts, export STLs
python3 cad/batches.py            # pack parts onto P1S plates
```

`cad/planetary.py` runs about fifty geometric checks and exports nothing if one fails. Print order and slicer settings are in [`PRINT.md`](PRINT.md); start with the two-gear coupon to confirm the print-in-place clearance.

<details>
<summary>Gear train detail</summary>

| Gear | Teeth | Role |
|---|---|---|
| Ring | 91 | The 236 mm wheel you turn, driven through six dogs |
| Planets | 37 (x3) | Idlers on 608 bearings, on M8 pins fixed to the frame |
| Sun | 17 | On the motor's D-cut shaft |

The pins run from the wall, through the planets, into a fixed spider. The spider carries the axle for a spoked wheel with the grip, and the wheel drives the ring through six dogs. Side load goes wheel, axle, spider, pins, wall; the teeth carry torque only. The ring floats and is centred by the planets, which shares the load between them.

<p align="center">
  <img src="docs/img/cartridge.jpg" width="100%" alt="Exploded render of the gear cartridge">
</p>
</details>

<details>
<summary>Electronics detail</summary>

Eight SB560 diodes are soldered lead to lead as a ladder on a card, forming two bridges. The bus capacitor is rated 50 V because the bus reaches about 24 V unloaded. A 6 to 32 V buck module gives 5 V on USB-A, and a plug-in USB meter in the lead shows volts, amps and watts. No surface-mount parts. Build steps: [`electronics/ELECTRONICS.md`](electronics/ELECTRONICS.md). Cover: [`cover/COVER.md`](cover/COVER.md).

<p align="center">
  <img src="docs/img/electronics.jpg" width="100%" alt="Exploded render of the electronics and cover">
</p>
</details>

<details>
<summary>Spares and earlier layout</summary>

`cad/stl/spares/` holds repair parts drawn when a part broke on the bench: a clip-together two-half ring, a bayonet wheel, a click-on frame and a wheel keeper band. Each has notes alongside it; not all are tested. Their export scripts can run an external mesh checker if `MESH_CHECK_SCRIPT` points to one, and skip that step otherwise.

`cad/old_spur_stage/` is the single-stage spur layout this design replaced. It is complete but was never printed.

The labelled exploded figures come from `cad/exploded_figures.py` and `cad/exploded_labels.py` (Blender, then PIL); the showcase cut is assembled by `video/filmcraft_build.py`.
</details>

## Licence

MIT. See [LICENSE](LICENSE).

Paing Hein Htet, London, 2026 · [paingheinhtet.com](https://paingheinhtet.com)
