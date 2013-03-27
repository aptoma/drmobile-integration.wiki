## Description

A **figure** is a way to group variations of the same element. E.g. the same image, but in large, medium and small sizes. Only **one** of these are ever in use at the same time.

All elements inside a `figure` needs to be **mapped** by using the `data-map` attribute, so a **[container](Container)** can target it. You can give it multiple names by separating them with a **space**.

## Examples

Typical examples of figures are <strong>images</strong>, <strong>videos</strong>, <strong>twitter searches</strong> etc.

A title.

```html
<figure>
    <header data-map="title">
         <h1>Title of the article</h1>
    </header>
</figure>
```

An image with variations (large and small) of the same element.

```html
<figure>
    <div data-map="4x3-large">
        <img width="1024" height="768" data-src="http://url/to/image.jpg" data-src-2x="http://url/to/image@2x.jpg" />
    </div>
    <div data-map="4x3-small">
        <img width="460" height="345" data-src="http://url/to/image.jpg" data-src-2x="http://url/to/image@2x.jpg" />
    </div>
</figure>
```

The content inside each of these elements are entirely up to you. You can structure the markup in any way you'd like. E.g. you could add a div containing the image caption.

```html
<figure>
    <!-- ... -->
    <div data-map="4x3-small">
        <img width="460" height="345" data-src="http://url/to/image.jpg" data-src-2x="http://url/to/image@2x.jpg" />
        <div class="caption">Image caption</div>
    </div>
    <!-- ... -->
</figure>
```
