# Filament
The Valiant Turtle 2 is designed for printing using PETG.  Please note that PLA is not suitable.  Other materials such as ABS may work, but all design and testing was using PETG.

The colour of the filament is not important (except for the transparent parts designed to transmit light).

In order to see the original colour of the various parts simply load them in OpenSCAD and set the rendering mode to "Display". This will colour the various parts according to the project's original colour-scheme.

Note that the design makes use of **Support Enforcers** to control the generation of support material as required by the model.  For best results use a slicer that supports loading support enforcer models as STL (such as PrusaSlicer).

## Beige PETG
The beige parts are printed using Das Filament Beige PETG:

https://www.dasfilament.de/filament-spools/petg-1-75-mm/432/petg-filament-1-75-mm-beige?c=35

## Transparent PETG
The clear transparent parts are printed using Das Filament Natur

https://www.dasfilament.de/filament-spools/petg-1-75-mm/136/petg-filament-1-75-mm-natur?c=35 PETG:

## Transparent Green PETG
The transparent green shell is printed using Verbatim PETG transparent green:

https://www.3djake.se/verbatim/pet-g-transparent-green?sai=4770

## Black PETG
The black parts are printed using Prusament PETG Jet Black:

https://www.prusa3d.com/product/prusament-petg-jet-black-1kg/

## Orange PETG
The orange parts are printed using Prusament PETG Prusa Orange:

https://www.prusa3d.com/product/prusament-petg-prusa-orange-1kg/

# Slicer/Print settings
## Prusaslicer settings
Unless otherwise noted the Prusaslicer settings for printing should be as follows:

Print settings:

* .20mm (Quality)
* 15% infill (Gyroid)

If supports are required they should be found in the `stl_support_enforcers` directory.  Support enforcers should share the same name as the associated part with "_support_enforcer" appended to the filename.

## Orientation
All printable STL files should already be in the correct orientation for printing so no rotation should be required.

## Print-bed
The robot should be printed using a textured heat-bed surface such as the "Satin Powder-coated Print Sheet" available from Prusa.

## Screw holes
Note that all screw holes in the model are designed to have threaded inserts inserted into the plastic parts.  This requires the correct heat-insert tools.

For details of the type of threaded inserts used, please see the following page: [Misc parts](misc-components)

# Robot - Suggested printing order
## Beige
### 5h15
* Body left (with support enforcer)

### 5h15
* Body right (with support enforcer)

### 5h55
* Head
* Head cover
* Pen holder base
* Pen holder cap
* Pen holder top large
* Pen holder top medium
* Pen holder top small
* Servo horn (with support enforcer)

Note: The pen holders have fairly thin "teeth" that grip the pen.  The holder is angled so the layers of the teeth are not lined up with the base of the teeth (to make it stronger).  If you have issues with teeth snapping off under normal use, try to reduce cooling or use a higher-quality filament.

### 4h45
* Battery pack BMS bracket
* Stand lower cover (with support enforcer)
* Stand upper cover (with support enforcer)
* Battery lower cover (with support enforcer)
* Battery upper cover (with support enforcer)

### 2h25
* Stand

### 4h02
* Motor bay left
* Motor bay right

## Black
### 14h00
* 2x Battery clip
* 2x Battery pack (with support enforcer)
* 2x Battery pack connector cover
* 2x Battery pack connector lock
* 2x Eye surround
* 2x Main PCB mounts front
* 1x Main PCB mount back
* 3x Main PCB screw washers
* Male connector back (with support enforcer)
* Male connector front (with support enforcer)

### 6h10
* 4x Aux PCB Mount
* Motor mount left
* Motor mount right
* Servo holder
* Wheel left
* Wheel right

## Transparent
### 0h20
* Light pipe (Note: Print at 100% in-fill)

## Orange
### 0h03
* Logotype

## Green
### 12h15
* Shell (with support enforcer)

Note: Set support enforcers only and change Print Settings -> Support material -> Style - to "snug"


# Communicator - Suggested printing order
## Beige
### 5h15
* Case base
* Case top
* Panel front
* IR cover lock

## Black
### 1h05
* Panel left
* Panel right
* LED holder

## Multi-material
Note: Parts that are designed for an MMU can be combined and printed in a single filament colour if no MMU is available.

### Label 0h30
* Label (Black)
* Logo (Orange)

### Panel Back 0h35
* Panel back (Black)
* Panel back text (Orange)

# Charger - Suggested printing order
## Beige
### 1h0
* Lid (with support enforcer)

## Black
### 6h20
* Base
* Connector back (with support enforcer)
* Connector front (with support enforcer)

## Transparent
### 0h10
* Light pipe (Note: Print at 100% in-fill)

# Acorn Userport Adapter - Suggested printing order
## Beige
### 1h20
* Case bottom (with support enforcer)
* Case top (with support enforcer)

