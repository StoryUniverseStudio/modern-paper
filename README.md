# Modern paper

Modern paper and card for Blender and Cycles, including the page edges of a closed book.

This repository has materials only, with no models.

![Six notebooks with card covers and a hardback book, showing its page edges](images/preview.jpg)

## Files

| File | Textures |
|---|---|
| `Modern paper.blend` | None. It works at any distance |

## How to use it

1. Link or append the material you want:

| Material | For |
|---|---|
| **White paper** | Sheets |
| **Page edges**, **Yellowed page edges** | The sides of a closed book or a stack |
| **Yellow** and **Pink note paper** | Sticky notes |
| **White**, **Red**, **Blue**, **Green**, **Yellow** and **Black card** | Covers and folders |

2. Your model needs a UV map called `UVMap`, where 1 unit is 1 metre.

Page lines run along the map's X direction.

### Optional: wear and dirt

If your model has these point attributes, from 0 to 1, the material responds to them.

| Attribute | Shows |
|---|---|
| `wear` | Rubbed or scuffed edges |
| `cavity` | Dirt in hollows |
| `grime` | Dirt that is spread out |

**To change it,** append the material and change the settings on its **Modern paper** node: colour, page lines, gloss, creases and dirt.

Made and tested in Blender 5.3 with Cycles. Older versions haven't been tested.

## Where the look comes from

It was made by eye, from general knowledge of everyday paper. It isn't matched to any brand.

## Changing the design

You don't need any scripts to use this. The one that makes the Blender file is in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring), with those for our other assets.

Notes for AI agents are in [AGENTS.md](AGENTS.md). The version and other details are in [asset.json](asset.json), in a [format](https://github.com/StoryUniverseStudio/asset-format) that programs can read.

## Textures

None. Nothing here uses any image files.

The picture uses [Spiral notebook](https://github.com/StoryUniverseStudio/spiral-notebook), [Hardback book](https://github.com/StoryUniverseStudio/hardback-book), [Book cover](https://github.com/StoryUniverseStudio/book-cover) and [Zinc-plated steel](https://github.com/StoryUniverseStudio/zinc-plated-steel).

## Made with AI assistance

This was made with AI assistance, using **Claude Opus 5.6** by [Anthropic](https://www.anthropic.com/) (model ID `claude-opus-5-6`) in [Claude Code](https://claude.com/claude-code).

- **What the AI did:** wrote the Blender Python scripts that generate the models and materials, rendered the previews and wrote this readme.
- **What a person did:** directed the work, set the quality target and reviewed the results.

## Licence

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). You can copy, change and use this for anything, including commercial work, without asking or giving credit. The full text is in [LICENSE](LICENSE).

## Versions

- **1.1.0:** added **Yellow note paper** and **Pink note paper**, for sticky notes. The other materials are the same as before
- **1.0.1:** the script has moved to [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring). The materials are the same
- **1.0.0:** first version
