# Giving a stock car its own shape

For a car that must not read as the stock one. Learned on a two-door coupe with a completely new front. Checked offline
only, not yet in game. For a nose or tail taken from another vanilla car see [kitbash-joins.md](kitbash-joins.md); that
way is quicker, but the result still looks like the donor.

## Order
1. Pick a base car by cabin, doors and wheelbase. Write down what changes in the side view, or it still reads as stock.
2. Measure the hard joins first: roof, rear glass, lid hinge, wheel room. Glass moved by one affine transform keeps its
   breakable pane: multiply the shatter projection by the inverse of that transform.
3. Make a target picture (front three-quarter, front, side) from renders of the real base car and get it approved. A
   brief with sizes and no picture gave a flat box.
4. Replace whole panels up to their own gaps: complete bonnet, wing, door skin. Hinge, handle, glass, inner panel and
   collision stay stock.
5. Surface first, plain grey with a stripe test from the target's cameras: shoulder line, creases, then the rest.
6. Lamps, grille and lip only when the stripes run in long calm bands. Then one pass on named faults.

## What broke, and the cause
| Seen | Cause |
|---|---|
| Dents and waves in new skin | It started in the middle of a stock panel and picked up its ribs. Move the seam to the panel gap |
| Folds round a lamp | Another car's lamp outline forced into the wing. Cut your own lamp out of the finished surface |
| Waves that smoothing doesn't remove | Too many control points. About 6 by 8 a panel, one simple surface |
| Dent at the door edge | A stock door crease dying out on the new wing. Give the door a new skin too |
| Lip that curls or fades out | It was part of the bumper surface. Sweep one constant section along the nose instead |
| Dashed panel gap in renders | Line thinner than a pixel. Render the edge at 4x before touching the gap |

## Checks
Count faces over 3 degrees with the same script on the stock car: stock has hundreds, zero is not the goal. Compare wheel
room at full lock and travel, and door depth into the wing every 5 degrees, with stock. Look from the side with a wide
crop for daylight round the tyres.
