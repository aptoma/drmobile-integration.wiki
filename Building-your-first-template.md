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

###Classes used on the main element###

####alf-grid####
It's a grid. Nothing more, nothing less.

####alf-cols-2####
This grid has 2 columns. You can use any number of columns: alf-cols-**3**, alf-cols-**4**, etc.

###Classes used on columns###

####alf-col-1 & alf-col-2####
This element is in the first column. You can put an element in any column: alf-col-**1**, alf-col-**2**, alf-col-**3**, etc.

####alf-flex####
This tells the column to expand to fill the available height. It's inspired by the `flex` property in the [CSS specification](https://developer.mozilla.org/en-US/docs/CSS/flex).

We'll continue with a slightly more complex grid.

```html
<div class="alf-grid alf-cols-2">
    <div class="alf-col-1 alf-colspan-2"></div>
    <div class="alf-col-1 alf-flex"></div>
    <div class="alf-col-2 alf-flex"></div>
</div>
```

This introduces one new class:

####alf-colspan-2####
This will make the column span across 2 columns. You can span any column across any number of columns: alf-colspan-**2**, alf-colspan-**3**, alf-colspan-**4**, etc.

The grid above would look something like this:
![2 column grid with colspan-2](gfx/colspan2.jpg)

The blue column is the first child element of the grid. Red is the second element, and the green one is the last child in the grid.
