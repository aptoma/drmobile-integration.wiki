## Setting up a grid

ALF is bundled with a grid system that can be used to create a wide variety of grids.
The markup used to build a grid is a little different from traditional grids (e.g. bootstrap, 960gs), but it enables you to build complex grids with a lot less (flatter) markup.

There are several reasons for this:
 * Reduce the amount of markup required
 * Reduce footprint of the render tree to improve performance
 * Uses absolute positioning to minimize the effect of reflows

PS: We recommend listening to [this track](http://open.spotify.com/track/5z9v299A7qXXSk2VY0sUu0) while reading the rest of this grid tutorial.

## The markup

All class names in use by ALF are prefixed by **alf-**.

We'll start by creating a simple 2-column grid.

```html
<div class="alf-grid alf-cols-2">
    <div class="alf-col-1 alf-flex"></div>
    <div class="alf-col-2 alf-flex"></div>
</div>
```

This introduces a lot of reserved class names. We'll go through them step by step.

####alf-grid####

This tells ALF that this is a grid, and that it has a total column count of 2.