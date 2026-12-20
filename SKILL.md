---
name: fivem-vehicle-workflow
description: Build or fix add-on vehicles for FiveM / GTA V Enhanced the way Rockstar builds theirs - vanilla vehicle conventions (Rockstar's way is the default for every asset; _hi.yft split and LODs, lamp light IDs, glass tint alpha, live-gauge render targets, extras flags, exhaust smoke vfx, custom granular engine audio format, add-on resource files and metas, mod kits) plus CodeWalker tools that dump any vanilla .yft, kit and meta to check them, a symptom table, and the vehicle-only build audits (general model method in fivem-prop-workflow). Use when building or fixing an add-on/FiveM vehicle (lights, glass, dials, extras, partitions, plates, bones, mod kits, liveries, LODs and file size, see-through and z-fight audits, engine sound) or when unsure how Rockstar does something on their cars; check vanilla instead of guessing.
---

# FiveM vehicle workflow

Settle vehicle conventions against Rockstar's own cars, not forum lore. The facts below were measured from
vanilla `.yft` dumps (Speedo, Burrito3, Granger, Impaler5, Seminole2, Riot2, Futo, Sultan, Asea, Minivan, ...).

**Rockstar's way is the default.** These are assets for Rockstar's game: build them the way Rockstar builds their
own cars (file split, LOD structure, shaders, bones, metas, mod kits). Before inventing a structure, dump a vanilla
car of the same kind and copy what it does; deviate only for a measured reason, and write that reason down.

**Fix what you find.** When a build or a render shows a defect (even a low-priority one you noticed while doing
something else), fix it in the same pass instead of parking it for the user, unless they say to wait. Only a choice
that is theirs to make (a design direction, a branch, anything outward-facing) waits for an answer. Before you hand
back, run the `stop-check` skill (if installed): it is this rule applied at the exit.

**Texture sizes: game defaults.** Use the size vanilla uses for the same kind of asset (check a vanilla one first); no cap of our own.

## Model files and LODs (measured on vanilla speedo / burrito3)

| File | Contents |
|---|---|
| `<car>_hi.yft` | Full-detail model, **HIGH LOD only** (speedo 45k tris / 37k verts, burrito3 43k / 37k). Same skeleton, bounds and physics children as the base file; no `VehicleGlassWindows`. Streamed only near the camera. |
| `<car>.yft` | HIGH about a third of `_hi` (speedo 14k tris), then MEDIUM ~1/3 of that (4.8k), LOW (1.8k), VERYLOW (0.4k), plus the glass windows. Resident for every instance. |

- Drawable `LodDist*` are 9998; the switch distances live in vehicles.meta `lodDistances` (speedo 15 / 40 / 70 / 140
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

## Measured conventions

| Topic | Vanilla rule |
|---|---|
| Lamp emissive | `vehicle_lightsemissive`; light ID in **vertex colour alpha**: 1/2 headlight L/R, 3/4 tail L/R, 5/6 front indicators, 7/8 rear indicators, 9/10 brake L/R, 11 centre brake, 12/13 reverse L/R, 14 and up extra/emergency lamps (14, 15 on police3 and manana2; 18 on taxi), 0 seen on emergency strips (police3, taxi). |
| Plate lamps, dome lamp | No emissive ID of their own. Light comes from the `platelight` / `interiorlight` bones, so put those bones at the real lamps; give plate-lamp faces the tail ID (3) so they glow with the tails. |
| Window tint | Glass vertex alpha 255 on side/rear windows (take mod-shop tint and vehicles.meta `diffuseTint`); 0 on windscreen and lamp glass (stay clear). |
| Glass texture | `vehicle_generic_glasswindows2` (vehshare, 1024²): clear RGBA ≈ (10,26,21,43) inside window shapes, black frit (5,5,5,214) round them; the rear-window area has heater lines and an opaque right half. Never box-UV glass onto it: UV clear glass to one clear texel, put windscreen frit by distance to the glass edge. |
| Working gauges | `dials` bone (tag 16572, at origin) + geometry skinned to it using `vehicle_dash_emissive`, DiffuseSampler = `script_rt_dials_<type>` (a render target: **not embedded**), vertex colour G 12, A 0 (R and B vary by car, e.g. speedo 252, granger 244/182). `<dashboardType>` picks it: VDT_CAVALCADE → `script_rt_dials_cavalcade`, VDT_GENTAXI → `script_rt_dials_gen_taxi` (taxi, police3); also `_speedo`, `_peyote`, `_dukes` (manana2), `_sultan`. Most cars only carry a dummy RT triangle (1–2 tris); Granger (114 tris), Peyote3 (118) and Manana2 (140) map the whole cluster: copy their island UVs. HIGH LOD only (speedo's dash is 48 tris in `_hi`, 2 in the base HIGH). |
| Extras | Model on bone `extra_N`. `FLAG_EXTRAS_ALL` = all extras on at spawn, `FLAG_EXTRAS_STRONG` = they don't break off in collisions, `FLAG_EXTRAS_REQUIRE` = always spawns with at least one extra (pick which with `<requiredExtras>EXTRA_1</requiredExtras>`) (FiveM vehicle-flags docs). Toggle with `SetVehicleExtra(veh, n, disable)`: 0 = on, 1 = off. Good for removable kit (cab partitions, racks, window plugs). |
| Plates | One quad per plate at GTA's 12x6 in plate size, UV 0..1 on `vehicle_licenseplate`; mind the U flip on the rear-facing quad. |
| Door shuts | `vehicle_generic_doorshut` takes the primary paint colour. |
| Wheels | The whole wheel (tyre, rim, hub, nuts) is ONE `vehicle_tire` geometry on the wheel bone; the rim is mapped into the tyre texture (vehshare `vehicle_generic_tyrewallblack`, not embedded). Wheel parts on any other shader rendered invisible in game (FiveM Enhanced): put a custom rim on a second `vehicle_tire` material with its own small swatch texture. Tyres: reuse Rockstar's rather than modelling one: cut the tyre faces off a vanilla wheel dump (every LOD of `<car>_hi.yft` and `<car>.yft`) and scale/fit them radially round your rim, keeping UVs, normals, vertex colours and the shader params. Body spares do the same (a `vehicle_tire` geometry on a `misc_*` bone). |
| Exhaust smoke | vehicles.meta `vfxInfoName`. `VFXVEHICLEINFO_TRUCK_RIG` gives heavy black diesel smoke. `CAR_GENERIC` gives the normal light smoke. |
| Badges | `vehicle_badges` (speedo): DiffuseSampler **and** SpecSampler both `<car>_badges` (RGBA atlas, alpha cuts the shapes), BumpSampler `<car>_badges_n`; bumpiness 2, specMapIntMask 1, reflectivePower 0.4, specularFalloffMult 200, specularFresnel 0.75. HIGH and MEDIUM only (gone at LOW). Painted-on graphics (stripes, roof dirt) use `vehicle_decal` instead, in every LOD (reflectivePower 0.1). |
| Liveries | `<car>_sign_1..N` textures in the car's own .ytd; the game swaps sign_N into DiffuseSampler2 of the paint shader (e.g. `vehicle_paint6_enveff`) on faces UV'd for it (UV1). Name them in the kit's `<liveryNames>` (text labels, `AddTextEntry` them). A transparent sign_1 makes a clean "no livery" first entry. |
| Livery UVs | Check UV1 on the end faces and recesses, not only the flat sides: a transparent sign_1 hides a broken map until the first real print. For a body with rounded ends, take U from the distance along the outline (not from Y alone) so a print wraps round the nose. GTA gives a new vehicle a random livery: always call `SetVehicleLivery(veh, 0)` for a clean one. |
| Dirt on a custom body | The dirt picture is read at **TexCoord0 by `vehicle_paint3`, paint2/4/6 and `vehicle_decal2`**, at TexCoord1 by `vehicle_mesh`, paint1 and `vehicle_tire` (Sollumz `szio/gta5/Shaders.xml`; a dirt layout in the wrong one smears into streaks in game). The game ignores `dirtColor` in the file and paints its own grey (.23 .22 .20, measured in game). Brown mud therefore needs its own see-through layer over the body. |
| Print on a tinted surface | A texture on a primary-tinted `vehicle_mesh` turns the paint colour. Put the print on its own layer instead: a mod part with the same faces lifted 0.8 / 1.5 / 3 mm per LOD on `vehicle_decal` (material copied from a vanilla one). `vehicle_decal` has no dirt input, so the print stays clean on a dirty vehicle. Built offline, not yet seen in game. |
| Saving a gen9 yft with szio | `_save_shader_group_g9` fails with "float cannot be interpreted as an integer" on `matDiffuseSpecularRampEnabled` and `bDebugDisplayDamageMap/Scale`: drop those three from the shader's parameters first, the reloaded file has the same values. |

**Lamp glow** (`lightSettings` in carvariations picks a vanilla carcols `<Lights>` id; 208 of them, no need for your own).
Read `numCoronas` as well as the sizes: 2 or more draws separate dots spread over car-lamp width, which float beside a small
lamp. Id 1 has a 1.2 near tail glow (two big blobs on anything smaller than a car); 212 (`xtreme`) has 3 dots per tail lamp and
2 per headlight: both looked wrong on a 20 cm wide board. One glow per lamp: 0 (`default`, near size 0, far 8), 5 (`pedal
bikes`, tail 0.4), 163 (`jester4`, no tail glow, head 0.6).

**A riderless motorbike-type vehicle leans 15 degrees** (kickstand), even when its position is frozen: set its rotation after
placing it. Attached to another entity it stands straight.

**A ped attached to a moving prop or vehicle shuffles its feet** (up to 30 cm, about once a second) even with a clip playing: it
keeps trying to turn to its old heading. Call `SetPedDesiredHeading(ped, GetEntityHeading(ped))` every frame while attached.

## Custom engine sound (granular), read from vanilla with CodeWalker

**Chain:** vehicles.meta `audioNameHash` → dat151 `CarAudioSettings` of that name, which links to two things.

- `.Engine` → `VehicleEngineAudioSettings`. This holds the turbo whine, ignition and gear whine. The Hauler's diesel
  turbo whine is `hash_11CD1928`.
  - **Turbo upgrade (mod 18) swaps in the `Upgraded*` fields.** Left as `null_sound` / 0, fitting the turbo silences
    it. Vanilla (254 engines tallied): `TurboWhine` null on nearly all, `UpgradedTurboVolumeBoost` 700,
    `DumpValveProb` 100, `UpgradedDumpValve` `hash_C0108E98` (most) or `hash_6E002307` (the tuner flutter: futo,
    blista2, sultan, issi2, elegy2). `UpgradedTurboWhine`: `hash_F4BC47C5` sedans and compacts, `hash_E159A100`
    classics and muscle, `hash_D7E28E12` muscle and sports. Buses, emergency vehicles, trucks and the Rumpo/van
    templates leave them all null, so check this when you copy a van's settings.
- `.GranularEngine` → `GranularEngineAudioSettings`, whose `EngineAccel` points to a dat54 `GranularSound`.
  - That sound has six channels: engine/exhaust × accel/decel/idle.
  - Each channel is `ContainerName` = `dlc_x/name` (the `.awc`) plus a stream name.
  - `GranularClock` = [accel min, max], [idle, idle], in Hz.
  - `ExhaustAccel` is just an EnvironmentSound with ChannelID 1, e.g. `hash_C5E111FE`.

**Streams:** in the `.awc` they are 48 kHz mono PCM, roughly 8 s per accel or decel sweep and about 1 s of idle.

**Grains:** one grain is one engine cycle (720° of crank), so for any 4-stroke the grain frequency is rpm/120.
Each grain row holds:

- the sample offset;
- the cycle Hz, smoothed: rising on accel, falling on decel, flat on idle;
- the peak |int16| in the grain;
- a 21-grain centred moving average of that peak.

**Loops:** lists of consecutive grain indices at steady RPM. There are 5–7 per accel or decel stream and none in
idle.

**ContainerPaths (silent engine if missing):** the dat54 must list every `.awc` its sounds stream from, right after
`<Version>`: `<ContainerPaths><Item>DLC_X\name</Item></ContainerPaths>` (uppercase DLC folder, backslash). Working
packs have it; without it the game loads the rel but the engine was silent (found in a build; not in public docs).

**FiveM:**

- Add `files {}` entries for the `.rel` and `.awc` files.
- `data_file 'AUDIO_GAMEDATA' 'audioconfig/x_game.dat'`
- `data_file 'AUDIO_SOUNDDATA' 'audioconfig/x_sounds.dat'`
- `data_file 'AUDIO_WAVEPACK' 'sfx/dlc_x'`
- The server log line "references data file 'audioconfig/x_sounds.dat' ... that does not exist" is normal for every
  audio pack (the client maps `.dat` to the `.dat54.rel` / `.dat151.rel` files): not the cause of silence.

**Templates:** the vanilla Rumpo items (van_1_eur_4cyl) and the Valentines B-Type (a DLC car with its own granular
engine).

**Tools:** CodeWalker.Core `XmlAwc.AwcYft` / `XmlRel.GetRel` build these from XML. Rels round-trip byte-identical;
awc files are the same content but not the same bytes.

**Making one from a recording:** track RPM through the recording (pitch of the firing frequency), cut grains at one
engine cycle each (refine the cut points by correlation with the neighbouring grain), splice accel/decel sweeps from
pieces at matching RPM, write the grain table and loops, build the rel/awc with CodeWalker.Core, and render an
offline preview (replay the grains along a fake RPM curve) to listen to before any game test. Use a recording you
have the rights to (CC0 or your own).

## Mod kit parts (read from youga3/speedo4/blista2 kits and their mod yfts)

- Each visible mod is its own `<car>_<part>.yft`: a one-bone fragment (root `<car>_<part>_ng`, tag 0, identity, flags
  RotX/Y/Z TransX/Y/Z), one drawable with HIGH/MED/LOW, rigid models (HasSkin 0, BoneIndex 0) and no embedded
  textures, so the parts use the car's .ytd.
- Geometry is in the attach bone's local space. Vehicle bones carry only a translation (e.g. youga3 `bumper_f` at
  -0.95, 2.27, -0.43). For `chassis` that is vehicle space.
- Vanilla mod yfts carry an empty physics LOD (a composite with one None child). Sollumz skips physics when there are
  no bounds, and that loads fine as an add-on.
- carcols `visibleMods` item: modelName, modShopLabel (text label), linkedModels, turnOffBones (stock bones to hide,
  e.g. `bumper_f` or `misc_a`), type (VMT_*), bone, collisionBone (`chassis` or `mod_col_N`), cameraPos
  VMCP_DEFAULT, audioApply 1.0, weight 20, turnOffExtra false, disableBonnetCamera false, allowBonnetSlide true.
- `slotNames` items `<slot>VMT_ROOF</slot><name>LABEL</name>` rename slots. The name is a text label, so
  `AddTextEntry` both mod and slot labels client-side for add-ons.
- A mod that replaces stock geometry puts that geometry on a `misc_*` bone and hides it with turnOffBones. Exhaust
  mods may bring their own `exhaust_N` bones for smoke.
- **Lit mod lamps** (futo2_foglights on VMT_GRILL / `bumper_f`, youga3_lightbar): the lit face is on
  `vehicle_lightsemissive` with vertex alpha 14-17 (= extra lights 1-4), and the mod yft carries its own
  `extralight_N` bones (children of its root, tags 51309-51312, which Sollumz derives from the name) at the lamps,
  rotated to aim. No meta flags. GTA decides when extra lights come on.
- **Head and tail lamps work on any bone, and on a mod part** (tested in game on an add-on bike): faces on
  `vehicle_lightsemissive` with alpha 1-4 light up when they sit on a `misc_*` bone, and in a mod yft that replaces the tail.
  The glow and the light cast still come from the car's own `headlight_*` / `taillight_*` bones, wherever the mod puts its lens.
- **Flashing beacons** are never on a mod part in vanilla (no mod yft carries siren bones). They are sirens on the
  base car: bones `siren1..` (tags 24999+, the spinning part: reflector / bulb) and `siren_glass1..` (63112+, the
  dome), identity rotation, flags RotX/Y/Z, under chassis (towtruck, airtug) or, for an optional lightbar, under an
  `extra_N` bone (police cars) so the shop's extra switch takes them away. carvariations `sirenSettings` 9 =
  `orange_globes` (amber rotators, towtruck / airtug). No emergency flag; CarAudioSettings `<SirenSounds />` empty
  gives lights with no siren sound (towtruck). The horn key switches them. Airtug lamps: `vehicle_lightsemissive`,
  alpha 0. Vanilla police "light" mods are VMT_CHASSIS4 visuals with extralights; VMT_LIGHTBAR is unused in vanilla.
  Don't draw beacons from a script: users expect vehicle resources with no gameplay code.
- **Bicycles have no mod kit, motorbikes do** (read in game, Enhanced): `GetNumModKits` is 0 on bmx, cruiser, scorcher,
  fixter and tribike, 1 on faggio and zombiea (17 slots). Custom RGB paint reads back on all of them. A small rideable
  with swappable parts should be a motorbike type; with collision off it also attaches to an entity or a ped's hand,
  mods and paint included.
- **One mod per slot**: to let parts go on together, give them separate slots (rename them with slotNames). A slot
  holding two kinds of part can also offer "both": a copy of one part's model whose linkedModels bring the other's
  models. A model used as a link must be listed in linkMods (model + bone), even if it is a visible mod as well.
- Mod lenses on the glass shader need the same one-clear-texel UVs as the car's own lamp glass: box UVs land on the
  glass texture's frit and heater lines.

- Hydraulics (Benny's lowriders peyote3, manana2, glendale2, eudora): vehicles.meta `FLAG_HAS_LOWRIDER_HYDRAULICS`
  plus four kit statMods `VMT_WHEELS_REAR_OR_HYDRAULICS` (modifier 25/50/75/100, weight 0, empty identifier). Mod type
  24 is also a bike's rear wheel, so shops may label it "Rear Wheels": give the kit a slotName for that slot.
  Mod type 38 (`VMT_HYDRO`) is the visible pump/battery dressing, not the function.
- Suspension statMods are never negative in vanilla (no lift via the kit): common sets (10,20,30,40) (56 of 229
  kits), (5,10,15,20) and (10,15,20,25); peyote3 and manana2 kits have none; youga3 (2,4,7,10), everon (25,50,75,100); max 300. A lift is a script's drawn ride height
  (`SetVehicleSuspensionHeight`; the sign and when GTA resets it are from a build, not docs, so re-apply it).
  Mods can't move wheels either: wider track = `SetVehicleWheelXOffset`, re-applied often (the game resets it)
  and not networked (each client applies it, e.g. from a state bag).

## Generic mod parts GTA already ships (check these before modelling a custom one)

Benny's "GENERIC SUPERMOD" sets are self-contained yfts (embedded textures) that any kit lists by name. peyote3's
kit (`424_peyote3_modkit`, dlc_patch mpsum carcols) carries all of them. Each needs the right bone in the car:

| Set | Models, labels | Slot, bone, turnOffBones | Bone-local placement |
|---|---|---|---|
| Steering wheels | `chistwheel_smod1-16`, `SMOD_STEER%d` | STEERING, `steeringwheel`, hides `steeringwheel` | rim in the bone's XZ plane, r 0.172, centred; hub dishes +Y (toward the dash) |
| Gear knobs | `knob_smod1-15`, `SMOD_KNOB%d` | KNOB, `misc_m`, none | brings its own crank: a rod from the bone origin to (x 0.1675, z 0.083), then a stem up to a 46 mm ball (centre z ~0.16). Put the bone where a crank can start (a console, the stock rod's top) and turn it about Z to aim the crank |
| Plate surrounds | `plate_smod1-13`, `SMOD_PLTH%d` | PLTHOLDER, `misc_n` (manana2 `misc_l`), none | 0.33 x 0.17 frame in XZ, faces -Y (rear plate), y -0.019..0.014 about the plate face |
| Vanity front plates | `vplate_smod1-16`, `SMOD_VPLT%d` | PLTVANITY, `misc_e` (manana2 `misc_k`), hides it (the stock front plate) | 0.306 x 0.154 quad in XZ at y -0.002..0 |
| Plaques | `chiplak_smod1-22` | PLAQUE, `misc_j`, none | 0.47 x 0.43 in XZ (rear parcel shelf) |
| Bobbleheads | `bobble_<x>_head` + linkMod `bobble_<x>_body` (45) | INTERIOR2, head on `bobble_head`, body on `bobble_base` 8 cm below (both children of chassis, tags 25386 / 45722); labels `BOBBLE_<X>`, except `bobble_imp_head` = `BOBBLE_IMP1` | head z ~-0.02..0.07, body z ~-0.03..0.09 (varies per figure); ~19 cm tall in all |

Bones are per car: check the car's own kit (`kitdump meta`) before copying one.
Other families (`euro_stwheel`, `futo2_stwheel`, ...) are per car (shared only with that car's drift version).
**Bone rotation:** vanilla parts sit in their bone's frame, and Sollumz exports the Blender bone's rotation as is. A
kitbash's bones may be turned (e.g. `misc_*` bones turned 180° about Z): a part on a bone copied from one of those faces
backwards. Build their bones from an unturned template, check the exported yft with kitdump `file`, and test-fit by
importing the vanilla yft XML (kitdump `yft`, renamed `.yft.xml`) with `bpy.ops.sollumz.import_assets` at the bone.
**Steering bone convention:** vanilla `steeringwheel` is rotated about X to the column tilt (manana2 -17.7 deg, peyote3
-18.8 deg): wheel in its XZ plane, local +Y up the column. GTA spins the wheel about that axis, so the bone must
match the real wheel's tilt or the wheel wobbles when steering (and generic wheels sit at the wrong angle).

## Renaming an add-on vehicle

The model name is in more places than the spawn code: the .yft/_hi.yft/.ytd file names and every mod yft
(`<car>_<part>.yft`); vehicles.meta `modelName`, `txdName`, `handlingId`, `gameName` (+ `vehicleMakeName`; both are text
labels: `AddTextEntry` them), `txdRelationships` child; handling.meta `handlingName`; carvariations `modelName` and the
kit name (`<id>_<car>_modkit`, also in carcols); textures named after the car (`<car>_sign_N` liveries must follow the
new name); the Sollumz fragment / armature object name. Keep the kit id. On the server: with nobody connected,
`stop` the old resource, delete its folder, `refresh`, `ensure` the new one (log: "Resource 'old' no longer exists on
disk, removing" then "Started resource new").

## Add-on resource: files and metas

```lua
fx_version 'cerulean'
game 'gta5'
files { 'data/**/*.meta' }
data_file 'HANDLING_FILE'           'data/handling.meta'
data_file 'VEHICLE_METADATA_FILE'   'data/vehicles.meta'
data_file 'CARCOLS_FILE'            'data/carcols.meta'
data_file 'VEHICLE_VARIATION_FILE'  'data/carvariations.meta'
data_file 'VEHICLE_LAYOUTS_FILE'    'data/vehiclelayouts.meta'  -- only if the car brings its own layouts
```

Models and textures go in `stream/` (gen8) and, for GTA V Enhanced, gen9 copies in `stream_enhanced/`.

- **Names that must agree:** vehicles.meta `modelName` = the yft file name; `txdName` = the ytd; `handlingId` =
  handling.meta `handlingName`; carvariations `modelName` = the model.
- **Mod kit:** the kit name (convention `<id>_<car>_modkit`) is written in carcols `<Kits>` and carvariations
  `<kits>`. The two must match exactly, and the numeric kit `<id>` must be unique across every resource on the
  server. A clash or a mismatch makes the mods missing in the shop.
- **Text labels:** `gameName`, `vehicleMakeName`, mod and slot labels and livery names are labels. Register them
  client-side with `AddTextEntry`; unregistered ones show as `NULL` or the raw label. Keep them in a names-only
  `vehicle_names.lua`, as add-on packs do: a vehicle resource carries no gameplay scripts (every part, light and
  extra works from the vehicle's files; what needs code is done the vanilla way or dropped).
- **Livery template:** ship the livery UV layout with the resource (e.g. `livery/<car>_livery_template.png` + a README
  of the bands and orientation; the game ignores the folder). Generate it in the build from the exported model's UV1
  of the outward paint faces, so it always matches the shipped mesh.
- **Copy a vanilla car of the same class** for vehicles.meta, handling.meta and carvariations, then change only what
  you mean to (`kitdump meta <model>` finds the files). Keep vanilla `lodDistances` unless measured otherwise.
- **Bones:** Sollumz 2.9 computes each bone's tag from its name (a hash; the root is 0) unless the bone has **Use
  Manual Tag** set. Vanilla tags match their names, so new bones get correct tags by name. Bones copied from an import
  can carry manual tags: check them. (Older Sollumz had an export option "Auto Calculate Bonetags in Drawable"
  instead.)
- **Breakable windows** (Sollumz docs and 2.9.1 export code): the pane mesh uses `VEHICLE VEHGLASS` (inner face
  `VEHICLE VEHGLASS INNER`) and is skinned to a bone with physics enabled. A collision Bound Geometry on that bone uses
  a Car Glass material (Bulletproof = unbreakable), attached by a Copy Transforms constraint, with **Shattermap mode**
  Auto (needs PyMateria), Manual, or Simple (no shattermap, no residual glass: siren glass). Missing pieces are skipped
  with a warning in the export log, so read it, then count `VehicleGlassWindows` items in the exported XML.
- **Render targets:** `script_rt_*` textures (dials, screens) are normally not in your ytd at all, because the game
  supplies them. If a placeholder must ship, make it uncompressed A8R8G8B8: a compressed one logs "was set to a
  compressed texture format" (forum). A DXT5 one on Enhanced was also blamed for `ERR_GFX_STATE` (one report, not
  confirmed).

## Limits (GTA V Enhanced / FiveM)

| Limit | What happens |
|---|---|
| > 127 geometries in one drawable model | Enhanced client crash (found in builds; no public doc). Assert it per model in the build. |
| ~128 materials (shaders) per drawable | Crash reports at 128 (community; unconfirmed). Fold tiny parts onto existing materials. |
| 16 MiB physical or virtual memory per file (yft and ytd alike) | FiveM "oversized asset" warning and streaming hitches. Split `_hi.yft`, drop embedded textures, shrink the ytd. |
| Many pictures in one `.ytd` | The 16 MiB is counted **unpacked**, not on disk. For props, split it: each archetype's `<textureDictionary>` in the `.ytyp` names its own `.ytd`. |
| gen8 file in `stream_enhanced/` (or gen9 in `stream/`) | Not loaded, or a crash. Convert, then check the file versions. |

The gen8 → gen9 route is Sollumz XML → binary → Alchemist, or Sollumz 2.8+ native binary export (see `blender` skill,
`references/gta5-sollumz.md`).

## Symptoms → causes

| In game | Usual cause |
|---|---|
| Lamp never lights, or lights with the wrong function | Lamp faces not on `vehicle_lightsemissive`, or the wrong vertex-colour alpha ID (table above). |
| Mod lamps (spot / fog lamps on a bar) never light | Not on `vehicle_lightsemissive` with alpha 14-17, or the mod yft has no `extralight_N` bone (Mod kit parts). |
| Mod glass looks patchy or frosted | Box UVs on the glass shader: put the lens faces on the clear texel. |
| Lamp texture missing after joining parts in Blender | `object.join` keeps only the active object's UV maps: give every part the same UV map names first. |
| Surface white, untextured or black | Texture named in the yft but missing from the `txdName` ytd (`kitdump file` on the gen8 copy lists the names). Or the name came from the Blender image name, not `image.filepath`. |
| Panels see-through from some angles | Single-sided faces seen from behind: the game culls back faces and Blender previews don't. Run the see-through audit. |
| Flickering stripes (z-fighting) | Two parts' faces coplanar within ~0.05 mm. |
| Paint looks dirty or blotchy after a wash, glass looks dented; fine in Blender | Sollumz triangulated quads at export and re-read the custom normals against the new triangles (`blender` skill, `references/gta5-sollumz.md`). Triangulate first keeping normals. |
| Dark triangle or shading step at the end of a crease | A sharp edge that stops part-way along the fold: continue it while the fold stays above ~8 deg (`references/build-audits.md`, Editing a finished body mesh). |
| Mod shop shows nothing or the wrong parts | Kit name mismatch between carcols and carvariations, a duplicate kit id, or no `modkit` on the model. |
| Mod part floats or faces backwards | Geometry not in the attach bone's local space, or the bone is rotated (Bone rotation above). |
| Stock part still shows under a mod | The stock part is not on its own bone listed in `turnOffBones`. |
| Window never shatters | Export log warned and skipped it: no physics on the bone, no Car Glass collision, Shattermap mode No, or no `VEHICLE VEHGLASS` geometry on that bone at HIGH. |
| Dash black, or a compressed-texture warning | `script_rt_*` shipped compressed, or the dial geometry is not on the `dials` bone and `vehicle_dash_emissive`. |
| Engine silent | Missing `<ContainerPaths>` in the dat54, or the `.awc` path or `data_file` lines are wrong. |
| No turbo sound once the Turbo upgrade is fitted | The engine's `UpgradedTurboWhine` / `UpgradedDumpValve` are `null_sound` (van templates). Fill them in (engine sound section). |
| Car looks small next to GTA traffic at real size | Vanilla compacts are real size by wheelbase (Futo 2.389 m vs AE86 2.400, Dilettante 2.675 vs Prius 2.700, Panto 1.800 vs ForTwo 1.812), but a small real-size van still read small in game (+5% was not enough). Don't guess a factor: dump the vanilla vans with kitdump `yft` and read the `wheel_lf` / `wheel_lr` bone translations (wheelbase = y difference, track = 2 x x). Vans: Minivan 2.97 m / 1.70, Speedo 3.28 / 1.73, Rumpo 3.54 / 1.84, Burrito3 3.82 / 1.96. Scale uniformly at export to land on the nearest class (a compact van: the Minivan's wheelbase), keep plates at 12 x 6 in, and keep vehicles.meta `wheelScale` equal to the tyre radius after the scale. |
| Car pops or goes blocky too early | LOD switch distances in vehicles.meta `lodDistances`, or a level with no mesh (a model with no mesh at a LOD level is not drawn at that range). |
| Crash on spawn (Enhanced only) | > 127 geometries in one model, too many materials, or the wrong generation in the stream folder. |

## Sollumz (Blender) export quirks

Shared with every GTA asset: `blender` skill, `references/gta5-sollumz.md` (texture names from `image.filepath`, the
V flip, `create_shader`, bone flags and vertex groups, fake users, gen9).

Setting LOD meshes from a script: vertex weights live on the mesh, so add the bone's vertex group once per LOD mesh (make each
one `o.data` in turn), and leave `o.data` on the HIGH mesh at the end: Sollumz exports the active level from `o.data`.

Light colours bleach in GTA's midday sun: a wood at sRGB 0.83 looked pale yellow in game and right in Blender. Judge the
albedo in game.

## Building a vehicle from code

Script the build (source model → Blender rig and materials → Sollumz export → binaries → resource) so every change is a
rebuild, and check offline before one game test. The general method and audits (build layout, see-through, z-fighting,
floating parts, texel density, faceting, hidden-face strip, LODs, file size, shading, BVH probing) are in
`fivem-prop-workflow`, `references/model-audits.md`. Vehicle-only audits, LOD rules, mod kits from code and body
pressings: [references/build-audits.md](references/build-audits.md). Parts another car could use (engines, wheels,
fittings, cargo) go in a parts library repo pulled in as a submodule (`fivem-prop-workflow`, A custom prop).

- **Repo README with previews (every vehicle repo, always):** the README sells the car before it explains the build.
  Top to bottom: a hero render (front three-quarter, whole car in frame), a grid of rear, side, engine bay (bonnet
  open) and cab interior; the mod looks (one fully modded build, front and rear, plus labelled sheets of a slot's
  variants and of the liveries, made with the parts library's `tools/contact_sheet.py`); what you get (LOD tris, lamps,
  gauges, kit size); a slot → options table generated from the build's mod list; install from the latest release;
  build from source; credits; licence. Render the images with a script in the repo, never by hand (`tools/shots.py`
  in cuppacodes/skiver-runt: named cameras plus preview env per shot, 1280x720 JPEG q85 into `docs/img`, 60-250 KB
  each). Re-run it and commit `docs/img` whenever the look changes and before every release; make the release step
  refuse when the images are older than the build. In previews paint render-target gauges dark (the game draws them),
  look from the side whose wheels are modelled, and keep anything personal or unreleased out of shot.
- **Vehicle viewpoints:** look from the seats, the load area and where a player stands (eye ~1.6 m, 3–4 m away), with
  doors and bonnet open as well as closed.
- **Verify the export** (on top of the general list): bone list, `VehicleGlassWindows` count, metas parse, both
  `<car>.yft` and `<car>_hi.yft` under 16 MiB.
- **Mod kits:** one piece per slot, as GTA does; never a mod that hides other slots' stock parts (players stack them),
  unless the two can't share the space (a bed vs the cab guard, a low roof rack vs the roof horns and cab lights):
  then the mod hides them and the client clears the clashing mods when it goes on. Append new parts at the end of a slot, because saved vehicles store the shop index. Stock geometry a mod replaces
  lives on its own `misc_*` bone so `turnOffBones` can hide it. Extras can be on with any mod, so they must clear mods
  geometrically. Script-backed mods (wheel offset, ride height) stand down when the shop resource sets the same thing,
  and the car never requires edits to another resource.
- **No baked wear on any part (user rule, always):** every stock part and mod is built clean: body paint, a second
  paint on the secondary layer for bars, racks, brackets and decks (`matDiffuseColor` (2, 2, 2); Sollumz
  `mat.sz_paint_layer = "SECONDARY"`), chrome, galv, rubber, wood, canvas, fresh enamel colours. Rust, grime and chips
  come only from liveries (the paint shader's `DiffuseSampler2`, `<car>_sign_N`), so parts stay reusable on other cars
  and the look is the player's pick. Clean a donor model's worn textures (worn paint, worn chrome, rusty atlases) at
  build time, and name material keys after finishes (`paint`, `paint2`, `chrome`), never `rust`.
- **A replacing mod stands alone:** a mod in a stock part's place lists that part's bone in `turnOffBones` and brings
  its own mounts. A push bar or cow catcher comes on its own beam, which carries the plate and indicators; it never
  stands on the hidden bumper. Check every mod in a slot that has a stock part: does it hide it?
- **Removal options leave nothing behind:** "X Removed" plugs the holes flush in body colour, with no black grommets,
  pads or brackets left.
- **Roof racks sit low:** 2-4 cm off the roof on short legs, from the roof's highest point under the rack. They take
  the roof equipment off (rule above) rather than perching high over it.
- **Budgets** that fit under 16 MiB for a detailed van: `_hi` ≤ ~200k tris, HIGH ≤ ~95k, MEDIUM ≤ ~25k, LOW ≤ ~8k,
  VERYLOW ≤ ~2k (~60 B per GPU vertex in vehicle layouts). Judge LODs at vanilla's switch distances (15 / 40 / 70 /
  140 m).
- Picking faces by bone in a skinned mesh: use the slot with the **highest weight** (`BlendWeights.argmax`), not slot 0; slot 0 can hold a bone of weight 0.
- **Reuse Rockstar parts:** the vanilla tyre, steering wheels, knobs and plate parts (Generic mod parts above).
- `vehicles.meta` `bumpersNeedToCollideWithMap` true = bumpers detach only on hitting the map (vanilla vans: false).

## Checking anything else against vanilla

`scripts/yft2xml` is a CodeWalker.Core console app that dumps named vanilla models to XML.

1. Install the .NET 8 SDK (or run `dotnet-install.ps1 -Channel 8.0 -InstallDir <dir>` for a local one).
2. `git clone https://github.com/dexyfex/CodeWalker scripts/yft2xml/CodeWalker` (or pass `-p:CodeWalkerDir=...`).
3. `set GTA5_DIR=<GTA V install>` then `dotnet run --project scripts/yft2xml -- <outdir> speedo granger burrito3`.
   It also writes each model's `dashboardType` to `dash_types.txt`.
4. Read the XML: shaders are listed in order under `<Shaders>`; each geometry has `<ShaderIndex>`, a `<Layout>`
   naming the vertex fields, and `<Data>` rows. `python scripts/light_ids.py <outdir>` tallies the lamp light IDs
   per model; adapt it to tally any other vertex field.

`scripts/kitdump` does more: `meta <model>` (the carcols/vehicles/carvariations files that mention a model), `yft
<model>` (every vanilla copy), `file <path.yft>` (your own gen8 yft: check what actually shipped; gen9 yfts fail to
load), `rel|awc <path>` (your own or another pack's audio, to diff against a working one). Build it like yft2xml, then
`kitdump <outdir> <mode> <args>`.

Copy `scripts/` somewhere outside any downloads folder before building, and keep the GTA dump out of repos (it is
Rockstar's data).

## Vanilla parts library (kitbashing)

Every vanilla vehicle split into per-bone parts, built locally by `github.com/cuppacodes/gta-vanilla-parts` (tools
only: no Rockstar data, and no catalog derived from it, may ever go in a public repo). Reuse its tools before dumping
a car by hand; its README has the build steps.

- Pipeline: `partsdump export` (CodeWalker.Core, all archives, newest copy wins) -> `build_car.py` (Blender + Sollumz,
  one object per bone, highest LOD, `<car>__<bone>`) -> `make_index.py` -> `find_part.py` / `grab.py`.
  Sollumz already splits a vanilla yft into one drawable-model object per bone; the wheel is ONE `wheel_lf.child`.
- A car's textures are not all in `<car>.ytd`: also `<car>+hi.ytd` (gap filler) and `vehicles_<car>_interior.ytd`
  (dash, interior), plus shared `vehshare*` / `vehicles_*`. `givemechecker` is Rockstar's placeholder, not a file.
- Sollumz XML import takes `directory=` plus `files=[{"name": "x.yft.xml"}]`; it finds textures beside the XML and
  merges `_hi`. `obj.sz_lods.set_highest_lod_active()` picks the VERYHIGH mesh.
- Image paths: write `//../raw/...` yourself (`os.path.relpath` to the .blend folder). `save_as_mainfile(relative_remap=True)`
  plus `make_paths_relative` produced `//..\..\..\..\` junk and every texture rendered magenta.
- Enhanced-only (gen9) cars (`arbitergt astron2 cyclone2 ignus2 s95`) are 2-tri stubs in the legacy install.
- Scale: 931 models = 19 GB raw, 5.7 GB .blend, about 20 min to build on 16 threads (8 Blender processes).
