# Lamps, liveries, dirt and badges in detail

Read when working on badges, livery mapping, dirt, printed surfaces or lamp glow, or saving a gen9 yft with szio.

| Topic | Rule |
|---|---|
| Badges | `vehicle_badges` (speedo): DiffuseSampler **and** SpecSampler both `<car>_badges` (RGBA atlas, alpha cuts the shapes), BumpSampler `<car>_badges_n`; bumpiness 2, specMapIntMask 1, reflectivePower 0.4, specularFalloffMult 200, specularFresnel 0.75. HIGH and MEDIUM only (gone at LOW). Painted-on graphics (stripes, roof dirt) use `vehicle_decal` instead, in every LOD (reflectivePower 0.1). |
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
