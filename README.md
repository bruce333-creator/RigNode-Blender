# RigNode for Blender

Rigging workflow tools in the 3D Viewport sidebar: controllers, shapes, renaming, origins, offset
parents, constraints and bone tools. Blender port of RigNode for Maya by Enzo Freminet.

RigNode is not an auto-rigger. It removes the repetitive steps of rigging by hand, and every button
is a single undo step (`Ctrl + Z`). If the selection is wrong, a message appears in the status bar and
nothing changes.

Requires Blender 4.2 or newer (tested on Blender 5.0). Windows, macOS and Linux.

## Install

Drag `RigNode_Blender.zip` into the Blender window, or use
*Edit > Preferences > Get Extensions > Install from Disk* and pick the ZIP.
The single file `rignode_blender.py` also installs as a legacy add-on
(*Preferences > Add-ons > Install from Disk*).

Open the **RigNode** tab in the 3D Viewport sidebar (`N`).

## Tabs

- **Quick tools**: Match, Freeze (apply transforms), Origin, Axes, Points, Bones, controller colors.
- **Controls**: 28 controller shapes and text controllers, each in a zeroed offset parent (an Empty),
  or as the custom shape of the selected pose bones. Bone color sets, custom color, color by side.
- **Shapes**: mirror controllers and shapes across X, replace, copy, flip, reverse and scale shapes,
  custom shape wire width of pose bones.
- **Rename**: quick prefixes, swap L/R (`L_`, `_L`, `.L`), prefix, suffix, search and replace,
  remove characters, auto-number, select by name.
- **Transform**: origin to the selection, center, bottom, 3D cursor or world origin; offset parents;
  lock and unlock channels; display; empties.
- **Rig**: Parent, Point, Orient, Scale and Aim constraints (Child Of with its inverse to keep the offset),
  roll to world, aim at child, roll, split bones, rotation mode.

Like in Blender, tools that need a driver use the **active** object or bone: select the targets,
then the driver last.

## Updates

When Blender starts, RigNode reads the latest release tag on GitHub in the background (3 s timeout,
silent when offline) and shows a link in the panel when a newer version exists. It follows
*Preferences > System > Allow Online Access* and never downloads anything itself.

## Build and test

```
python build_zip.py
blender --background --factory-startup --python tests/test_rignode.py
```

## License

GPL-3.0-or-later, see `LICENSE`. Copyright 2026 Enzo Freminet.
