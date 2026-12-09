# Aether Castle Skyport assets

## Running the world

From the repo root, install the dependencies from `requirements.txt`, then run the app or the world viewer.

```powershell
python main.py                        # the full app with the GLB world
python world_scene.py                 # the static GLB world on its own
python world_scene.py --primitives    # the primitive world, for comparison
```

If the world GLB fails to load in `main.py`, the app falls back to the primitive world. Use the left and right arrow keys to orbit the camera.

## Why GLB

The raylib primitive world made it easy to test scale, landmark positions and the camera. For the final look, basic shapes did not give enough detail on the cliffs, courtyard, castle walls and dock. GLB lets the scenery be modelled in Blender and brought into raylib as one file with geometry, materials and textures. glTF is designed for shipping and loading 3D assets in runtime applications ([Khronos glTF specification](https://www.khronos.org/gltf/)).

raylib loads [`skyport_world.glb`](skyport_world.glb) once after the window opens. `get_landmarks()` provides the dock point, the banner pole and the obstacle proxies used by the simulations.

[`hero_skyship.glb`](hero_skyship.glb) is the look of the Module A skyship. `muat_model_kapal()` in `mod_a_skyship.py` loads it once after the window opens, and `Skyship.render_3d(model)` places it at the ship's position and orientation every frame. If the file is missing or broken, the ship is drawn from raylib primitives instead.

Visual references for the 3D modelling: [Poly Haven Models](https://polyhaven.com/models) and [Kenney 3D Assets](https://kenney.nl/assets/category:3D).
