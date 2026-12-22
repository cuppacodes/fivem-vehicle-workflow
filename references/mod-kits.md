# Mod kits and generic mod parts

Read when building a kit or a part for one, lit mod lamps, beacons, hydraulics, or before modelling a steering wheel,
knob, plate part or bobblehead. Read from the youga3 / speedo4 / blista2 kits and their mod yfts.

## Kit parts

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

## Rules for a kit

- **Mod kits:** one piece per slot, as GTA does; never a mod that hides other slots' stock parts (players stack them),
  unless the two can't share the space (a bed vs the cab guard, a low roof rack vs the roof horns and cab lights):
  then the mod hides them, and the shop (not the car) clears the clashing mods when it goes on. Append new parts at the end of a slot, because saved vehicles store the shop index. Stock geometry a mod replaces
  lives on its own `misc_*` bone so `turnOffBones` can hide it. Extras can be on with any mod, so they must clear mods
  geometrically. Optional scripts (wheel offset, ride height) stand down when the shop resource sets the same thing,
  and the car never requires edits to another resource.
- **A replacing mod stands alone:** a mod in a stock part's place lists that part's bone in `turnOffBones` and brings
  its own mounts. A push bar or cow catcher comes on its own beam, which carries the plate and indicators; it never
  stands on the hidden bumper. Check every mod in a slot that has a stock part: does it hide it?
- **Removal options leave nothing behind:** "X Removed" plugs the holes flush in body colour, with no black grommets,
  pads or brackets left.
- **Roof racks sit low:** 2-4 cm off the roof on short legs, from the roof's highest point under the rack. They take
  the roof equipment off (rule above) rather than perching high over it.
- **Wide arches don't move the wheels:** they end up deep inside. Keep arches slim, or plan the optional wheel offset above.
- Arch parts that cross a door edge are cut there, and the door's piece rides on the door.
- Every outer part needs the livery mapping (UV1) too, or a wrap stops at the bumper.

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
