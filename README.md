# Broad hatchet

A one-handed hatchet for shaping wood, for Blender, flat on one side, with a forged head and a hickory handle.

![Broad hatchet](images/preview.jpg)

- **Light files:** each is under 1 MB, because the head and handle stay in their own repositories
- **Separate pieces:** the head, handle and wedge can each be selected, moved or swapped
- **Three detail levels:** for 4K close-ups, normal shots and backgrounds
- **CC0:** free for anything, with no credit needed

## Quick start

The shapes and materials come from other repositories, so those folders have to sit beside this one. This gets everything, at the right versions:

```
git clone https://github.com/StoryUniverseStudio/asset-format
git clone https://github.com/StoryUniverseStudio/broad-hatchet
python3 asset-format/asset_tool.py fetch broad-hatchet
```

Then open one of these, or append its **Broad hatchet** collection:

| File | For | Faces |
|---|---|---|
| `Broad hatchet.blend` | Changing sizes and shapes | Depends on Detail |
| `Broad hatchet - Hero.blend` | Close-ups | About 131,000 |
| `Broad hatchet - Standard.blend` | Normal shots | About 3,300 |
| `Broad hatchet - Background.blend` | Filling a scene | About 410 |

Move or turn it with the empty in the middle of the head. Made and tested in Blender 5.3. Older versions haven't been tested.

![The head, with hammer marks and a sharpened edge](images/head.jpg)

| Piece | Size |
|---|---|
| Head | 150 mm long, with a 130 mm edge |
| Handle | 36 cm and straight |

## Changing it

Open `Broad hatchet.blend`, select the head or handle, and change the settings in its modifier. [Axe head](https://github.com/StoryUniverseStudio/axe-head) and [Tool handle](https://github.com/StoryUniverseStudio/tool-handle) explain them all. Each piece stands alone, so nothing else moves when you change it.

- **A handle fits a head** when they share the same Eye length, Eye width and Eye point, and the handle's Eye depth equals the head's Body height.
- **For a left-handed one,** set Flat side to -1 on the head.
- **Detail** is set on each piece. It starts at Standard.

![From above, showing the flat face on one side and the bevel on the other](images/flat-side.jpg)

## What it's based on

The flat face lets it shave a surface level, like a chisel. [Highland Woodworking](https://www.highlandwoodworking.com/mueller-biber-classic-german-broad-axe.aspx) explains the idea, on a larger axe. This one is right-handed: flat on the left. The shape was chosen by eye.

## What it's made from

| Piece | Repository |
|---|---|
| Head | [Axe head](https://github.com/StoryUniverseStudio/axe-head) |
| Handle | [Tool handle](https://github.com/StoryUniverseStudio/tool-handle) |
| Wedge | [Wooden board](https://github.com/StoryUniverseStudio/wooden-board) |
| Dirt around the head | [Weathering](https://github.com/StoryUniverseStudio/weathering) |
| Materials | [Hickory wood](https://github.com/StoryUniverseStudio/wood-hickory), [Sharpened steel](https://github.com/StoryUniverseStudio/steel), [Forged iron](https://github.com/StoryUniverseStudio/forged-iron) and [Oak wood](https://github.com/StoryUniverseStudio/wood-oak) |

## Rebuilding it

`python3 asset-format/asset_tool.py fetch broad-hatchet --build` gets the parts as well. Then, from this folder, run:

```
blender -b --factory-startup --python-exit-code 1 -P source/build.py
```

Notes for AI agents are in [AGENTS.md](AGENTS.md). The version and exact versions of what this needs are in [asset.json](asset.json), in a [format](https://github.com/StoryUniverseStudio/asset-format) that programs can read.

## Textures

None are included. The linked materials are made from these, with their colours adjusted.

All textures were made by [ambientCG](https://ambientcg.com/) and released under CC0. No credit is required, but they deserve it.

| Used for | Texture | Original | Also listed at | Download used |
|---|---|---|---|---|
| Handle | Wood 095 | [ambientCG](https://ambientcg.com/a/Wood095) | [CC0 Textures](https://cc0-textures.com/t/cc0t-wood-095) | [8K JPG](https://ambientcg.com/get?file=Wood095_8K-JPG.zip) |
| Ends of the handle and wedge | Tree End 003 | [ambientCG](https://ambientcg.com/a/TreeEnd003) | [CC0 Textures](https://cc0-textures.com/t/cc0t-tree-end-003) | [4K JPG](https://ambientcg.com/get?file=TreeEnd003_4K-JPG.zip) |
| Cutting edge | Metal 009 | [ambientCG](https://ambientcg.com/a/Metal009) | [CC0 Textures](https://cc0-textures.com/t/cc0t-metal-009) | [8K JPG](https://ambientcg.com/get?file=Metal009_8K-JPG.zip) |
| Head | Metal 021 | [ambientCG](https://ambientcg.com/a/Metal021) | [CC0 Textures](https://cc0-textures.com/t/cc0t-metal-021) | [8K JPG](https://ambientcg.com/get?file=Metal021_8K-JPG.zip) |
| Wedge | Wood 049 | [ambientCG](https://ambientcg.com/a/Wood049) | [CC0 Textures](https://cc0-textures.com/t/cc0t-wood-049) | [8K JPG](https://ambientcg.com/get?file=Wood049_8K-JPG.zip) |

See [ambientCG's licence page](https://docs.ambientcg.com/license/) for their terms.

## Made with AI assistance

This was made with AI assistance, using **Claude Opus 5.6** by [Anthropic](https://www.anthropic.com/) (model ID `claude-opus-5-6`) in [Claude Code](https://claude.com/claude-code).

- **What the AI did:** wrote the Blender Python scripts that generate the models and materials, chose the textures, rendered the previews and wrote this readme.
- **What a person did:** directed the work, set the quality target and reviewed the results.
- **What isn't from this process:** the texture images, which are ambientCG's work, as credited above.

## Licence

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). You can copy, change and use this for anything, including commercial work, without asking or giving credit. The full text is in [LICENSE](LICENSE).

## Versions

- **1.1.1:** adds tags and a thumbnail to asset.json. The Blender files are the same
- **1.1.0:** the head is less square. Its corners, back and blade tips are rounded or bevelled, using Axe head 1.1.0
- **1.0.0:** first version
