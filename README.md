# FreeCAD Mechanical Gear Master Sketch

A FreeCAD macro that builds gear layouts from a single dialog. It creates master sketches and, optionally, 3D solid gears. It is aimed at 3D-printed and simply milled aluminium parts.

## Features
- Layouts: parallel gear chains, internal (ring) gears, compound gears, planetary sets, rack and pinion, bevel, crown and worm
- Involute teeth that are meshed automatically, with adjustable module and backlash
- Solid parts with a centre bore, shaft pins and an offset from the sketch plane
- Straight, helical and herringbone (double helical) teeth for flat gear layouts. Helical builds are a little slower; herringbone takes about twice as long.

## Install
1. Download `MechanicalMasterSketch_Creator_Phase4.FCMacro`.
2. Copy it into your FreeCAD macro folder (FreeCAD: *Macro > Macros...* shows the location).
3. Open a document in FreeCAD, then run it from *Macro > Macros...*.

Tested with FreeCAD 1.x.

## Notes
- Bevel and crown teeth are straight-sided approximations, not exact spherical involutes.
- The worm wheel is cylindrical, not throated.

## Related
See also [FreeCAD-Linkage-Master-Sketch](https://github.com/Wallybums/FreeCAD-Linkage-Master-Sketch) for linkages and cams.

## License
MIT. See `LICENSE`.
