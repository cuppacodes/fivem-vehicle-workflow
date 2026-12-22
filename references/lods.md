# Model files and LODs

Read when splitting `_hi`, building LODs or trimming a file. Measured on vanilla speedo / burrito3.

| File | Contents |
|---|---|
| `<car>_hi.yft` | Full-detail model, **HIGH LOD only** (speedo 45k tris / 37k verts, burrito3 43k / 37k). Same skeleton, bounds and physics children as the base file; no `VehicleGlassWindows`. Streamed only near the camera. |
| `<car>.yft` | HIGH about a third of `_hi` (speedo 14k tris), then MEDIUM ~1/3 of that (4.8k), LOW (1.8k), VERYLOW (0.4k), plus the glass windows. Resident for every instance. |

- Drawable `LodDist*` are 9998 (manana2's High is 15); the switch distances live in vehicles.meta `lodDistances` (speedo 15 / 40 / 70 / 140
  / 500 / 500; burrito3, rumpo and pony use 35 for the second; youga 15 / 45 / 80 / 160). `HDTextureDist` 5.0 is for `+hi.ytd` HD textures.
- One skinned model per LOD in the main drawable; the only child drawable is the wheel.
- Sollumz writes `<car>_hi.yft` by itself when any drawable model has a **VERYHIGH** LOD mesh (that mesh becomes the
  `_hi` HIGH); glass windows go only into the base file, as in vanilla. Importing either file merges both.
- Each file should stay under FiveM's 16 MiB warning; the split is how a detailed car gets there.
- What each LOD draws (speedo base file, shader: tris):

  | LOD | Shaders |
  |---|---|
  | HIGH | paint, mesh x3, interior2, shuts, detail2, decal, glass + glass_inner, lights, badges, plate, dash RT: 15 geometries |
  | MEDIUM | the same minus detail2 and the dash: interior2 (1.1k) and shuts still there; 11 geometries |
  | LOW | paint, mesh, lights, decal, glass (+4 tyre tris): **no interior, no shuts**; 5-6 geometries |
  | VERYLOW | paint (93), mesh (251), lights, decal: 4 geometries, **no glass shader** (windows are dark `vehicle_mesh`). The mesh carries an **8-sided wheel block** (r ~0.34) at each wheel |

- Bones per LOD (BlendIndices of the one skinned model): LOW keeps doors, bonnet, bumpers, wings on their own bones;
  **VERYLOW puts the whole body on `chassis`** (doors, bonnet, glass included) and only the lamps on their bones.
  Lamps at LOW and VERYLOW are **one quad each** (speedo's 12 lamps: 62 verts at LOW, 48 at VERYLOW), UV'd onto the
  lamp texture.
- Building a VERYLOW like that from a dense model: per-part decimation to ~1-2k tris shatters (islands, thin trim
  and seals eat the budget; joining the parts and decimating once is no better). What works: join the body parts,
  drop islands under ~0.01 m^2, SOLIDIFY ~3 cm inward (open single-sided panels make the voxel remesh hole and
  sheet), voxel remesh 2.5 cm, keep faces seen from outside, pick each face's material by a ray from outside, fold to
  paint/trim/lights/plate, majority-filter 2 passes (melts seal strips), decimate uniformly to budget (weighting the
  material borders makes them ragged; a vertex-group weight of 0 locks a vertex outright), then copy UVs and vertex
  colours from the nearest source face of the same material. Lamps at LOW/VERYLOW: one quad per lamp with UVs
  least-squares fitted to the source so the lit tile still lines up.

- The wheel child drawable has HIGH/MEDIUM/LOW and **no VERYLOW** (Flags 1/1/1/0): at VERYLOW the body's wheel blocks
  stand in. Base HIGH wheel ~1/5 of the `_hi` wheel (speedo 878 vs 4375 tris), MEDIUM ~half of that, LOW 0.4–0.56 of MEDIUM.
- LOD tri ratios: base HIGH ~1/3 of `_hi`, MEDIUM 0.34-0.44 of HIGH, LOW 0.33-0.38 of MEDIUM, VERYLOW 0.21-0.28 of
  LOW. Main drawable Flags 3 (speedo) / 7 (burrito3) per LOD; `_hi` the same value at HIGH, 0 below (speedo 3/0/0/0, burrito3 7/0/0/0). Fragment UnknownC0 65280, C4 67.
- The vanilla `_hi` tyre is ~4.4k tris with the rim: tread blocks are in the tyre normal map, not geometry.
- A decimated LOD needs area-weighted normals (Blender WEIGHTED_NORMAL, face area): plain smooth normals tip round
  panel edges and ripple the paint reflection across the big decimated triangles. For LOW/VERYLOW keep only faces seen
  from outside (ray test, glass not blocking) plus a 2-3 cm margin (shuts, flanges), or the decimator spends the budget
  on inner structure and the skins collapse.

- **Budgets** that fit under 16 MiB for a detailed van: `_hi` ≤ ~200k tris, HIGH ≤ ~95k, MEDIUM ≤ ~25k, LOW ≤ ~8k,
  VERYLOW ≤ ~2k (~60 B per GPU vertex in vehicle layouts). Judge LODs at vanilla's switch distances (15 / 40 / 70 /
  140 m).
- VERYLOW wheels are baked into the body mesh on `chassis` (about 24 tris each on aleutian); don't give the wheel child a VERYLOW.
- Take LOW wheels from the stock wheel's own LOW: decimating the detailed wheel loses the spoke pattern and it brightens at the switch.
- See-through at VERYLOW: render the body black from front, both three-quarters, side, rear and top, and count the background
  pixels inside the outline, next to the stock car the body came from. Within 5% of stock is as closed as Rockstar's.
  Sampling points along the seams missed holes this found.
