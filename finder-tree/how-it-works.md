# How Finder tree works

**The picture.** The branch is not an image. Each frame, wood and moss are
splatted into a small buffer (one buffer pixel is 3×3 screen pixels) as smooth
fields: how much wood, how lit, how much moss, how yellow. Only at the end are
those fields turned into colour, by an ordered (Bayer) dither that picks
between neighbours in an eight-colour palette. That step is what produces the
chequered texture, and partial coverage is what turns thin twigs into dotted
lines. The dither is anchored to the world, not the screen, so the texture
stays put while the view pans.

**Growing and withering.** A branch is a spline with a width and a moss amount
along it. Opening a folder starts a clock: wood extends along the spline, twigs
follow, and clumps of moss swell in behind on their own delays. Closing a
folder runs a second, shorter clock that thins the wood and yellows the moss
until nothing passes the dither threshold.

**The items.** Files and folders are ordinary buttons positioned in the same
world space as the branch, so they are real, focusable controls. Each appears
when its parent's branch has grown out to where it hangs.

**The view.** Opening a folder eases the view to centre that folder's branch,
leaving room for its sub-folders. It glides there on a spring. The branch is drawn on a
fixed grid of art pixels and the picture is slid by whatever is left over, so
the texture holds still while the movement stays smooth.

**Small screens.** The window shrinks to fit until its names would be hard to
read. Below that it becomes a smaller window on the same tree, and you can drag
the view around.

## Address options

| Param    | Example             | Effect                                                         |
| -------- | ------------------- | -------------------------------------------------------------- |
| `open`   | `woodland,old-oak`  | Click these folders in order on load. Repeat a name to close.  |
| `t`      | `5`                 | Then fast-forward this many seconds.                           |
| `freeze` |                     | Draw that one frame and stop (useful for screenshots).         |

Growth and panning are skipped for visitors who ask for reduced motion.

## Files

```
index.html
src/
  main.js      model, interaction, camera and the frame loop
  tree.js      the file system and where each branch and item sits
  branch.js    spline sampling, moss and twig generation, drawing a branch
  raster.js    the field buffer, palette and dither
  icons.js     item icons
  noise.js     seeded hash and PRNG
  styles.css   window chrome and item styles
```

### Changing the files

Everything lives in `src/tree.js`. A folder has a `branch` (control points,
with a width and moss value for each) and `children`; each child has an `at`
position relative to its parent folder's icon. Positions are in design units,
scaled by `UNIT`.
