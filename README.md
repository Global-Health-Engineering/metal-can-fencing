# metal-can-fencing

# Aluminium Can Wire Prototype
**Semester Projects at Global Health Engineering, ETH Zürich**

This repository contains a purely mechanical, hand-operated machine that turns waste aluminium cans into wire for fencing, together with its build documentation and test data. The goal is a low-cost way for smallholder farmers in Malawi to protect their crops from free-roaming goats, using cans that are collected but not recycled locally (for example in Cape Maclear).

<p align="center">
  <img src="media/v2/photos/machine/IMG_7099.jpeg" alt="Improved can-to-wire prototype on a wooden baseplate" width="700">
</p>

## Contents

- [Key facts](#key-facts)
- [What's new in version 2](#whats-new-in-version-2)
- [Building the machine](#building-the-machine)
- [Using the machine](#using-the-machine)
- [Testing](#testing)
- [Repository structure](#repository-structure)
- [Authors](#authors)

---

## Key Facts

| | |
|---|---|
| Wire per can | up to 1.5 m |
| Time per can | about 5 min |
| Power | none, fully hand-operated |
| Can sizes | different sizes work, only the top and bottom slicers need adjusting |
| Material | 22 printed parts (PLA), standard screws, a wooden baseboard, rotary blades |
| Breaking load | wire up to 8.5 kg, joints (the weak point) about 2 kg on average, see [Testing](#testing) |

---

## What's New in Version 2

- **Joining by machine:** wire segments from single cans are joined by twisting both wires together while the machine spins, then folding in and pressing the ends. Only a few steps are done by hand.
- **Stronger machine:** the frame is stronger and the machine turns more smoothly.
- **Easier to build:** parts were redesigned to be easier to print, mount and assemble, so several prototypes can be built for field tests.
- **Dented cans:** a dent remover part pushes out dents before processing. Cracked cans still cannot be used.
- **User guide:** a complete guide with part list, print settings, can preparation, assembly, maintenance, safety and step-by-step use.

---

## Building the Machine

Everything needed is in the **[User Guide](docs/User_Guide.pdf)**:

1. **Parts:** all printed parts and all non-printed parts (screws, bolts, blades, baseboard) with quantities and sources
2. **Print settings:** the settings of the 3MF project (0.16 mm layer height, 2 walls, 15 % grid infill, tree supports, PLA)
3. **Can preparation:** clean, dry and undented cans
4. **Assembly, maintenance and safety**
5. **Use:** step by step

Quick start:

1. Open `hardware/v2/wire_fencing.3mf` in [Bambu Studio](https://bambulab.com/en/download/studio) (free) and print the four plates. Other printers work too: select your printer and keep the settings.
2. Buy the non-printed parts listed in the user guide.
3. Follow the assembly steps in the user guide or the assembly video.

The CAD model of the prototype is also available in Onshape: **[Main Prototype CAD](https://cad.onshape.com/documents/f859a49d926e1369c36e90e1/w/a44f104b350c61edd1ce9a81/e/e59c3610a8e270d93169b7d7?renderMode=0&uiState=6b247242b4250c155ddba3e3)**

---

## Using the Machine

<p align="center">
  <img src="media/v2/photos/machine/Cans_comparison_marked.png" alt="Four cans: a crushed and a badly dented can marked with red crosses, a slightly dented and an undamaged can marked with green checks" width="600">
  <br>
  <em>Crushed or badly dented cans cannot be used. Slightly dented cans work once straightened.</em>
</p>

1. **Open the can:** clamp it, mount it on the spinner, cut off bottom and top.
2. **Cut the strip into wire:** cut a notch, pull the strip through the knife into the coil, spin.
3. **Twist and join the wire:** pull the flat end of the last wire through the axle, hold both wires together, spin, fold in the ends and press, keep the wire straight while winding it up.

Videos:

- **[How to use the machine](https://youtu.be/ZKW1JeBkEa0)**
- **[How to build the machine](https://youtu.be/d8tD2PGgNf0)**

---

## Testing

### Method

Wire samples were hung between two 3D-printed clamps. A bucket below was filled with water until the sample broke, and the bucket was weighed. 29 samples were tested: 23 machine-made joints clamped on the wire, 2 joints clamped directly at the joint, 3 continuous wires without a joint (from the same cans as three of the joint samples) and 1 hand-tied knot for reference.

<p align="center">
  <img src="media/v2/photos/testing/IMG_6964.jpeg" alt="Load test setup with a wire sample between two clamps and a water bucket below" width="250">
  <img src="media/v2/photos/testing/IMG_6969.jpeg" alt="Broken wire samples in the clamps after testing" width="250">
  <img src="media/v2/photos/testing/IMG_6977.jpeg" alt="More broken wire samples in the clamps after testing" width="250">
</p>

### Results

| Sample | n | Mean | Median | Standard deviation |
|---|---|---|---|---|
| Joint, clamped at the wire | 23 | 2.1 kg | 2.0 kg | 0.9 kg |
| Joint, clamped at the joint | 2 | 3.8 kg | 3.8 kg | 1.8 kg |
| Wire without joint | 3 | 6.5 kg | 6.8 kg | 2.1 kg |

<p align="center">
  <img src="media/v2/photos/testing/plot1.png" alt="Bar chart of average breaking load: joint clamped at the wire 2.1 kg, joint clamped at the joint 3.8 kg, wire without joint 6.5 kg" width="600">
  <br>
  <img src="media/v2/photos/testing/plot2.png" alt="Histogram of 23 joint tests: most broke between 1 and 2 kg, one held between 4.5 and 5 kg" width="600">
</p>

- A joint holds about **30 %** of the load of wire from the same can (n = 3).
- Most joints broke between 1 and 2 kg, the strongest held almost 5 kg.
- The results vary a lot: strength depends on how well the wire and joint are made and on the can type, since cans have different wall thicknesses.

### Limitations

- Simple test setup: the load includes the bucket, and the loading rate was not controlled.
- Small groups for the comparison samples (2 and 3 tests).
- Breaking load only, no tensile strength in MPa (the cross-section of the twisted strip is not well defined).

---

## Repository Structure

```
├── docs/
│   ├── zanggerf_proposal.pdf       # Research proposal of the first project
│   ├── hdangel_proposal.pdf        # Research proposal of the second project
│   ├── User_Guide.pdf              # User guide: parts, printing, assembly, use
│   ├── Baseplate_Drawing.pdf       # Drilling template for the baseplate (print on A3 at 100 %)
│   └── parameter_testing.xlsx      # Can dimensions, wire types, parameters (v1) and joint tests (v2)
│
├── hardware/
│   ├── v1/                         # First prototype (Fabian Zangger), .stl files by module
│   │   ├── non_print_parts/        # Parts to be bought or manufactured, not printed
│   │   ├── opener/
│   │   ├── slicer/
│   │   ├── transmission/
│   │   └── twister/
│   └── v2/                         # Second prototype
│       ├── wire_fencing.3mf        # Bambu Studio project with all printed parts and settings
│       ├── can_straightener.3mf    # Dent remover for dented cans
│       ├── axes_and_mounts/        # .stl files, sorted by module
│       ├── baseplate/
│       ├── can_opener/
│       ├── gears/
│       ├── press/
│       ├── slicer/
│       ├── spool_winder/
│       └── wire_twister/
│
├── media/
│   ├── v1/
│   │   └── photos/                 # Photos of the first prototype and wire types
│   └── v2/
│       ├── photos/
│       │   ├── machine/            # Photos of the second prototype
│       │   ├── samples/            # Wire and joint samples
│       │   └── testing/            # Load tests and result plots
│       └── videos/
│
└── README.md
```

---

## Authors

- **Fabian Zangger:** first prototype
- **Hanna Dangel:** version 2, joining method, load tests and user guide (2026)

Supervised by Prof. Dr. Elizabeth Tilley and Dr. Jakub Tkaczuk, Global Health Engineering, ETH Zürich.
