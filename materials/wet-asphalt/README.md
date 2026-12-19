# Wet asphalt PBR (CC0)

Base material: **Asphalt 020 L** from ambientCG (surface photogrammetry,
ca. 4.6 m × 4.6 m tile), licensed **CC0 1.0** — no attribution required.
Source: https://ambientcg.com/view?id=Asphalt020L
License: https://docs.ambientcg.com/license/

The `*_wet_*` maps and `puddle_mask.png` were derived from that CC0 set:
a tileable large-scale puddle/damp mask darkens the albedo, drops roughness
to ~0.05–0.12 in standing water and ~0.30 in damp areas, and flattens the
normal map inside puddles (water surface is flat). Dry areas keep the
original photogrammetry roughness, so the road reads patchy wet/dry instead
of uniformly glossy — uniform low roughness is what creates the fake
reflection "bands".

## Maps (2K)

| File | Use |
|---|---|
| `asphalt_wet_albedo.jpg` | map (sRGB) |
| `asphalt_wet_roughness.jpg` | roughnessMap (linear) |
| `asphalt_wet_normal.jpg` | normalMap, OpenGL (linear) |
| `asphalt_ao.jpg` | aoMap (linear, needs uv2/aoMap channel) |
| `asphalt_albedo.jpg` / `asphalt_roughness.jpg` / `asphalt_normal.jpg` | dry originals |
| `puddle_mask.png` | R = puddle, G = damp, B = raw noise (for shader blending at world scale) |

## Three.js usage

```js
const base = 'https://raw.githubusercontent.com/jay946983-spec/vehicle-3d-models/main/materials/wet-asphalt/';
const tex = (name, srgb = false) => {
  const t = new THREE.TextureLoader().load(base + name);
  t.wrapS = t.wrapT = THREE.RepeatWrapping;
  t.anisotropy = renderer.capabilities.getMaxAnisotropy();
  if (srgb) t.colorSpace = THREE.SRGBColorSpace;
  return t;
};
// Tile is 4.6 m: repeat = roadSizeMeters / 4.6 per axis.
const repeatX = roadWidth / 4.6, repeatY = roadLength / 4.6;
const map = tex('asphalt_wet_albedo.jpg', true);
const roughnessMap = tex('asphalt_wet_roughness.jpg');
const normalMap = tex('asphalt_wet_normal.jpg');
const aoMap = tex('asphalt_ao.jpg');
[map, roughnessMap, normalMap, aoMap].forEach(t => t.repeat.set(repeatX, repeatY));

const roadMat = new THREE.MeshStandardMaterial({
  map, roughnessMap, normalMap, aoMap,
  roughness: 1.0,          // roughness comes from the map, do not scale it down
  metalness: 0.0,
  envMapIntensity: 1.1,    // needs scene.environment (sky HDRI / RoomEnvironment)
  normalScale: new THREE.Vector2(0.7, 0.7),
});
```

Key points that fix the banding:

1. **Never set a single low `roughness` value** for the whole road — that is
   what makes straight reflection bands. Roughness must vary per-pixel:
   puddles near-mirror, damp mid, dry rough.
2. **Give the scene an environment map** (`scene.environment` from an HDRI or
   PMREM RoomEnvironment). Without it, low-roughness areas have nothing to
   reflect except the sun, so you only get a specular streak.
3. **ACES tone mapping + sRGB output**, exposure ~1.0–1.15, so the sky
   reflection in puddles rolls off instead of clipping to white bands.
4. Keep road markings as separate geometry/decals slightly above the surface
   (polygonOffset), not painted into the albedo — markings are rougher than
   wet asphalt and should not mirror.
5. For true reflections of cars/buildings in puddles, add a planar reflector
   or SSR pass masked by `puddle_mask.png` R channel. Env-map reflection
   alone only reflects the sky, which is most of the reference look.

