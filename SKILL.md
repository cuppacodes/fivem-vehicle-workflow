---
name: fivem-vehicle-workflow
description: Build or fix add-on vehicles for FiveM / GTA V Enhanced the way Rockstar builds theirs - _hi.yft split and LODs, lamp light IDs, glass, live gauges, extras, mod kits, liveries, custom engine sound, resource files and metas, joining parts of vanilla cars or giving a stock car its own body - with CodeWalker tools that dump any vanilla vehicle to check against, limits, a symptom table and vehicle-only build audits. Use when building, fixing, renaming or packaging an add-on car, bike or van (lights or indicators dead, glass, dials, plates, bones, missing mods, nose turns with the wheels, file too big, silent engine), or when unsure how Rockstar does something on their cars.
---

# FiveM vehicle workflow

Settle vehicle conventions against Rockstar's own cars, not forum lore. The facts here were measured on vanilla `.yft`
dumps (Speedo, Burrito3, Granger, Impaler5, Seminole2, Riot2, Futo, Sultan, Asea, Minivan, ...).

**Rockstar's way is the default.** Before inventing a structure (file split, LODs, shaders, bones, metas, kit), dump a
vanilla car of the same kind and copy what it does; deviate only for a measured reason, and write that reason down.

**Fix what you find.** Fix a defect you notice in the same pass, even a small one. Only a choice that is the user's to
make (a design direction, a branch, anything outward-facing) waits for an answer.

**Texture sizes: game defaults.** Use the size vanilla uses for the same kind of asset (check a vanilla one first); no cap of our own.

## Read when

| Job | File |
|---|---|
| Splitting `_hi`, building LODs, triangle budgets | [references/lods.md](references/lods.md) |
| Badges, livery mapping, dirt, printed surfaces, lamp glow, saving a gen9 yft with szio | [references/materials.md](references/materials.md) |
| A mod kit or a part for one, lit mod lamps, beacons, hydraulics, lift or wider track, GTA's generic parts | [references/mod-kits.md](references/mod-kits.md) |
| Manifest, metas, labels, breakable windows, renaming | [references/resource-files.md](references/resource-files.md) |
| Own engine sound; engine or turbo silent | [references/engine-audio.md](references/engine-audio.md) |
| Building from code: audits, pressings, the test in the game, the repo README | [references/build-audits.md](references/build-audits.md) |
| Joining parts of different vanilla cars | [references/kitbash-joins.md](references/kitbash-joins.md) |
| A car that must not look like the stock one; new windows; proportions | [references/own-panels.md](references/own-panels.md) |
| Any fact not in here; Rockstar parts to reuse | [references/vanilla-dumps.md](references/vanilla-dumps.md) |

General model method and audits: `fivem-prop-workflow`, `references/model-audits.md`. Sollumz and gen9 facts: `blender`
skill, `references/gta5-sollumz.md`.

## Files and LODs in short

| File | Contents |
|---|---|
| `<car>_hi.yft` | Full detail, **HIGH LOD only**, streamed near the camera. No `VehicleGlassWindows`. |
| `<car>.yft` | HIGH about a third of `_hi`, then MEDIUM, LOW, VERYLOW, each a quarter to two fifths of the one before, plus the glass windows. |

Sollumz writes `_hi` by itself when a drawable model has a **VERYHIGH** LOD mesh. The switch distances live in
vehicles.meta `lodDistances`. LOW has no interior or shuts; VERYLOW is one hull on `chassis` with its own wheel blocks.

## Measured conventions

