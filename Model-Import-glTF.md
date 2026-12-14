# Importing Models (glTF to IQM)

Shattered Shield and the Cube 3 editor use a simple rule:

**glTF in the pipeline, IQM in the game.**

Modelers and animators hand over **.glb / .gltf** files, the same
hand-off format Godot uses, exported straight from Blender, Mixamo, or
a model pack. The game itself loads **IQM**, exactly as it always has.
The Cube 3 editor converts one to the other at import time, so nobody
has to learn our format and the game runtime never changes.

## Importing in the editor

1. Open your game folder in the Cube 3 editor
   (File > Open Game Folder).
2. Either pick **Tools > Import glTF Model (.glb/.gltf)...** or drag
   the .glb/.gltf file onto the editor window.
3. Give the model a folder name when asked.
4. The converted model lands in `packages/models/<name>/` as
   `char.iqm`, `iqm.cfg`, and its textures, ready to place from the
   asset browser like any other model.

The import needs [Blender](https://www.blender.org/) installed, since
Blender does the glTF import step. The editor finds it on your PATH or
in the usual install locations.

## What carries over

- Mesh, skeleton, and skinning weights.
- Animation clips, exported at 30 frames per second. Clips with
  loop, idle, walk, run, or jog in the name are marked as looping.
- Base-color textures.
- Static models with no rig get a single root bone, the same shape as
  the game's static NPCs.

## What does not carry over

- PBR material maps (normal, roughness, metallic, emissive). The
  renderer is not PBR, so only the base color is used. A model will
  not look exactly like it does on Sketchfab.
- Morph targets / blend shapes.
- Retargeting. A clip made for a different skeleton still needs
  retargeting, same as always. glTF makes the hand-off easy; it does
  not make rigs interchangeable.

## Scale

glTF files are in metres. The converter scales at **35.8 game units
per metre**, so a 1.8 m human lands at about 65 units, matching the
shipped humanoid models. If a model comes in the wrong size, check
its real-world height in Blender first, then adjust `mdlscale` in its
`iqm.cfg`.

## Command line

The same converter the editor runs can be used directly:

```
python3 gltf_to_iqm.py <input.glb> <out_model_dir> [--scale N]
        [--tag-weapon BONE]
```

`--tag-weapon <bone>` adds a `tag_weapon` bone parented to the named
bone (usually the right hand), so weapons attach the same way they do
on hand-built models.

## Why not load glTF in the game directly?

We tried that in November 2026. Thirteen builds never produced a
correctly posing character: coordinate conversion, scale, and missing
tag bones each broke the player in a different way, and we fell back
to IQM. The pipeline converter gets the same animator-friendly
hand-off with none of that risk, because Blender does the conversion
and the proven IQM path does the rest.
