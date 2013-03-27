## Description

A **figure** is an element that can be given a specific position inside a template through a **[container](Container)**. Templates are usually designed around these. They will not be used unless a template makes room for it.

A figure needs to be **mapped** by using the `data-map` attribute, so a `container` can target it. You can give it multiple names by separating them with a **space**.

## Examples

Typical examples of figures are images, videos, twitter searches, etc. Figures also contains all the different variations of the same element. E.g. the same image, but in large, medium and small sizes. The template chooses which one of these to use.

A title.

```html
<figure>
    <header data-map="title">
         <h1>- Det er altfor mye dop</h1>
    </header>
</figure>
```

An image with variations (large and small) of the same element.

```html
<figure>
    <div class="media-element" data-map="4x3-large">
        <img width="1024" height="768" data-src="http://touch.vg.no/out/images/article/2012/11/10/20298161/1/box-1024x768/225064.jpg" data-src-2x="http://touch.vg.no/out/images/article/2012/11/10/20298161/1/box-2048x1536/225064.jpg" />
        <div class="alf-is-removable overlay overlay-bottom overlay-caption">GRUSER REKORDEN. Odd Berg setter norsk rekord på en kilometer på bane i Trondheim i 1952. Tiden ble 1.18.8 – på grus! Foto: PRIVAT.</div>
    </div>
    <div class="media-element" data-map="4x3-small">
        <img width="460" height="345" data-src="http://touch.vg.no/out/images/article/2012/11/10/20298161/1/box-460x748/225064.jpg" data-src-2x="http://touch.vg.no/out/images/article/2012/11/10/20298161/1/box-920x1496/225064.jpg" />
        <div class="alf-is-removable overlay overlay-bottom overlay-caption">GRUSER REKORDEN. Odd Berg setter norsk rekord på en kilometer på bane i Trondheim i 1952. Tiden ble 1.18.8 – på grus! Foto: PRIVAT.</div>
    </div>
</figure>
```