| Topic | Vanilla rule |
|---|---|
| Lamp emissive | `vehicle_lightsemissive`; light ID in **vertex colour alpha**: 1/2 headlight L/R, 3/4 tail L/R, 5/6 front indicators, 7/8 rear indicators, 9/10 brake L/R, 11 centre brake, 12/13 reverse L/R, 14 and up extra/emergency lamps (14, 15 on police3 and manana2; 18 on taxi), 0 seen on emergency strips (police3, taxi). Many cars lack some: no 9/10 on speedo, gauntlet4, cavalcade3; **no front indicators (5/6) on cavalcade3, sultan, gauntlet4**, so a nose taken from one never flashes. Your own car needs 1-8, 12 and 13 at every LOD, each on its own bone (`headlight_l`, `indicator_lf`, `reversinglight_l`, ...). |
| Plate lamps, dome lamp | No emissive ID of their own. Light comes from the `platelight` / `interiorlight` bones, so put those bones at the real lamps; give plate-lamp faces the tail ID (3) so they glow with the tails. |
| Window tint | Glass vertex alpha 255 on side/rear windows (take mod-shop tint and vehicles.meta `diffuseTint`); 0 on windscreen and lamp glass (stay clear). |
| Glass texture | `vehicle_generic_glasswindows2` (vehshare, 1024²): clear RGBA ≈ (10,26,21,43) inside window shapes, black frit (5,5,5,214) round them; the rear-window area has heater lines and an opaque right half. Never box-UV glass onto it: UV clear glass to one clear texel, put windscreen frit by distance to the glass edge. |
| Working gauges | `dials` bone (tag 16572, at origin) + geometry skinned to it using `vehicle_dash_emissive`, DiffuseSampler = `script_rt_dials_<type>` (a render target: **not embedded**), vertex colour G 12, A 0 (R and B vary by car, e.g. speedo 252, granger 244/182). `<dashboardType>` picks it: VDT_CAVALCADE → `script_rt_dials_cavalcade`, VDT_GENTAXI → `script_rt_dials_gen_taxi` (taxi, police3); also `_speedo`, `_peyote`, `_dukes` (manana2), `_sultan`. Most cars only carry a dummy RT triangle (1–2 tris); Granger (114 tris), Peyote3 (118) and Manana2 (140) map the whole cluster: copy their island UVs. HIGH LOD only (speedo's dash is 48 tris in `_hi`, 2 in the base HIGH). |
| Extras | Model on bone `extra_N`. `FLAG_EXTRAS_ALL` = all extras on at spawn, `FLAG_EXTRAS_STRONG` = they don't break off in collisions, `FLAG_EXTRAS_REQUIRE` = always spawns with at least one extra (pick which with `<requiredExtras>EXTRA_1</requiredExtras>`) (FiveM vehicle-flags docs). Toggle with `SetVehicleExtra(veh, n, disable)`: 0 = on, 1 = off. Good for removable kit (cab partitions, racks, window plugs). |
| Plates | One quad per plate at GTA's 12x6 in plate size, UV 0..1 on `vehicle_licenseplate`; mind the U flip on the rear-facing quad. |
| Door shuts | `vehicle_generic_doorshut` takes the primary paint colour. |
| Wheels | The whole wheel (tyre, rim, hub, nuts) is ONE `vehicle_tire` geometry on the wheel bone; the rim is mapped into the tyre texture (vehshare `vehicle_generic_tyrewallblack`, not embedded). Wheel parts on any other shader rendered invisible in game (FiveM Enhanced): put a custom rim on a second `vehicle_tire` material with its own small swatch texture. Tyres: reuse Rockstar's rather than modelling one: cut the tyre faces off a vanilla wheel dump (every LOD of `<car>_hi.yft` and `<car>.yft`) and scale/fit them radially round your rim, keeping UVs, normals, vertex colours and the shader params. Body spares do the same (a `vehicle_tire` geometry on a `misc_*` bone). |
| Exhaust smoke | vehicles.meta `vfxInfoName`. `VFXVEHICLEINFO_TRUCK_RIG` gives heavy black diesel smoke. `CAR_GENERIC` gives the normal light smoke. |
| Liveries (mapping, badges, dirt: materials.md) | `<car>_sign_1..N` textures in the car's own .ytd; the game swaps sign_N into DiffuseSampler2 of the paint shader (e.g. `vehicle_paint6_enveff`) on faces UV'd for it (UV1). Name them in the kit's `<liveryNames>` (text labels, `AddTextEntry` them). A transparent sign_1 makes a clean "no livery" first entry. vehicles.meta needs `FLAG_HAS_LIVERY`: without it `GetVehicleLiveryCount` is -1 and `SetVehicleLivery` does nothing, though textures, shader and UVs are right (every vanilla car with selectable liveries has it). Offline renders paint the sign anyway, so check the flag in the build. |
| Skin indices | Vanilla body geometry on Buffalo5 and Gauntlet4 (and on their Enhanced copies) uses the skeleton's own bone numbers in BlendIndices, with an identity `BoneIDs` list. A script that grafts geometry with a short list (`0,8,70,71`) makes slot 2 read as skeleton bone 2, a front hub: the nose then steers with the wheels. Rewrite to skeleton numbers as the last step before export, and check that no body vertex lands on a `wheel_*`, `hub_*` or `steering*` bone. Fault seen in game; the fix was checked in the files. |

## Names that must agree

- vehicles.meta `modelName` = the yft file name; `txdName` = the ytd; `handlingId` = handling.meta `handlingName`;
  carvariations `modelName` = the model.
- The kit name `<id>_<car>_modkit` is the same in carcols `<Kits>` and carvariations `<kits>`, and the kit id is unique
  across every resource on the server.
- **Vehicle resources are data only.** The one normal script is a client file that registers names with `AddTextEntry`.
  Every light, part and extra works from the vehicle's files. What GTA can only do from code (ride height, wheel
  offset, clearing two clashing mods) is optional and lives in the shop or a resource of its own; the car must be
  complete without it.

