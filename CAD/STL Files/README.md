# Printing and Assembly

From the files in this folder to a finished extractor on its stand: what to print, where to pause, and how it all goes together.

[Back to the main README](../../README.md) · [Parts and hardware list](../../README.md#bill-of-materials-bom) · [Electronics and Program](../../Electronics%20and%20Program/README.md)

---

## What to print

The extractor was printed in PETG on a Bambu Lab A1 mini. The stand is PLA, and its big parts were printed on a Bambu Lab A2L. Everything uses 0.2 mm layers and a 0.4 mm nozzle.

**Bambu Studio:** these projects already have the settings, supports and pauses. Open them as a project. If you only import the geometry, all of that is gone.

| | Bambu Lab A1 mini | Bambu Lab A2L |
| :--- | :--- | :--- |
| Extractor, all 6 plates | [SolderFumeExtractor_AllPlates_a1mini.3mf](../3MF%20Files/Solder%20Fume%20Extractor/SolderFumeExtractor_AllPlates_a1mini.3mf) | [SolderFumeExtractor_AllPlates_a2l.3mf](../3MF%20Files/Solder%20Fume%20Extractor/SolderFumeExtractor_AllPlates_a2l.3mf) |
| Stand, all 7 plates | Too big for its bed | [SolderFumeExtractor_Stand_AllPlates_a2l.3mf](../3MF%20Files/Stand/SolderFumeExtractor_Stand_AllPlates_a2l.3mf) |
| Single parts | [Extractor](../3MF%20Files/Solder%20Fume%20Extractor) | [Stand](../3MF%20Files/Stand) |

**Any other slicer:** use the STLs. They already lie the right way on the bed, so don't turn them. The pause heights depend on it.

### Solder fume extractor

| Part | Qty | Size on the bed | Walls, infill | Supports | Weight | Files |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Main_Body | 1 | 171 x 151 x 47 mm | 3, 100 % | Yes | 365 g | [STL](Solder%20Fume%20Extractor/Main_Body.stl) · [3MF](../3MF%20Files/Solder%20Fume%20Extractor/Main_Body.3mf) |
| Filter_Cover | 1 | 171 x 151 x 5 mm | 3, 100 % | No | 43 g | [STL](Solder%20Fume%20Extractor/Filter_Cover.stl) · [3MF](../3MF%20Files/Solder%20Fume%20Extractor/Filter_Cover.3mf) |
| Back_Plate | 1 | 173 x 151 x 6 mm | 3, 100 % | No | 88 g | [STL](Solder%20Fume%20Extractor/Back_Plate.stl) · [3MF](../3MF%20Files/Solder%20Fume%20Extractor/Back_Plate.3mf) |
| Electronics_Housing | 1 | 160 x 40 x 47 mm | 3, 100 % | Yes | 88 g | [STL](Solder%20Fume%20Extractor/Electronics_Housing.stl) · [3MF](../3MF%20Files/Solder%20Fume%20Extractor/Electronics_Housing.3mf) |
| Pot_Knob | 1 | 24 x 24 x 18 mm | 2, 15 % | No | under 9 g | [STL](Solder%20Fume%20Extractor/Pot_Knob.stl) · [3MF](../3MF%20Files/Solder%20Fume%20Extractor/Pot_Knob.3mf) |
| Print_Helper_M3_Nut | 14 | 10 x 10 x 0.2 mm | one layer | No | | [STL](Solder%20Fume%20Extractor/Print_Helper_M3_Nut.stl) · [3MF](../3MF%20Files/Solder%20Fume%20Extractor/Print_Helper_M3_Nut.3mf) |

That's about 590 g of PETG, plus supports. For the main body, support from the bed only and keep it off the rim, where the magnet pockets are.

In both all plates files, the print helpers are on plate 1. Print them first, because the main body needs 14 of them at its second pause. There are 42 on the plate, so the 26 for the stand are covered too, with 2 spare.

### Stand

| Part | Qty | Size on the bed | Walls, infill | Supports | Weight | Files |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Stand_Base | 1 | 240 x 120 x 25 mm | 4, 100 % | No | 212 g | [STL](Stand/Stand_Base.stl) · [3MF](../3MF%20Files/Stand/Stand_Base.3mf) |
| Stand_Bottom_Plate | 1 | 240 x 120 x 2.4 mm | 3, 100 % | No | 84 g | [STL](Stand/Stand_Bottom_Plate.stl) · [3MF](../3MF%20Files/Stand/Stand_Bottom_Plate.3mf) |
| U_Bracket | 1 | 195 x 181 x 40 mm | 3, 100 % | Yes, tree | 250 g | [STL](Stand/U_Bracket.stl) · [3MF](../3MF%20Files/Stand/U_Bracket.3mf) |
| Bearing_Holder | 1 | 100 x 100 x 40 mm | 5, 100 % | No | 275 g | [STL](Stand/Bearing_Holder.stl) · [3MF](../3MF%20Files/Stand/Bearing_Holder.3mf) |
| Bearing_Holder_Cover_Ring | 1 | 110 x 110 x 6 mm | 3, 100 % | No | 12 g | [STL](Stand/Bearing_Holder_Cover_Ring.stl) · [3MF](../3MF%20Files/Stand/Bearing_Holder_Cover_Ring.3mf) |
| Bearing_Shaft | 1 | 33 x 33 x 16 mm | 3, 100 % | No | 11 g | [STL](Stand/Bearing_Shaft.stl) · [3MF](../3MF%20Files/Stand/Bearing_Shaft.3mf) |
| Bearing_Stopper | 1 | 33 x 33 x 4 mm | 3, 100 % | No | 4 g | [STL](Stand/Bearing_Stopper.stl) · [3MF](../3MF%20Files/Stand/Bearing_Stopper.3mf) |
| Bearing_Top_Plate | 1 | 80 x 80 x 3 mm | 3, 100 % | No | 13 g | [STL](Stand/Bearing_Top_Plate.stl) · [3MF](../3MF%20Files/Stand/Bearing_Top_Plate.3mf) |
| Side_Knob | 2 | 35 x 35 x 20 mm | 3, 100 % | No | 19 g each | [STL](Stand/Side_Knob.stl) · [3MF](../3MF%20Files/Stand/Side_Knob.3mf) |
| Print_Helper_M3_Nut | 26 | 10 x 10 x 0.2 mm | one layer | No | | [STL](Stand/Print_Helper_M3_Nut.stl) · [3MF](../3MF%20Files/Stand/Print_Helper_M3_Nut.3mf) |
| Print_Helper_M4_Nut | 5 | 12 x 12 x 0.2 mm | one layer | No | | [STL](Stand/Print_Helper_M4_Nut.stl) · [3MF](../3MF%20Files/Stand/Print_Helper_M4_Nut.3mf) |

That's about 900 g of PLA, plus brims and supports. The U bracket and the cover ring have their own plates, so you can print them in another colour.

In the all plates file, plate 1 has the stand's own print helpers, for the M3 and the M4 nuts. If you already printed the extractor's 42, you only need the 5 for the M4 nuts.

> [!IMPORTANT]
> - `Stand_Base`, `Stand_Bottom_Plate` and `U_Bracket` are too big for a 180 mm bed like the A1 mini's. They were printed on an A2L. The plate and the bracket also fit on a 256 mm bed, such as the Bambu Lab A1 or P1S. The base fits there too, but only with a brim of 7 mm or less.
> - Print the `Stand_Base` with a **30 mm outer brim**. It then takes up 300 x 180 mm on the bed.
> - Print the `U_Bracket` with a **25 mm outer brim** and **tree supports** at 45°, which hold up the round ends of its arms. It then takes up about 240 x 210 mm on the bed.
> - Print the `Bearing_Holder` with a **35 mm outer brim**. It then takes up 170 x 170 mm on the bed. If its edge still warps a little, the `Bearing_Holder_Cover_Ring` hides it.
> - The brims and supports are already set in the 3MF files.

> [!NOTE]
> The stand is still being tested, so small changes are possible.

---

## Pauses

Most of the nuts and all of the magnets end up inside the plastic. The print stops, you drop them in, and it carries on over them.

<img src="Print_Pauses.png" alt="Seven cuts through the parts, one for each pause, showing what is already printed, what goes into the pocket and what is printed after it. The heights and pieces are listed in the table below." width="100%"/>

| Part | Pause at | What to do |
| :--- | :---: | :--- |
| Main_Body | **5.4 mm** | Drop in 30 magnets, 4 x 4 mm |
| Main_Body | **45.2 mm** | Drop in 14 M3 nuts, with a `Print_Helper_M3_Nut` on top of each |
| Filter_Cover | **2.6 mm** | Drop in 30 magnets, 4 x 1.5 mm |
| Electronics_Housing | **46.0 mm** | Colour the spot under the signature with a black marker. It shows through the letters |
| Stand_Base | **23.2 mm** | Drop in 20 M3 nuts, with a `Print_Helper_M3_Nut` on top of each |
| Bearing_Holder | **13.8 mm** | Drop in 5 M4 lock nuts, with a `Print_Helper_M4_Nut` on top of each |
| Bearing_Holder | **38.4 mm** | Drop in 6 M3 nuts, with a `Print_Helper_M3_Nut` on top of each |

These heights are for 0.2 mm layers, and each one is the first layer printed **after** the pause. In Bambu Studio, slice the part, drag the layer slider to that height, right-click the **+** and choose **Add Pause**.

- **Print the helper discs first.** You need them during the pauses. Dab each one with a little B7000 glue just before you seat it.
- **Lay everything out before you start**, so the print doesn't cool down while it waits.
- **Nothing may stick out.** Anything above the last printed layer will hit the nozzle.

> [!WARNING]
> **Check the magnets' polarity before every single one.** Both parts print with their magnet side on the bed, so if the main body's magnets have north facing down, the cover's need south facing down. Tip: while the magnets are still in one stack, mark the same end of each with a pen.

---

## Putting it together

You need 2, 2.5 and 3 mm Allen keys, a soldering iron for the electronics, 3M double-sided tape or nano tape for the two circuit boards, super glue for the two M8 washers, plenty of B7000 glue for the base's screws and the cover ring, and cement for the base.

### 1. Electronics housing

1. Fit the dial, switch, LED and DC jack, tighten their nuts, and push the knob onto the dial.
2. Wire everything as shown in [Electronics and Program](../../Electronics%20and%20Program/README.md), and test it before you close it up.
3. Stick the XIAO and the BabyBuck to the housing wall with 3M double-sided tape or nano tape. The [picture](../../Electronics%20and%20Program/README.md#where-the-boards-go) shows where.

### 2. Extractor

1. Push the two **M8 nuts** into their pockets from inside the main body. Do this first, because the fan covers them.
2. Super-glue an **M8 washer** around the hole on each side.
3. Slide the fan in from the back, turned so that it blows out of the back, and feed its cable through the round hole into the electronics housing. Fix it with its four screws from the filter side.
4. Screw on the electronics housing with eight **M3 x 8** Allen screws. They bite straight into the plastic, so stop when they're snug.
5. Screw on the back plate with fourteen **M3 x 10** Allen screws.
6. Drop in the carbon filter and let the cover snap on.

| Electronics housing | Back plate | Filter cover |
| :---: | :---: | :---: |
| <img src="../../Pictures/Hardware%20CrossSections/Electronics_Panel_Screw.png" width="290" alt="Cut through an electronics housing screw"/> | <img src="../../Pictures/Hardware%20CrossSections/Back_Plate_Screw.png" width="290" alt="Cut through a back plate screw and its embedded nut"/> | <img src="../../Pictures/Hardware%20CrossSections/Filter_Cover_Magnets.png" width="290" alt="Cut through a pair of magnets in the main body and the filter cover"/> |

### 3. Stand

1. Bolt the bearing holder to the base with five **M4 x 20** Allen screws, from underneath, with an **M4 washer** under each head. Before you tighten them, put lots of **B7000** around every screw, so that it bulges out between the head, the washer and the base. This makes the holes watertight, so you can pour cement into the base.
2. Drop the cover ring over the bearing holder, bevel up, and glue it to the base with a little **B7000**. Do it now, because later it won't fit over the U bracket.
3. Close the base with the bottom plate and twenty **M3 x 8** countersunk screws. The cement goes in before this.
4. Build the swivel as one stack, **before** it goes into the holder. Press four **M3 nuts** into the stopper, then stack from top to bottom: U bracket, shaft (wide end up), top plate (countersinks up), bearing, stopper (nuts down). Tighten the four **M3 x 25** Allen screws through the bracket. The top plate stays loose for now.
5. Lower the bearing into the holder and screw down the top plate with six **M3 x 8** countersunk screws. Turn the bracket to get at each one.

| M4 screws and washers in | B7000 around every screw |
| :---: | :---: |
| <a href="../../Pictures/Real%20Pictures/Stand/Base_M4_Screws_with_Washers.jpg"><img src="../../Pictures/Real%20Pictures/Stand/Gallery/Base_M4_Screws_with_Washers.jpg" width="400" alt="The yellow base from underneath, with the five M4 screws and their washers in place, not tightened yet"/></a> | <a href="../../Pictures/Real%20Pictures/Stand/Base_M4_Screws_with_B7000_Glue.jpg"><img src="../../Pictures/Real%20Pictures/Stand/Gallery/Base_M4_Screws_with_B7000_Glue.jpg" width="400" alt="The same five screws with a thick bulge of clear B7000 glue around each one"/></a> |

| Base to bearing holder | Swivel joint | Top plate |
| :---: | :---: | :---: |
| <img src="../../Pictures/Hardware%20CrossSections/Base_to_Bearing_Holder_Bolt.png" width="290" alt="Cut through a base screw with its washer and embedded lock nut"/> | <img src="../../Pictures/Hardware%20CrossSections/Swivel_Joint.png" width="290" alt="Cut through the middle of the stand: bracket, shaft, top plate, bearing, stopper and cover ring"/> | <img src="../../Pictures/Hardware%20CrossSections/Bearing_Top_Plate_Screw.png" width="290" alt="Cut through a top plate screw and its embedded nut"/> |

> [!IMPORTANT]
> The stopper sits below the bearing. Once the bearing is in the holder, you can't reach it any more, so do step 4 before step 5.

### 4. Extractor on the stand

1. Push an **M8 x 30** hex bolt into each side knob. The knob grips the bolt's head.
2. Hold the extractor between the arms and screw in a knob from each side. The bolt goes through the bracket and the washer into the M8 nut.
3. Set the tilt you like and tighten both knobs.

| Side knob | Finished |
| :---: | :---: |
| <img src="../../Pictures/Hardware%20CrossSections/Side_Knob_Bolt.png" width="400" alt="Cut through a side knob, its bolt, the bracket, the washer and the nut"/> | <img src="../../Pictures/Solder_Fume_Extractor_on_Stand_Square.png" width="330" alt="The finished extractor on its stand"/> |
