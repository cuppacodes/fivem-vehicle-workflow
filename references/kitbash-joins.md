# Joining parts of different vanilla cars

Learned on a muscle coupe whose first version, several donors joined at the doors and roof, never lined up. The version
below follows the host car's own lines to about 1 mm. Two cars built this way have been in the game: one took all
its kit parts, the other drove, steered to full lock and opened all six doors. The joins themselves were judged in
renders. A donor face still reads as the donor car; if that matters, use [own-panels.md](own-panels.md).

## Choose
- **One complete body stays whole**: wings, doors, sills, arches, quarters, roof, glass, cabin. Only the nose and tail
  come from another car. Never join at a door, sill or pillar: width, crease height and sill never agree there.
- Pick donors by measured wheelbase, width, shoulder and bonnet height, then put a side render over a photo of a real
  car of that type, hub on hub, before modelling anything.

## Join
- Cut along Rockstar's own shut lines (bumper to wing and bonnet, bumper to quarter). The host's removed bumper is the
  target: map the donor's edge curve onto the host's edge curve with a thin-plate spline, corner to corner.
- Beside the seam, lay the donor skin on the host's old skin and blend to its own shape over 12 to 36 cm. Take the old
  skin's normals there too, or the reflection breaks.
- Wheel arch: keep a 5 cm strip of the host's own bumper round it and model a patch from there into the donor part.
- Smoothing the edge curve rounds sharp corners (5 mm at a bonnet corner): print y and z of both edges along the seam
  next to the vanilla car, and pull the corner back.
- **The same error at every height is a shift, not a shape.** A wing that misses the door by 63 to 80 mm all the way up: move
  the whole front end by that amount, front axle, hub, suspension and steering bones and hulls with it (each child once,
  not twice), and let the bonnet take up the difference over its length. Stretching the wing ripples it.
- **Wing to door:** keep the last 7 cm or so of the host's own wing, with its edge, return and pillar corner, unmoved. Ease the
  donor wing onto the front of that strip over about 12 cm, in height too. That join fits by definition; same trick for a
  bumper corner under a lamp.
- After the cut, delete every donor vertex behind it, in all materials (paint, black trim, shuts, flanges). A dark wedge
  that stays after the seam measures closed is a donor leftover standing in front, not a gap.
- **Don't put a seam across the middle of bonnet and wings.** Easing donor vertices over 15 and 35 cm left steps of 3 to 5 mm
  and 19 degree kinks, and a lofted patch between the two sections folded at the bonnet shoulders and pulled up the
  arches. If the donor doesn't meet the host at a shut line, take another donor or make the whole panel new.

## What broke, and the cause
| Seen | Cause |
|---|---|
| Crumpled shading on MEDIUM / LOW only | Coarse points warped onto another car. Give them the full-detail skin's normals, smoothed about 4 cm. Don't move the points: that opens pinholes |
| Dark patches through the paint on lower levels | The coarse skin lies up to 2 cm further in, so liners poke out. Remove inner triangles outside the paint near the seam |
| Light slit in black trim | Not a hole: edge points carried the normal of the hidden folded flange |
| Hairline shows the sky | The lining behind is one-sided. Add a flipped copy |
| Hole under the windscreen, engine visible over the tyre | The engine bay cut also took the scuttle, wiper arm and inner arch walls. Limit it by whole triangles |
| Piece hanging under the sill | The donor's sump or gearbox. Cut everything of it below the sill line |
| Decal cut by a line | A projected decal sinks into a ridge. Use a flat plate just in front |

- An electric host with a combustion engine needs the engine and bay grafted in, `FLAG_IS_ELECTRIC` removed and
  `audioNameHash` of the engine donor.
- Before fixing a gap, render the vanilla donor from the same angle: some (the slit over the Gauntlet's grille) are Rockstar's.

## Look
Close-ups at every level of: both bonnet corners, both front and rear arches, trim behind the wheels, windscreen foot,
under the spoiler; a plain side view (shows what hangs below the sill and what shows over the tyres); all lids open; stripe
reflections over every seam.

## Bonnet, its gap and the headlamps (seen while joining a nose to another car's body)

- **A donor bonnet with ridges made for its own nose looks dented on another.** Fit one smooth surface (low-order polynomial, bending held down) to the neighbours' edges: wings, nose, scuttle. Move the old skin onto it by the height difference, so flanges and the inner panel follow. Set normals from the fitted surface, not from the triangles. Want lines on it: cut the mesh along them first, then raise the centre about 1 cm.
- **A dark hole at the bonnet corner seen from the front is a height step**, not a missing face: the wing stood 4 mm above the lid. Print the step along the whole rim, side and front, and level the last 12 cm of the lid to it.
- **The gap round the bonnet shows painted flanges in patches**, so from a low angle it reads as dashes. Lay one dark strip over the whole gap (7 to 11 mm wide). Take its height from both skins 6 mm off the gap, smoothed along the line, about 2 mm up. Sampling the skin right at the gap follows the rolled edges and the strip breaks again. Join side and front strips in the corner.
- A height raster has its cell size as error (6 mm cells give gaps of 3, 9 or 15 mm): good for steps, useless for gap widths.
- **Headlamps must read with the lamps off.** Dark lamp textures turn into black holes in a dark housing. Draw lens, ribbed bowl and a light ring into the car's own copy of the lamp texture, at the UVs the lamp already uses.
- Where a flared arch meets a body crease, blend the flare into the panel's own section over its outer two thirds, normals too; a straight blend stops the crease with a wedge.