## Limits (GTA V Enhanced / FiveM)

| Limit | What happens |
|---|---|
| > 127 geometries in one drawable model | Enhanced client crash (found in builds; no public doc). Assert it per model in the build. |
| ~128 materials (shaders) per drawable | Crash reports at 128 (community; unconfirmed). Fold tiny parts onto existing materials. |
| 16 MiB physical or virtual memory per file (yft and ytd alike) | FiveM "oversized asset" warning and streaming hitches. Split `_hi.yft`, drop embedded, unused and duplicate textures, or split the ytd. Keep the sizes vanilla uses. |
| Many pictures in one `.ytd` | The 16 MiB is counted **unpacked**, not on disk. For props, split it: each archetype's `<textureDictionary>` in the `.ytyp` names its own `.ytd`. |
| gen8 file in `stream_enhanced/` (or gen9 in `stream/`) | Not loaded, or a crash. Convert, then check the file versions. |

The gen8 → gen9 route is Sollumz XML → binary → Alchemist, or Sollumz 2.8+ native binary export.

## Symptoms → causes

| In game | Usual cause |
|---|---|
| Lamp never lights, or lights with the wrong function | Lamp faces not on `vehicle_lightsemissive`, or the wrong vertex-colour alpha ID (table above). |
| Indicators seem dead | At noon the amber doesn't show, on stock cars either. Test at night, engine on, headlights off, a stock car with IDs 5-8 beside it, about 12 pictures at uneven gaps (0.3-0.7 s). If the stock car doesn't flash in them, the test says nothing. Front only: the donor nose may have no 5/6 faces. |
| Nose, trim or bonnet turns with the front wheels | Skin indices from a short bone list (table above). |
| Mod lamps (spot / fog lamps on a bar) never light | Not on `vehicle_lightsemissive` with alpha 14-17, or the mod yft has no `extralight_N` bone (mod-kits.md). |
| Mod glass looks patchy or frosted | Box UVs on the glass shader: put the lens faces on the clear texel. |
| Lamp texture missing after joining parts in Blender | `object.join` keeps only the active object's UV maps: give every part the same UV map names first. |
| Surface white, untextured or black | Texture named in the yft but missing from the `txdName` ytd (`kitdump file` on the gen8 copy lists the names). Or the name came from the Blender image name, not `image.filepath`. |
| Panels see-through from some angles | Single-sided faces seen from behind: the game culls back faces and Blender previews don't. Run the see-through audit. |
| Flickering stripes (z-fighting) | Two parts' faces coplanar within ~0.05 mm. |
| Livery bought or set but never shows (`GetVehicleLiveryCount` -1) | vehicles.meta lacks `FLAG_HAS_LIVERY`. |
| Mod shop shows nothing or the wrong parts | Kit name mismatch between carcols and carvariations, a duplicate kit id, or no `modkit` on the model. |
| Mod part floats or faces backwards | Geometry not in the attach bone's local space, or the bone is rotated (mod-kits.md, Bone rotation). |
| Stock part still shows under a mod | The stock part is not on its own bone listed in `turnOffBones`. |
| Wheels missing close up (the game still counts them) | `<car>_hi.yft` has empty wheel children: the body had a VERYHIGH mesh, the wheel didn't. Give the wheel one too (its HIGH mesh will do, e.g. on a bike template) and check the `_hi` file's wheel children for geometry. The base file and an offline drawing of it look fine, so they don't show the fault. |
| Window never shatters | Export log warned and skipped it: no physics on the bone, no Car Glass collision, Shattermap mode No, or no `VEHICLE VEHGLASS` geometry on that bone at HIGH. |
| Dash black, or a compressed-texture warning | `script_rt_*` shipped compressed, or the dial geometry is not on the `dials` bone and `vehicle_dash_emissive`. |
| Engine silent | Missing `<ContainerPaths>` in the dat54, or the `.awc` path or `data_file` lines are wrong. |
| No turbo sound once the Turbo upgrade is fitted | The engine's `UpgradedTurboWhine` / `UpgradedDumpValve` are `null_sound` (van templates). Fill them in (engine-audio.md). |
| Car looks small next to GTA traffic at real size | Vanilla compacts are real size by wheelbase (Futo 2.389 m vs AE86 2.400, Dilettante 2.675 vs Prius 2.700, Panto 1.800 vs ForTwo 1.812), but a small real-size van still read small in game (+5% was not enough). Don't guess a factor: dump the vanilla vans with kitdump `yft` and read the `wheel_lf` / `wheel_lr` bone translations (wheelbase = y difference, track = 2 x x). Vans: Minivan 2.97 m / 1.70, Speedo 3.28 / 1.73, Rumpo 3.54 / 1.84, Burrito3 3.82 / 1.96. Scale uniformly at export to land on the nearest class (a compact van: the Minivan's wheelbase), keep plates at 12 x 6 in, and keep vehicles.meta `wheelScale` equal to the tyre radius after the scale. |
| Car pops or goes blocky too early | LOD switch distances in vehicles.meta `lodDistances`, or a level with no mesh (a model with no mesh at a LOD level is not drawn at that range). |
| Daylight through the car far away, though you added blocking faces | Their material's texture has alpha 0 (a `blank.dds`), so they are discarded. Use an opaque one. |
| Small dark trim shows light grey | Its UVs sit on a light corner of a shared texture (`vehicle_generic_detail2`): move them to a dark texel. |
| Crash on spawn (Enhanced only) | > 127 geometries in one model, too many materials, or the wrong generation in the stream folder. |

