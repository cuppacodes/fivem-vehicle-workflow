# Add-on resource: files, metas, renaming

Read when packaging, naming or renaming a vehicle, or making its windows breakable.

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
  `vehicle_names.lua`, as add-on packs do: a vehicle resource carries no gameplay scripts (the exceptions are in
  the main skill, Names that must agree).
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
- `vehicles.meta` `bumpersNeedToCollideWithMap` true = bumpers detach only on hitting the map (vanilla vans: false).
- **Render targets:** `script_rt_*` textures (dials, screens) are normally not in your ytd at all, because the game
  supplies them. If a placeholder must ship, make it uncompressed A8R8G8B8: a compressed one logs "was set to a
  compressed texture format" (forum). A DXT5 one on Enhanced was also blamed for `ERR_GFX_STATE` (one report, not
  confirmed).

## Renaming an add-on vehicle

The model name is in more places than the spawn code: the .yft/_hi.yft/.ytd file names and every mod yft
(`<car>_<part>.yft`); vehicles.meta `modelName`, `txdName`, `handlingId`, `gameName` (+ `vehicleMakeName`; both are text
labels: `AddTextEntry` them), `txdRelationships` child; handling.meta `handlingName`; carvariations `modelName` and the
kit name (`<id>_<car>_modkit`, also in carcols); textures named after the car (`<car>_sign_N` liveries must follow the
new name); the Sollumz fragment / armature object name. Keep the kit id. On the server: with nobody connected,
`stop` the old resource, delete its folder, `refresh`, `ensure` the new one (log: "Resource 'old' no longer exists on
disk, removing" then "Started resource new").
