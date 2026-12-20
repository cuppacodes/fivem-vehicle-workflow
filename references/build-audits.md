# Vehicle-only build method and audits

The general method (build layout, see-through / z-fight / floating / texel / faceting audits, hidden-face strip, LODs,
file size, pipe routing) is in `fivem-prop-workflow`, `references/model-audits.md`. This file adds what only vehicles
need.

## Vehicle audits

| Audit | How | Typical finds |
|---|---|---|
| See-through, vehicle points | Cast from the seats, the load area and a ring round the car, also with doors and bonnet posed open. | Open hems where a grille used to be; lamp chrome through open pillars |
| Poke-in | A ray from each mod vertex to an interior point; unobstructed = seen from inside. | Roof parts through a thin skin: conform feet and bases to the surface |
| Mod clash | Intersecting triangles for every pair of mods in different slots. Extras count as their own slots: an extra can be on with any mod. | Accept bolted-through mounts after looking; fix the rest |
| Mod vs body | Intersecting triangles between each mod or extra and the chassis + wheels, named by the body material hit; skip faces lying flat on the floor. | Hoops in a roof's corner radius (take the roof minimum across the bar, not at x = 0), ribs and lashing eyes, shocks through the floor |
| Poke-out, low band | Rays at the sides low down that flag only load-area materials. | Linings placed against the chassis that miss a separate bumper |
| Mirror twins | Exterior parts with no mirrored twin. | Single-side parts left from an RHD source |
| Stock under mod | Show each mod with its `turnOffBones` (and their child bones) hidden, as the game does. | Stock bumper rendering through a replacement |

## Vehicle LODs

- Near-only parts (engine bay, cab detail, cargo extras) stop at MEDIUM; everything else needs every level.
- Mark the shell with doors closed and glass not blocking. LOW keeps shell + margin and no shuts or inner door
  structure, like vanilla. VERYLOW is one hull on `chassis`, lamps a quad each (main skill, Model files and LODs).
- Lamps and glass decimate whole on their own ratios; base glass stays whole for the shatter windows.
- Wheels: HIGH ~0.4 of the `_hi` wheel; no VERYLOW (the body's wheel blocks stand in).
- Thin black seams (roof / step seals, ~1 cm) come out of aggressive decimation (LOW) as 5 cm wedges that read as spikes
  from a distance. When the triangle cap is tight, repaint the long thin black faces in body colour (same triangles)
  instead of adding any; look at LOW from the roof step before shipping.

## Mod kit from code

- One catalogue row per part: (id, VMT slot, slot label, item label, attach bone, builder, stock bones to hide, linked
  parts). The build exports each part as `<car>_<id>.yft`, rewrites carcols `visibleMods` and `slotNames`, and writes
  the client `AddTextEntry` block from the same table, so labels can't drift.
- A builder returns its meshes, plus any extra bones in the part's own skeleton (exhaust smoke points).
- Geometry-less bones (sockets for generic parts, such as a plate surround) come from a socket table: name, parent,
  matrix.
- Place parts from the real surface: take a bumper face from the bumper's vertices, because rays at intake height fall
  through the openings.

## Body pressings (recesses, swage lines)

- Build the section from arcs, not a smoothstep: a straight draw wall between a small convex radius off the skin and a
  larger concave one onto the floor, one ring per arc facet. A smoothstep leaves a steep last facet whose smooth normal
  bleeds the wall into the floor as a shaded band.
- Rings are the outline offset at each profile step, same point count, joined by quads. Triangulate only the flat
  floor and the rim strip.
- Near pillars and corners the skin is not a pure extrusion: give each first-ring point a correction (real skin minus
  extruded section), interpolated where the old geometry can't be read.

## Editing a finished body mesh (custom normals, several UV maps)

Edits to a body that is already shaded, UV'd and seamed for liveries go wrong in quiet ways. What held up:

- **Idempotent scripts:** keep a backup mesh `<mesh>__<tag>_bak` (fake user) and restore it at the start of each run
  (a bmesh copy when the topology changed, not just coordinates). Restore every part an earlier run touched before
  building any lookup (KD tree, station rows), or the detection shifts between runs. Save the result as a new .blend.
- **Custom normals:** a bmesh round trip garbles them. Copy every corner normal into a temporary corner attribute
  before the edit, read it back after, then `normals_split_custom_set`; rebuild moved or new vertices from
  angle-weighted face normals. Measure the max angle error against the old normals (0 deg is reachable).
- **Stale references:** `subdivide_edges` and splits reallocate verts; collect stored BMVert sets again afterwards.
- **UVs on moved vertices:** shift by each face's least-squares UV gradient, so planar maps stay continuous.
- **Livery seams:** edges where the livery UV map changes zone can't be dissolved (UV assertion, and the livery would
  smear). Keep those vertices and insert new points around them.
- **Hard edges:** a sharp edge that stops part-way along a crease leaves a dark triangle at its end. Continue each
  loose sharp-edge end along the best-aligned edge (dot > 0.8) while the fold stays above ~8 deg. Clear sharp flags
  where an edit makes a fold small.
- **Rounding a corner:** add mid columns on a cubic Hermite between existing rows; the bulge is Hermite minus the chord,
  with the tangent terms `(t^3 - 2t^2 + t)` and `(t^3 - t^2)` (a wrong coefficient gives a ridge several mm high).
  Fade the weights at both ends; where new columns fade in, keep the old normals' along-the-car component or a faint
  line shows.
- **Smoothing a crease:** plain Laplacian slides rows along the surface and folds them; interpolate in a fixed plane
  (constant y) instead, with few iterations (too many flatten crowns by cm). A lip level with a flat roof that then
  curves into sloped glass shows as a sky-coloured line in renders: run one Hermite from the roof row instead.
- **Doors read as one panel:** skin and top cap continuous and flush with the body; no strip along the door top.
- **Find the cause before fixing:** ray a render pixel to the mesh/face it hits, then slice the mesh at that x or y.
  An apparent defect on one part is often a 1-2 mm reversed facet on the neighbouring panel.

## Audit false positives (check before reporting a defect)

- Double-sided seals (two coincident faces wound opposite): a ray hits either copy, so treat a back hit as opaque when
  an opposite twin exists, or seals count as holes.
- Only `wheel_lf` is modelled; GTA instances it at every wheel bone (right side turned 180 deg about Z). Instance it in
  previews and audits, or arches read as holes.
- Badge and decal faces need their alpha in previews, or a decal reads as a step in the trim.
- Z-fight scans must test against `me.loop_triangles` (what the exporter ships), not their own split of non-planar
  quads, and from the small part (a lip) rather than the big face behind it.
- Seal walls added to close a gap leak if they stop 0.2-0.8 mm short: weld the wall top to the cap row, or tuck it
  0.4 mm under, and run side walls past the panel end.
