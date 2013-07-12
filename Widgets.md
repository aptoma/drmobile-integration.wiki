[Requirements](#requirements)

## Requirements

Before reading this you should have a firm understanding of [containers](Container) and [figures](Figure).

## Overview

A widget is a function used to enrich the contents of a container, i.e Twitter feed, video player, slideshow etc. The widget targets the placeholders used when desking an article in LayoutPreview. Hence the containers (or their underlying elements) have attributes used by the widget.

LayoutPreview doesn't really care what the content is in a figure as long as its usage (i.e data-map) is defined in the template. With that in mind, you may put a complete markup for a video inside a figure, but that way you'll lose the flexibility of widgets.

## Twitter example

First we define the figure to be used in the template.
```html
<figure>
	<div class="alf-widget lp-widget-twitter" data-query="WorldDomination"
		data-map="16x9-large 16x9-large-media-only 16x9-small 16x9-small-media-only" ></div>
</figure>
```

Here we have created an empty placeholder with no functionality whatsoever. The `data-query` is used by the widget to get the data from Twitter. If we had left out the `lp-widget-twitter` class, we would have gotten a turqoise box with the text "Widget" inside. You don't have to use the `alf-widget` class, but you'll get a quick start when creating new widgets until you create your own styles. In this case, we want to style it a little with `lp-widget-twitter` in the css from the publication assets:

```css
.alf-mode-preview .lp-widget-twitter {
    background-color: #00ACED;
}
.alf-mode-preview .lp-widget-twitter:after {
    content: '';
    background: url(https://twitter.com/images/resources/twitter-bird-dark-bgs.png) no-repeat;
    background-size: 100% 100%;
    width: 150px;
    height: 150px;
}
```

The `alf-mode-preview` is a class used on an all-encompassing element in the preview window. This element is not included when the article is compiled, so the twitter container will be devoid of the `lp-widget-twitter` styling when shown on the client.

**Pseudo code** for a widget function using the figure above, would be something like this:

```javascript
function addTwitterFeed()
{
	twitterContainer = getElement('.alf-widget.lp-widget-twitter')
	query = twitterContainer.attr('data-query');
	url = 'https://search.twitter.com/search.json?rpp=25&result_type=recent&include_entities=true&q=' + query + '&callback=?';
		
	foreach(tweet in getTwitterData(url)){
		addStyledTweetToTwitterContainer(tweet);
	}
}
```

## Video example

The video figure is quite similar to the twitter figure, but the widget will probably be a little more complex depending on your needs.

A figure with a play-button using `data-video-id` as attribute for the widget:

```html
<figure>
	<div class="media-content lp-widget-play" data-video-id="87654321"
		data-map="16x9-large 16x9-large-media-only 16x9-small 16x9-small-media-only"></div>
</figure>
```

And the corresponding css class:

```css
.alf-mode-preview .lp-widget-play {
    background: url(../gfx/btn_playmovie.png) no-repeat center;
    width: 100%;
    min-height: 150px;
    background-color: black;
}
```

If you like, you can use a preview image for the video in the figure.

A figure with a preview image and a play button in the top, left corner:
```html
<figure>
	<div class="media-content lp-video-player" data-map="4x3-large 4x3-large-media-only" data-video-id="87654321">
		<span class="lp-play-button"></span>
		<img class="video-preview-image" width="1023" height="768" src="http://yourdomain.com/video/preview/87654321/4x3-large-preview.png"/>
	</div>
	<div class="media-content lp-video-player" data-map="4x3-small 4x3-small-media-only" data-video-id="87654321">
		<span class="lp-play-button"></span>
		<img class="video-preview-image" width="460" height="345" src="http://yourdomain.com/video/preview/87654321/4x3-small-preview.png"/>
	</div>
</figure>
```
And the css:
```css
.alf-mode-preview .lp-play-button {
    background: url(../gfx/btn_playmovie.png) no-repeat top left;
	display: block;
    width: 100%; height: 100%;
    position: absolute;
}
```
Here as well, we use alf-mode-preview to prevent the play button in the span to be shown on the client.

**Pseudo code** for the client widget:

```javascript
function addVideoPlayer(){
	videoContainer = getElement('lp-video-player');
	previewImage = videoContainer.getElement('video-preview-image');
	
	videoId = videoContainer.attr('data-video-id');
	videoUrl = "http://yourdomain.com/video/play?id=" + videoId;
	
	CreateOverlayForPreviewImage(previewImage);
	AddVideoTapEvent(videoUrl);
}
```