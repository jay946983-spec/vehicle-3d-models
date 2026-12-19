# Vehicle 3D Models

Vehicle models hosted here so tools that cannot download directly from
Sketchfab (for example, Google AI Studio Build mode) can load them from
stable raw GitHub URLs.

## Models

| File | Model | Author | License | Size |
| --- | --- | --- | --- | --- |
| `models/american-pickup-truck.glb` | American pickup truck | local.yany | CC BY 4.0 | 4.7 MB |
| `models/fadeswat-suv.glb` | FADE/SWAT SUV | David_Holiday | CC BY 4.0 | 0.7 MB |
| `models/ford-focus-sedan.glb` | Ford Focus Sedan | BHP3D | CC BY 4.0 | 4.6 MB |
| `models/chevrolet-express-van.glb` | 2003 Chevrolet Express GMC Savana 2500 Cargo Van | Ddiaz Design | CC BY 4.0 | 0.7 MB |

See `CREDITS.md` for the full attribution for each model, and
`models.json` for a machine-readable manifest with raw URLs.

Raw URLs:

- https://raw.githubusercontent.com/jay946983-spec/vehicle-3d-models/main/models/american-pickup-truck.glb
- https://raw.githubusercontent.com/jay946983-spec/vehicle-3d-models/main/models/fadeswat-suv.glb
- https://raw.githubusercontent.com/jay946983-spec/vehicle-3d-models/main/models/ford-focus-sedan.glb
- https://raw.githubusercontent.com/jay946983-spec/vehicle-3d-models/main/models/chevrolet-express-van.glb

## Loading in a web app (Three.js)

The GLBs are optimized for the web with Meshopt geometry compression and
WebP textures (the pickup and Focus were ~35 MB each as downloaded from
Sketchfab). Node/part structure is preserved, so named parts such as
wheels and doors are still separate. Meshopt requires registering the
decoder with `GLTFLoader`:

```js
import { GLTFLoader } from 'three/addons/loaders/GLTFLoader.js';
import { MeshoptDecoder } from 'three/addons/libs/meshopt_decoder.module.js';

const loader = new GLTFLoader();
loader.setMeshoptDecoder(MeshoptDecoder);

loader.load(
  'https://raw.githubusercontent.com/jay946983-spec/vehicle-3d-models/main/models/american-pickup-truck.glb',
  (gltf) => scene.add(gltf.scene)
);
```

Note: the pickup (686k triangles) and Focus sedan (805k triangles) are
high-poly models. They load fast after compression, but keep an eye on
frame rate if you spawn many of them.

## Attribution

These models are redistributed under the Creative Commons Attribution
4.0 International license. Keep the credits in `CREDITS.md` with any
project that uses them, and display attribution in the finished app.
