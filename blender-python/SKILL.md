---
name: blender-python
description: Automate Blender with its Python API (bpy) — build scenes, models, materials, animation and renders from scripts, and run Blender headlessly from the command line. Use when the user wants a 3D scene, model, turntable or render produced by code, a repetitive Blender task automated, or a .blend file generated or modified without clicking through the GUI.
---

# Blender Python (bpy)

- Blender is the free and open-source 3D creation suite covering the whole pipeline: modeling, rigging, animation, simulation, rendering, compositing, motion tracking and video editing. Almost everything the GUI can do is exposed to Python through the `bpy` module, which makes Blender one of the most scriptable tools in the motion stack.
- A sparse local clone of the source lives at `~/workspace/motion-stack/repos/blender_blender` (README and `doc/python_api` only — the full tree is several GB). The Python API reference sources are under `doc/python_api/rst` in that clone.
- Check Blender exists before scripting: `blender --version`. If it is not installed, say so and offer the download from blender.org rather than pretending a script ran.

## Run scripts headlessly

- Run a script against an empty scene with `blender -b --python script.py`, and against an existing file with `blender -b scene.blend --python script.py`. Everything after `--` is passed to the script as `sys.argv` arguments.
- Render from the command line without any script: `blender -b scene.blend -o //render_ -F PNG -f 1` for one frame, or `-a` for the whole animation. `//` means "next to the .blend file".
- Add `--python-expr "..."` for one-liners, and use `blender -b --python script.py -- --flag value` when the script needs its own arguments.
- In headless runs there is no GUI context: operators that need a window, a selected area or the view layer's active object in the UI sense are the usual failure point. Prefer data-level API calls (`bpy.data`, object properties, `depsgraph`) over `bpy.ops` where a data path exists.

## Core patterns

- Start clean when generating a scene: delete the default cube, camera and light deliberately (`bpy.ops.object.select_all(action='SELECT')` then `bpy.ops.object.delete()`) instead of assuming an empty file, because `blender -b` loads the startup scene.
- Create objects through data, then link them: `mesh = bpy.data.meshes.new(...)` is verbose; for primitives, `bpy.ops.mesh.primitive_cube_add(size=2, location=(0,0,1))` is fine and the new object is `bpy.context.active_object`. Set `obj.location`, `obj.rotation_euler` and `obj.scale` directly as properties.
- Materials: `mat = bpy.data.materials.new(name="Red")`, set `mat.use_nodes = True`, then edit the Principled BSDF inputs through `mat.node_tree.nodes["Principled BSDF"].inputs["Base Color"].default_value = (1, 0, 0, 1)`. Append with `obj.data.materials.append(mat)`.
- Keyframes: set the value, then `obj.keyframe_insert(data_path="location", frame=1)`. F-curves live on `obj.animation_data.action`; easing and interpolation are edited there, not on the object.
- Cameras and lights are objects too: `bpy.ops.object.camera_add(location=..., rotation=...)`, then `scene.camera = cam_obj` or renders silently use the wrong (or no) camera. Light energy and size are properties on `obj.data`.
- Save with `bpy.ops.wm.save_as_mainfile(filepath="out.blend")`, and export with `bpy.ops.export_scene.gltf(...)`, `bpy.ops.wm.obj_export(...)` or `bpy.ops.export_mesh.stl(...)` depending on the target.

## Render settings that matter

- Choose the engine explicitly: `scene.render.engine = 'CYCLES'` for realism or `'BLENDER_EEVEE_NEXT'` for speed; Eevee is usually the right default for motion-graphics previews.
- Set resolution and percentage together: `scene.render.resolution_x/y` and `scene.render.resolution_percentage`. A forgotten 50% default is a classic cause of "my render is small".
- For Cycles on a GPU-less machine, lower `scene.cycles.samples` (for example 32–64 for previews) and enable denoising (`scene.cycles.use_denoising = True`) instead of waiting for a clean 4096-sample render.
- Output format and path: `scene.render.filepath` plus `scene.render.image_settings.file_format = 'PNG'` for frames, or `scene.render.filepath` with FFmpeg video settings (`scene.render.image_settings.file_format = 'FFMPEG'`) for a direct movie. For anything beyond a quick preview, render an image sequence and encode it with the `ffmpeg` skill — a crashed video render loses everything, a crashed sequence loses one frame.

## Common traps

- Context overrides: many `bpy.ops` calls fail headlessly with "context is incorrect". Fix by choosing data-level APIs, or by passing an override (Blender 4.x uses `with bpy.context.temp_override(...)`).
- Version differences are real: operator names and enum values change between Blender releases (for example Eevee's engine id). Check `blender --version` first and match the API to that version's docs.
- Units and axes: Blender is Z-up and metres by default; imported assets from Y-up tools arrive rotated. Check transforms before blaming a material or light.
- Add-ons must be enabled before use: `bpy.ops.preferences.addon_enable(module="...")`, and a headless run does not inherit the GUI's saved preferences unless the same user config is present.
- Random or noisy results usually mean an unseeded simulation or a render with too few samples, not a broken script.

## Verify the result

- A script that exits 0 can still have rendered the default cube. Always look at the output: check the render file exists, probe it with ffprobe or an image viewer, and confirm the intended camera, frame range and resolution were used.
- Log the scene state at the end of generation scripts (object names, camera, engine, resolution) so a wrong result can be diagnosed from the log alone.

## Websites

- [Blender Python API documentation](https://docs.blender.org/api/current/) for the `bpy` reference matched to current releases.
- [Blender on GitHub](https://github.com/blender/blender) for the source repository, sparsely cloned locally under the motion stack.
- [Blender downloads](https://www.blender.org/download/) for installers.
