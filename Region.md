## Description

Regions are elements used in [templates](Building templates) to contain [blocks](Block).

## Examples

Lets say that the article we're importing contains the following [blocks](Blocks):

```html
<article>
    <p>I am a block</p>
    <blockquote>I am a block as well</blockquote>
</article>
```

A template with regions will look something like this:

```html
<div class="alf-template">
    <div class="alf-region"></div>
</div>
```

The resulting markup on the page will be:

```html
<div class="alf-template">
    <div class="alf-region">
        <p>I am a block</p>
        <blockquote>I am a block as well</blockquote>
    </div>
</div>
```

In this case all the elements fit inside a single region, which doesn't cause it to flow into the next one.
<br/>In the real world a single region would usually not be enough, which would cause ALF to break up the overflowing element and place the overflow inside the next region on either the same page or the next page if all regions are filled on the current page.