Optional world-scale patchiness (breaks up tile repetition): sample
`puddle_mask.png` in `onBeforeCompile` using world XZ / 18 m as UV and mix
`roughnessFactor` toward 0.08 by the R channel and darken `diffuseColor` by
the G channel. The baked wet maps already look correct without this.

## v2 (preferred — matches reference closer)

`asphalt_wet2_albedo.jpg`, `asphalt_wet2_roughness.jpg`,
`asphalt_wet2_normal.jpg`, `puddle_mask2.png`.

Changes vs v1: dry asphalt is a darker natural off-grey (v1 blew out to
near-white in sun), wet/dry contrast lives mostly in the roughness map
instead of dark albedo stains, and the puddle/damp patches are stretched
along the V axis so wetness forms long patchy bands down the road like the
reference. Orient the road UVs so V runs along the road length. Use
envMapIntensity ~1.3 and exposure ~1.0 with v2.

## Layered set (Asphalt 025 C + dry concrete + puddles)

Base layer: **Asphalt 025 C** from ambientCG (procedural, dark wet asphalt,
CC0): `asphalt025c_albedo.jpg`, `asphalt025c_roughness.jpg`,
`asphalt025c_normal.jpg`, `asphalt025c_ao.jpg`.
Source: https://ambientcg.com/view?id=Asphalt025C

Layered blend (`layered_wet_albedo.jpg`, `layered_wet_roughness.jpg`,
`layered_wet_normal.jpg`): dry areas show natural off-grey dry concrete
(Asphalt 020 L, roughness ~0.88), damp bands blend to the dark wet 025 C
(roughness ~0.25), and puddle patches layered on top are near-mirror
(roughness ~0.05, flattened normal). Blend mask is `puddle_mask2.png`,
stretched along V so wetness forms patchy bands down the road; orient road
UVs with V along the road length. Same Three.js settings as v2
(roughness 1.0 from map, scene.environment, ACES, exposure ~1.0,
envMapIntensity ~1.3).

## Layered v2 — more wetness (preferred)

`layered2_wet_albedo.jpg`, `layered2_wet_roughness.jpg`,
`layered2_wet_normal.jpg`, `puddle_mask3.png`. Same layers as above but
much wetter to match the reference: damp gloss covers most of the road
(roughness ~0.18), puddles ~1/3 of the surface (~0.04), dry off-grey
concrete only in small islands (~0.80) and darker than v1.

## Road-space wetness (placement fix)

In the reference there are no visible puddle shapes: wetness sits in the
gutters by the curbs, the parking lanes and the wheel tracks, with a
drier crowned center and smooth transitions everywhere.
`road_wet_roughness.jpg` + `road_wetness_mask.png` encode that placement:
U runs across the full road width (repeat.x = 1), V runs down the road
(repeat.y = roadLength / 18). Use with the layered2 albedo/normal (which
keep their 4.6 m tiling repeat) — each texture gets its own repeat.
Roughness: gutter ~0.08 gloss, parking lane/wheel tracks ~0.15-0.25,
center crown ~0.45-0.55.

## Color grade (layered3 albedo)

`layered3_wet_albedo.jpg`: layered2 albedo graded to the reference's warm
dark brown-grey (red lifted, blue cut, slightly darker). Use with
layered2 normal/AO and `road_wet_roughness.jpg`. Pair with a warm sun
(~0xffe3c0) — the reference road color is half material, half warm
daylight; a neutral/cool light will make any asphalt read grey-blue.

## Road-space roughness v2 (more pop)

`road_wet_roughness2.jpg`: same placement as `road_wet_roughness.jpg` but
steeper transitions and wider contrast (curb gloss ~0.05, dry crown
~0.68). Pair with envMapIntensity ~1.6 for stronger sky reflection in the
wet bands.

## Layered4 albedo (contrast)

`layered4_wet_albedo.jpg`: layered3 deepened (gamma + contrast) so the
road reads dark and rich like the reference instead of washed out. Pair
with exposure ~0.92 and envMapIntensity ~1.2 — the washed-out look is
mostly over-bright specular wash, not the albedo alone.
