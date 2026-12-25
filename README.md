<div align="center">

# The Solder Fume Extractor
### *A quiet, repairable fume extractor for the solder bench — built to last, not to be replaced*

<img src="Pictures/Stand_and_Extractor.png" alt="The stand, the solder fume extractor, and the extractor on its stand" width="720"/>

[![Blog](https://img.shields.io/badge/Build%20Guide-ro--h--bots-FF5722?style=for-the-badge&logo=blogger&logoColor=white)](https://ro-h-bots.blogspot.com/2026/06/solder-fume-extractor.html)
[![YouTube](https://img.shields.io/badge/See%20it%20run-YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://youtube.com/playlist?list=PLKhtuBjjb288&si=3WGMQpyZcZBi5XoU)
[![Onshape](https://img.shields.io/badge/Open%20in-Onshape-0A6EB4?style=for-the-badge&logo=onshape&logoColor=white)](https://cad.onshape.com/documents/689eae8832c9e5b358a0d865/w/9aa0592dbbfb7a2392f03be2/e/a9e0088fc2e3c62d244e5f8b?renderMode=0&uiState=6b2bbf59b7b009fb2a6a38b5)

[![Instagram](https://img.shields.io/badge/@ro__h__bots-Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/ro_h_bots)
[![MakerWorld](https://img.shields.io/badge/Download%20on-MakerWorld-00AE42?style=for-the-badge&logo=bambulab&logoColor=white)](https://makerworld.com/en/models/3489246-solder-fume-extractor-built-like-a-tank)

![ESP32](https://img.shields.io/badge/MCU-ESP32-E7352C?style=flat-square&logo=espressif&logoColor=white)
![Arduino](https://img.shields.io/badge/Firmware-Arduino-00878F?style=flat-square&logo=arduino&logoColor=white)
![Blender and Onshape](https://img.shields.io/badge/CAD-Blender%20%2B%20Onshape-F5792A?style=flat-square&logo=blender&logoColor=white)
[![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey.svg?style=flat-square)](http://creativecommons.org/licenses/by-nc-sa/4.0/)

</div>

---

> [!NOTE]
> Claude was used for repo organization. A human made this device.

## Overview

A desktop fume extractor designed for my own solder table, because the commercial ones all seemed to be built with planned obsolescence in mind.

An **Arctic P14 Pro** PWM fan pulls fumes through a **carbon filter**. Fan speed is set with a **multi-turn precision potentiometer**, read by an **ESP32** that drives the fan at a silent **25 kHz PWM**. The filter cover is **magnetic** and snaps into place, so swapping the filter takes a few seconds and no tools.

---

## Features

- **Tool-free filter swaps** — the magnetic cover snaps on and off in seconds
- **Fine speed control** with a multi-turn precision pot
- **25 kHz PWM** — above human hearing, so no fan whine; never drops below 6 % duty, so the fan keeps turning
- **Custom grills on both sides** of the fan keep fingers and filter material out of the blades
- **One-piece main body** with embedded nuts and magnets
- Metal washers on the sides protect the plastic where the stand clamps on

---

## Gallery

<div align="center">

### Solder fume extractor

**The real thing**

| Front | Filter cover off | Fan, filter taken out |
| :---: | :---: | :---: |
| <img src="Pictures/Real%20Pictures/Solder%20Fume%20Extractor/Front.jpg" width="260"/> | <img src="Pictures/Real%20Pictures/Solder%20Fume%20Extractor/Magnetic_Filter_Cover_Off.png" width="260"/> | <img src="Pictures/Real%20Pictures/Solder%20Fume%20Extractor/Fan_with_Filter_Removed.png" width="260"/> |

| Controls and DC plug | Back | Inside the housing |
| :---: | :---: | :---: |
| <img src="Pictures/Real%20Pictures/Solder%20Fume%20Extractor/Controls_and_DC_Plug.png" width="260"/> | <img src="Pictures/Real%20Pictures/Solder%20Fume%20Extractor/Back.png" width="260"/> | <img src="Pictures/Real%20Pictures/Solder%20Fume%20Extractor/Electronics_Housing_Inside.jpg" width="260"/> |

**In CAD**

| With hardware | Without hardware | Electronics panel |
| :---: | :---: | :---: |
| <img src="Pictures/With%20Hardware/Assemblies/Sub-Assemblies/SubAssembly_Extractor_WithHardware.png" width="260"/> | <img src="Pictures/Without%20Hardware/Assemblies/Sub-Assemblies/SubAssembly_Extractor_WithoutHardware.png" width="260"/> | <img src="Pictures/With%20Hardware/Assemblies/Sub-Sub-Assemblies/Solder%20Fume%20Extractor/Electronics_Panel_with_Controls.png" width="260"/> |

| Main body, see-through | Filter cover, see-through | Back plate |
| :---: | :---: | :---: |
| <img src="Pictures/With%20Hardware/Assemblies/Sub-Sub-Assemblies/Solder%20Fume%20Extractor/Main_Body_with_Nuts_and_Magnets.png" width="260"/> | <img src="Pictures/With%20Hardware/Assemblies/Sub-Sub-Assemblies/Solder%20Fume%20Extractor/Filter_Cover_with_Magnets.png" width="260"/> | <img src="Pictures/With%20Hardware/Assemblies/Sub-Sub-Assemblies/Solder%20Fume%20Extractor/Back_Plate_with_Screws.png" width="260"/> |

### Stand

**The real thing**

| Finished, on its stand | Bottom plate on, 20 screws in |
| :---: | :---: |
| <a href="Pictures/Real%20Pictures/Stand/Finished_Extractor_on_Stand.jpg"><img src="Pictures/Real%20Pictures/Stand/Gallery/Finished_Extractor_on_Stand.jpg" alt="The finished solder fume extractor on its stand: white extractor and bearing holder, yellow U bracket and base, black cover ring" width="403"/></a> | <a href="Pictures/Real%20Pictures/Stand/Bottom_Plate_with_Screws.jpg"><img src="Pictures/Real%20Pictures/Stand/Gallery/Bottom_Plate_with_Screws.jpg" alt="The stand upside down, with the black bottom plate on and all 20 countersunk screws in it" width="403"/></a> |

| On the bracket and swivel | Base at the pause, nuts in | Base on, bottom plate next |
| :---: | :---: | :---: |
| <a href="Pictures/Real%20Pictures/Stand/Extractor_on_Bracket_and_Swivel.jpg"><img src="Pictures/Real%20Pictures/Stand/Gallery/Extractor_on_Bracket_and_Swivel.jpg" alt="The extractor in the yellow U bracket, on the white bearing holder with its black cover ring" width="260"/></a> | <a href="Pictures/Real%20Pictures/Stand/Stand_Base_Nuts_at_Print_Pause.jpg"><img src="Pictures/Real%20Pictures/Stand/Gallery/Stand_Base_Nuts_at_Print_Pause.jpg" alt="The stand base on the print bed, with the M3 nuts in their open pockets" width="260"/></a> | <a href="Pictures/Real%20Pictures/Stand/Stand_Base_and_Bottom_Plate.jpg"><img src="Pictures/Real%20Pictures/Stand/Gallery/Stand_Base_and_Bottom_Plate.jpg" alt="The stand upside down with the base screwed on, and the black bottom plate and its screws next to it" width="260"/></a> |

| Side knobs and swivel parts, before assembly |
| :---: |
| <a href="Pictures/Real%20Pictures/Stand/Swivel_and_Knob_Parts.jpg"><img src="Pictures/Real%20Pictures/Stand/Gallery/Swivel_and_Knob_Parts.jpg" alt="From left to right: two side knobs with M8 bolts, bearing stopper, bearing shaft with four screws, bearing top plate with its screws, 6005 bearing and bearing holder" width="834"/></a> |

| Holder, bearing, cover ring | Bearing shaft and stopper | 6005 bearing |
| :---: | :---: | :---: |
| <a href="Pictures/Real%20Pictures/Stand/Bearing_Holder_with_Bearing_and_Cover_Ring.jpg"><img src="Pictures/Real%20Pictures/Stand/Gallery/Bearing_Holder_with_Bearing_and_Cover_Ring.jpg" alt="The bearing going into the bearing holder, with the black cover ring around the bottom edge" width="260"/></a> | <a href="Pictures/Real%20Pictures/Stand/Bearing_Shaft_and_Stopper.jpg"><img src="Pictures/Real%20Pictures/Stand/Gallery/Bearing_Shaft_and_Stopper.jpg" alt="The bearing shaft with its four screws and the bearing stopper with its four nuts, in one hand" width="260"/></a> | <a href="Pictures/Real%20Pictures/Stand/Bearing_6005.jpg"><img src="Pictures/Real%20Pictures/Stand/Gallery/Bearing_6005.jpg" alt="The 6005 ball bearing, held up close" width="260"/></a> |

| U bracket | Side knobs with M8 bolts | Side knob, up close |
| :---: | :---: | :---: |
| <a href="Pictures/Real%20Pictures/Stand/U_Bracket.jpg"><img src="Pictures/Real%20Pictures/Stand/Gallery/U_Bracket.jpg" alt="The yellow U bracket, held in one hand" width="260"/></a> | <a href="Pictures/Real%20Pictures/Stand/Side_Knobs.jpg"><img src="Pictures/Real%20Pictures/Stand/Gallery/Side_Knobs.jpg" alt="Two side knobs, one showing the hex pocket and one the M8 bolt" width="260"/></a> | <a href="Pictures/Real%20Pictures/Stand/Side_Knob_Close_Up.jpg"><img src="Pictures/Real%20Pictures/Stand/Gallery/Side_Knob_Close_Up.jpg" alt="One side knob with the M8 bolt pointing down" width="260"/></a> |

**In CAD**

| Extractor on the stand | The stand |
| :---: | :---: |
| <img src="Pictures/With%20Hardware/Assemblies/Assembly_Solder_Fume_Extractor_WithHardware.png" width="403"/> | <img src="Pictures/With%20Hardware/Assemblies/Sub-Assemblies/SubAssembly_Stand_WithHardware.png" width="403"/> |

| Swivel, cut open | Bracket and side knobs | Base, see-through |
| :---: | :---: | :---: |
| <img src="Pictures/With%20Hardware/Assemblies/Sub-Sub-Assemblies/Stand/Swivel_with_Bearing_and_Nuts.png" width="260"/> | <img src="Pictures/With%20Hardware/Assemblies/Sub-Sub-Assemblies/Stand/U_Bracket_with_Knobs_and_Bolts.png" width="260"/> | <img src="Pictures/With%20Hardware/Assemblies/Sub-Sub-Assemblies/Stand/Base_with_Nuts_and_Screws.png" width="260"/> |

Every part and assembly has a render with the same name as its STEP file, in the same folders, under [`Pictures`](Pictures).

*Want to spin these around? The blog post has interactive 3D viewers, and the models are in [`CAD/GLTF Files`](CAD/GLTF%20Files).*

</div>

---

## Instructions

For the full write-up, interactive 3D models and a video of the real thing, head to the official blog post:
[The Solder Fume Extractor Guide](https://ro-h-bots.blogspot.com/2026/06/solder-fume-extractor.html)

> [!NOTE]
> The stand is finished. Concept 2, simpler and less intrusive, is the final design. The older Concept 1 is kept in `CAD/Legacy Stuff/Stand Concept 1/`.

---

## Bill of Materials (BOM)

### Printed parts

<div align="center">
<img src="Pictures/Exploded_Parts.png" alt="Exploded view of the extractor and the stand. Every printed part is named, with a short note on what it does." width="900"/>
</div>

Every name in the picture is also the name of its STEP and STL file.

| Extractor part | Qty | What it does | Files |
| :--- | :---: | :--- | :---: |
| Main_Body | 1 | Holds the fan and filter, with nuts and magnets embedded | [STEP](CAD/Step%20Files/Without%20Hardware/Parts/Solder%20Fume%20Extractor/Main_Body.step) · [STL](CAD/STL%20Files/Solder%20Fume%20Extractor/Main_Body.stl) |
| Filter_Cover | 1 | Magnetic front grille, snaps on and off | [STEP](CAD/Step%20Files/Without%20Hardware/Parts/Solder%20Fume%20Extractor/Filter_Cover.step) · [STL](CAD/STL%20Files/Solder%20Fume%20Extractor/Filter_Cover.stl) |
| Back_Plate | 1 | Rear grille over the fan | [STEP](CAD/Step%20Files/Without%20Hardware/Parts/Solder%20Fume%20Extractor/Back_Plate.step) · [STL](CAD/STL%20Files/Solder%20Fume%20Extractor/Back_Plate.stl) |
| Electronics_Housing | 1 | Holds the ESP32, dial, switch, LED and DC jack | [STEP](CAD/Step%20Files/Without%20Hardware/Parts/Solder%20Fume%20Extractor/Electronics_Housing.step) · [STL](CAD/STL%20Files/Solder%20Fume%20Extractor/Electronics_Housing.stl) |
| Pot_Knob | 1 | Sets the fan speed | [STEP](CAD/Step%20Files/Without%20Hardware/Parts/Solder%20Fume%20Extractor/Pot_Knob.step) · [STL](CAD/STL%20Files/Solder%20Fume%20Extractor/Pot_Knob.stl) |
| Print_Helper_M3_Nut | 14 | 0.2 mm disc over each M3 nut in the main body | [STEP](CAD/Step%20Files/Without%20Hardware/Parts/Solder%20Fume%20Extractor/Print_Helper_M3_Nut.step) · [STL](CAD/STL%20Files/Solder%20Fume%20Extractor/Print_Helper_M3_Nut.stl) |

| Stand part | Qty | What it does | Files |
| :--- | :---: | :--- | :---: |
| U_Bracket | 1 | Carries the extractor | [STEP](CAD/Step%20Files/Without%20Hardware/Parts/Stand/U_Bracket.step) · [STL](CAD/STL%20Files/Stand/U_Bracket.stl) |
| Side_Knob | 2 | Tighten to hold the tilt | [STEP](CAD/Step%20Files/Without%20Hardware/Parts/Stand/Side_Knob.step) · [STL](CAD/STL%20Files/Stand/Side_Knob.stl) |
| Bearing_Shaft | 1 | Joins the bracket to the bearing | [STEP](CAD/Step%20Files/Without%20Hardware/Parts/Stand/Bearing_Shaft.step) · [STL](CAD/STL%20Files/Stand/Bearing_Shaft.stl) |
| Bearing_Top_Plate | 1 | Clamps the bearing's outer ring | [STEP](CAD/Step%20Files/Without%20Hardware/Parts/Stand/Bearing_Top_Plate.step) · [STL](CAD/STL%20Files/Stand/Bearing_Top_Plate.stl) |
| Bearing_Stopper | 1 | Clamps the bearing's inner ring | [STEP](CAD/Step%20Files/Without%20Hardware/Parts/Stand/Bearing_Stopper.step) · [STL](CAD/STL%20Files/Stand/Bearing_Stopper.stl) |
| Bearing_Holder | 1 | Houses the 6005 bearing | [STEP](CAD/Step%20Files/Without%20Hardware/Parts/Stand/Bearing_Holder.step) · [STL](CAD/STL%20Files/Stand/Bearing_Holder.stl) |
| Bearing_Holder_Cover_Ring | 1 | Hides any warp at the edge of the bearing holder | [STEP](CAD/Step%20Files/Without%20Hardware/Parts/Stand/Bearing_Holder_Cover_Ring.step) · [STL](CAD/STL%20Files/Stand/Bearing_Holder_Cover_Ring.stl) |
| Stand_Base | 1 | Foot of the stand | [STEP](CAD/Step%20Files/Without%20Hardware/Parts/Stand/Stand_Base.step) · [STL](CAD/STL%20Files/Stand/Stand_Base.stl) |
| Stand_Bottom_Plate | 1 | Closes the base underneath | [STEP](CAD/Step%20Files/Without%20Hardware/Parts/Stand/Stand_Bottom_Plate.step) · [STL](CAD/STL%20Files/Stand/Stand_Bottom_Plate.stl) |
| Print_Helper_M3_Nut | 26 | 0.2 mm disc over each M3 nut, 20 in the base and 6 in the bearing holder | [STEP](CAD/Step%20Files/Without%20Hardware/Parts/Stand/Print_Helper_M3_Nut.step) · [STL](CAD/STL%20Files/Stand/Print_Helper_M3_Nut.stl) |
| Print_Helper_M4_Nut | 5 | 0.2 mm disc over each M4 nut in the bearing holder | [STEP](CAD/Step%20Files/Without%20Hardware/Parts/Stand/Print_Helper_M4_Nut.step) · [STL](CAD/STL%20Files/Stand/Print_Helper_M4_Nut.stl) |

> [!TIP]
> The magnets, the M3 nuts in the main body and base, and all the nuts in the bearing holder are embedded: pause the print, drop them in, carry on. Every pause height is in [Printing and Assembly](CAD/STL%20Files/README.md). A print helper disc goes on top of each embedded nut: dab it lightly with B7000 glue just before seating it. The M8 nuts slot in from inside the finished main body.

### Hardware

All screws and nuts are stainless steel 304.

| Item | Extractor | Stand | Total | Where it goes |
| :--- | :---: | :---: | :---: | :--- |
| M3 x 8 mm Allen screw | 8 | | **8** | Electronics housing to main body |
| M3 x 10 mm Allen screw | 14 | | **14** | Back plate to main body |
| M3 x 25 mm Allen screw | | 4 | **4** | U bracket, through the shaft, into the stopper |
| M3 x 8 mm countersunk screw | | 26 | **26** | 6 in the bearing top plate, 20 in the bottom plate |
| M4 x 20 mm Allen screw | | 5 | **5** | Base to bearing holder |
| M8 x 30 mm hex bolt | | 2 | **2** | One through each side knob |
| M3 nut | 14 | 30 | **44** | 14 main body, 20 base, 6 bearing holder, 4 stopper |
| M4 lock nut | | 5 | **5** | Bearing holder |
| M8 nut | 2 | | **2** | Main body, one per side, for the side knob bolts |
| M8 washer | 2 | | **2** | Super-glued to the sides, protects the plastic |
| M4 washer | | 5 | **5** | Under the heads of the M4 x 20 screws |
| 6005 ball bearing, 25 x 47 x 12 mm | | 1 | **1** | Bearing holder |
| Neodymium magnet, 4 x 4 mm | 30 | | **30** | Main body |
| Neodymium magnet, 4 x 1.5 mm | 30 | | **30** | Filter cover |

### Electronics and airflow

| Quantity | Item Description | Link |
| :---: | :--- | :---: |
| **1x** | Arctic P14 Pro PWM fan | [Arctic](https://www.arctic.de/en/P14-Pro/ACFAN00313A) |
| **1x** | Carbon filter, 130 x 130 x 10 mm | |
| **1x** | Seeed Studio XIAO ESP32C3 board | [Seeed Studio](https://www.seeedstudio.com/Seeed-XIAO-ESP32C3-p-5431.html) |
| **1x** | Buck converter, 12 V to 5 V, for the XIAO *(SparkFun BabyBuck 5 V, COM-21256, with the AP63357 chip)* | [Datasheet](Electronics%20and%20Program/Buck%20Converter%20SparkFun%20BabyBuck%205V/Datasheet%20AP63357.pdf) · [All files](Electronics%20and%20Program/Buck%20Converter%20SparkFun%20BabyBuck%205V) |
| **1x** | Multi-turn precision potentiometer *(Bourns 3590S-2-102L, 1 kΩ)* | [Datasheet](Documentations/Potentiometer%203590S-2-102L.pdf) |
| **1x** | Power switch, ON-OFF-ON toggle *(RS PRO 206-6998, Distrelec 304-18-536; a plain ON-OFF one works too)* | [Datasheet](Documentations/Power%20Switch%20RS%20PRO%20206-6998.pdf) |
| **1x** | DC barrel jack, 5.5 x 2.5 mm | [Drawing](Documentations/dc_jack_5d5_2d5.jpg) |
| **1x** | 12 mm panel LED, yellow, 10-24 V | |
| **1x** | 12 V DC adapter, 1 A or more, 5.5 x 2.5 mm plug | |

---

## Printing & Assembly

The extractor prints in PETG and the stand in PLA, both with 0.2 mm layers. The settings, every pause and the build itself, step by step, are in **[Printing and Assembly](CAD/STL%20Files/README.md)**. There are also Bambu Studio projects with all plates in one file: the extractor for the [A1 mini](CAD/3MF%20Files/Solder%20Fume%20Extractor/SolderFumeExtractor_AllPlates_a1mini.3mf) or the [A2L](CAD/3MF%20Files/Solder%20Fume%20Extractor/SolderFumeExtractor_AllPlates_a2l.3mf), and the stand for the [A2L](CAD/3MF%20Files/Stand/SolderFumeExtractor_Stand_AllPlates_a2l.3mf).

---

## Wiring & Firmware

The insides are deliberately simple: a fan, a dial and a switch around a XIAO ESP32C3, all running from one 12 V adapter.

**[Electronics and Program](Electronics%20and%20Program/README.md)** has the wiring diagram, the parts, where the boards go, how to load the sketch, and what to check if something doesn't work.

| Signal | XIAO pin | In the sketch | Notes |
| :--- | :---: | :---: | :--- |
| Fan PWM | `D5` | `GPIO 7` | 25 kHz, 8-bit resolution |
| Potentiometer wiper | `D0` | `GPIO 2` | 12-bit ADC, 11 dB attenuation |

The sketch lives in [`Electronics and Program/Solder_Fume_Extractor_Speed_Controller/`](Electronics%20and%20Program/Solder_Fume_Extractor_Speed_Controller). It maps the pot reading to a fan duty cycle between **6 % and 100 %**, updating every 100 ms.

> [!IMPORTANT]
> The sketch uses the `ledcAttach()` API, so it needs **Arduino-ESP32 core 3.x** or newer.

---

## Repository Structure

```
Solder-Fume-Extractor/
├── CAD/
│   ├── Step Files/
│   │   ├── With Hardware/
│   │   │   ├── Assemblies/            # Full assembly
│   │   │   │   ├── Sub-Assemblies/        # Extractor, Stand
│   │   │   │   └── Sub-Sub-Assemblies/    # Each printed part with its own hardware
│   │   │   ├── Parts/                 # Solder Fume Extractor/, Stand/
│   │   │   └── Hardware/              # Bearings, electronics, fasteners, filter, magnets
│   │   └── Without Hardware/          # Same layout, printed parts only
│   ├── STL Files/                     # Files to print, with the printing and assembly guide
│   ├── 3MF Files/                     # Bambu Studio projects for the A1 mini and the A2L
│   ├── GLTF Files/                    # Animated 3D models for the web, with a preview page
│   ├── Blender Project/               # Full assembly, exploded view
│   └── Legacy Stuff/                  # Older native part files and web models, Stand Concept 1, the old nut mask
├── Pictures/
│   ├── With Hardware/                 # A render of every STEP file, same folders as Step Files
│   ├── Without Hardware/
│   ├── Hardware CrossSections/        # Every joint cut open and labelled
│   ├── Real Pictures/                 # Photos: Solder Fume Extractor/, Stand/
│   └── Legacy Stuff/                  # Older renders
├── Documentations/                    # Datasheets for the potentiometer and the switch, DC jack drawing
├── Electronics and Program/
│   ├── README.md                      # Parts, wiring, where the boards go, loading the sketch
│   ├── Wiring_Diagram.png
│   ├── Boards_in_Housing.png
│   ├── Buck Converter SparkFun BabyBuck 5V/      # Datasheet, schematic, dimensions, KiCad project
│   └── Solder_Fume_Extractor_Speed_Controller/   # Arduino sketch
├── LICENSE
└── README.md
```

---

## Connect With Me
* **Blog:** [ro-h-bots.blogspot.com](https://ro-h-bots.blogspot.com/)
* **Insta:** [@ro_h_bots](https://www.instagram.com/ro_h_bots?igsh=cDNkcnNpYnB5aWR1)

---

## License

[![CC BY-NC-SA 4.0][cc-by-nc-sa-shield]][cc-by-nc-sa]

This work is licensed under a [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License][cc-by-nc-sa].

The SparkFun BabyBuck files in `Electronics and Program/` keep SparkFun's own license, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).

[![CC BY-NC-SA 4.0][cc-by-nc-sa-image]][cc-by-nc-sa]

[cc-by-nc-sa]: http://creativecommons.org/licenses/by-nc-sa/4.0/
[cc-by-nc-sa-image]: https://licensebuttons.net/l/by-nc-sa/4.0/88x31.png
[cc-by-nc-sa-shield]: https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey.svg

<div align="center">

Made with love by **RolandThsive ([@RolandThsive](https://github.com/RolandThsive))**

</div>
