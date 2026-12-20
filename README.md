# Center for Human Flourishing in 3D

A web page for viewing the Center for Human Flourishing in 3D and placing it in your space with AR on Android and iPhone.

- `index.html`: the viewer page, which uses Google's [`<model-viewer>`](https://modelviewer.dev/).
- `main.glb` and `main.usdz`: the main building with its plaza and landscape.
- `plan.glb` and `plan.usdz`: the floor-plan massing, with rooms colored by use.

Android uses the `.glb` files, through Chrome's WebXR or Google Scene Viewer. iPhone and iPad use the `.usdz` files, through AR Quick Look.

The models are built from the Blender scene with `split_ar.py` and `usdz_to_glb.py`, which live in the project folder outside this repo.