## Building a vehicle from code

Script the build (source model -> Blender rig and materials -> Sollumz export -> binaries -> resource) so every change is
a rebuild, and check offline before the game. Parts another car could use (engines, wheels, fittings, cargo) go in a
parts library of their own; the `asset-library` skill (if installed) says where.

- **Vehicle viewpoints:** look from the seats, the load area and where a player stands (eye ~1.6 m, 3–4 m away), with
  doors and bonnet open as well as closed.
- **Verify the export** (on top of the general list): bone list, `VehicleGlassWindows` count, metas parse, both
  `<car>.yft` and `<car>_hi.yft` under 16 MiB.
- **Reuse Rockstar parts:** the vanilla tyre, steering wheels, knobs and plate parts (mod-kits.md, generic parts).
- **No baked wear on any part (user rule, always):** every stock part and mod is built clean: body paint, a second
  paint on the secondary layer for bars, racks, brackets and decks (`matDiffuseColor` (2, 2, 2); Sollumz
  `mat.sz_paint_layer = "SECONDARY"`), chrome, galv, rubber, wood, canvas, fresh enamel colours. Rust, grime and chips
  come only from liveries (the paint shader's `DiffuseSampler2`, `<car>_sign_N`), so parts stay reusable on other cars
  and the look is the player's pick. Clean a donor model's worn textures (worn paint, worn chrome, rusty atlases) at
  build time, and name material keys after finishes (`paint`, `paint2`, `chrome`), never `rust`.
- LOD meshes from a script: vertex weights live on the mesh, so add the bone's vertex group once per LOD mesh (make each one
  `o.data` in turn), and leave `o.data` on the HIGH mesh at the end: Sollumz exports the active level from `o.data`.
- Light colours bleach in GTA's midday sun: a wood at sRGB 0.83 looked pale yellow in game and right in Blender. Judge the
  albedo in game.

## Before you call it done

1. The offline audits ([references/build-audits.md](references/build-audits.md)) are clean, or each finding left has a reason.
2. The `review-gate` skill (if installed): mesh checks, fixed renders, independent judges.
3. The test in the game, on a fresh join (list in build-audits.md). With `fivem-local-harness`, take its lock first and
   close the game afterwards.
4. The `stop-check` skill (if installed). Report every check with its output, and name what was not checked.
