# Giving a stock car its own shape

For a car that must not read as the stock one. Learned on a two-door coupe with a completely new front. Checked offline
only, not yet in game (breaking glass of an own outline too). For a nose or tail taken from another vanilla car see [kitbash-joins.md](kitbash-joins.md); that
way is quicker, but the result still looks like the donor.

## Order
Pick the base car by cabin, doors and wheelbase, and write down what changes in the side view, or it still reads as stock.

1. **Pick from pictures.** One sheet with three clearly different designs, then a target picture of the pick (front
   three-quarter, front, side, rear) on the real base car's proportions. A brief with sizes and no picture gave a flat box.
   Compare the outline with the stock cars before the pick: drawing on a car's measuring points pulls it back to that car.
2. **Paper plan of the hard points, read off the approved drawing:** wheels, roof curve and where the roof ends, window
   angles, pillar width, shoulder, deck height. Where a number has to differ, say so before the build. A roof end planned
   before the drawing and never compared again cost a whole rear.
3. **Measure what has to fit inside:** door frames, roof and glass header, lid hinge, bay rim, tyres at full lock and
   travel. Hinge, inner panels, floor and cabin stay stock.
4. **One skin over areas that flow together** (roof, pillar, shoulder, wing), cut into panels afterwards at the gaps. Small
   patches never blend. For a smaller change replace whole panels up to their own gaps.
5. **Few control points,** about 6 by 8 a panel, one simple surface, left mirrored from right. If it waves, move or remove
   points; never filter.
6. **Surface before details:** plain grey and a stripe test from the target's cameras: shoulder line, creases, then the rest.
   Then one render in the car's own paint beside the drawing: grey and stripes looked nearly right where dark blue
   showed a hook behind the side window and a highlight in three pieces.
7. Lamps, grille and lip only when the stripes run in long calm bands. Then one pass on named faults. After two failed
   rounds change the method, don't polish.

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
Lines of equal normal angle (no closed loops, no turning back) tell more about a surface than its smallest radius.
Swing the lid from shut to open in 5 degree steps against glass, bumper and wings, with contact between the steps too.

## Proportions
Measured on four of Rockstar's modern muscle coupes, in wheel diameters: wheelbase 4.0 to 4.3, front overhang 0.9 to 1.0, rear 1.0 to
1.15, front axle to door 0.70 to 0.75. For another kind of car measure three or four stock ones the same way first.
- One shoulder line from lamp to lamp. It may fade on the skin, never at a gap; creases cross a gap without a step.
- One straight sill from arch to arch. Front and rear arch have the same shape and the same gap round the tyre.
- Panel gaps even, 4 to 6 mm.

## Windows
What makes them look right (measured on seven Rockstar coupes and photos of six real ones):
- **One outline.** Door glass and rear side glass share one top curve that follows the roof and never steps down. A 32 mm step
  at the post plus a square end made a car look like a box.
- It ends on purpose: falling to a low point, sweeping up to a high point, or a clean upright edge.
- The post between the panes is black and slim, 1 to 4% of the glass length. The rear pillar widens evenly to its foot.
- The rear glass is widest at the foot, nearly as wide as the lid, with straight sides and even corners.
- A black border all round, 30 to 50 mm, belongs to the pane; the seal belongs to the body and stays when the glass breaks.

What the game and the stock inside allow:
- Glass follows the skin, 2 to 5 mm under the paint. Never lay paint over a pane that sits deeper.
- Glass moved by one affine transform keeps its breakable pane: multiply the shatter projection by the inverse of that
  transform. A new outline needs a new pane record.
- Each pane is its own closed outline on its own bone, two layers about 3 mm apart (`vehicle_vehglass` outside,
  `vehicle_vehglass_inner` inside), with its own collision. Stock panes bulge up to 31 mm (rear) and 3 mm (side) from
  flat: no pane that wraps round a corner.
- **Door glass:** the file holds no travel for the window bone, the game winds it. Keep the door skin's top line and the
  pane's lower edge, and only lower the pane's top; a higher pane may stay visible when it is down.
- Look in through a new, larger pane: backs of side trim and headliner show up that the stock pillar hid.
