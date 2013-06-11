## Overview

To use video, twitter etc in the layout, you should use widgets. LayoutPreview doesn't really care what the content is in a figure as long as its usage (i.e data-map) is defined in the template. With that in mind, you may put a complete markup for a video inside a figure, but that way you'll lose the flexibility of widgets.

In LayoutPreview, the widgets are placeholders when desking content. Hence thay have attributes used by the widget on the client.

## Twitter example

First we define the figure to be used in the template.
```html
<figure>
	<div class="alf-widget lp-widget-twitter" data-query="WorldDomination"
		data-map="16x9-large 16x9-large-media-only 16x9-small 16x9-small-media-only" ></div>
</figure>
```

Here we have created an empty placeholder with no functionality whatsoever. The `data-query` is used by the widget on the client to get the data from Twitter. If we had left out the `lp-widget-twitter` class, we would have gotten a turqoise box with the text "Widget" inside. You don't have to use the `alf-widget` class, but you'll get a quick start when creating new widgets until you create your own style. In this case, we want to style it a little with `lp-widget-twitter` in the css from the publication assets:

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

An example of a widget function using the figure above, would be something like this (pseudo code):

```html
function addTwitterFeed()
{
	twitterContainer = getElement('.alf-widget.lp-widget-twitter')
	query = twitterContainer.attr('data-query');
	url = 'https://search.twitter.com/search.json?rpp=25&result_type=recent&include_entities=true&q=' + query + '&callback=?';
		
	ClearTwitterContainer();
	foreach(tweet in getTwitterData(url)){
		addStyledTweetToTwitterContainer(tweet);
	}
}
```