# Modern paper: notes for AI agents

Modern paper and card for Blender and Cycles, including the page edges of a closed book. There are no models here. `README.md` explains it to people.

**Read the [shared guide](https://github.com/StoryUniverseStudio/asset-format/blob/main/AGENT_GUIDE.md) first.** It covers getting, linking, changing and releasing any of our assets. This file covers only what is special about this one.

## Use it from Python

```python
import bpy

with bpy.data.libraries.load("Modern paper.blend", link=True, relative=False) as (src, dst):
    dst.materials = ['White paper', 'Page edges', 'Yellowed page edges', 'White card', 'Red card', 'Blue card', 'Green card', 'Yellow card', 'Black card']
material = dst.materials[0]
```

## What to rely on

- **Materials:** **White paper**, **Page edges**, **Yellowed page edges**, **White card**, **Red card**, **Blue card**, **Green card**, **Yellow card**, **Black card**, **Yellow note paper**, **Pink note paper**.
- **UVs:** `UVMap`, where 1 unit is 1 metre.
- **Optional point attributes, 0 to 1:** `wear`, `cavity`, `grime`.

## Change it

The script is `modern-paper/make.py` in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring). Change it there, make the Blender file again with its `build.py`, then follow the shared guide. Look at it close up and from a few metres away.
