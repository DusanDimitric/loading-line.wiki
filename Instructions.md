# Using the Widget

Download the [repository](https://github.com/DusanDimitric/loading-line) and look into the demo folder to see the working examples.

### Creating the Widget - Step by Step

1. Create a `<div>` element which will contain the widget, and insert it into the `<body>` of your page:

		<div id="loading-line"></div>

2. In JavaScript, get that element from the DOM:

		var loadingLineDiv = document.getElementById('loading-line');

	or:

		loadingLineDiv = $('loading-line');

3. Define an options object:


		var options = {
			div: loadingLineDiv, // The div element which will contain the widget
			percent: 50,         // A number from 0 to 100 which will set the initial widget percentage
			minWidth: 5          // Minimum loading line width (0 - 100, 0 is default)
		}

4. Create the widget

		var loadingLine = new LoadingLine(options);

* You can also do steps 2-4 in one step like this:

		var loadingLine = new LoadingLine({
			div: $('loading-line'),
			percent: 50,
			minWidth: 5
		});

### Widget Methods

*`.hide()`* - Hides the widget

*`.show()`* - Shows the widget

*`.getPercent()`* - Returns the percentage value of the widget (0 - 100)

*`.setPercent()`* - Sets the percentage value of the widget (0 - 100)

*`.addPercent()`* - Adds to the percentage value of the widget (0 - 100)

### CSS Styling Guide

Here's a quick overview of CSS classes used for this widget. Feel free to create your own skins and contribute them to this repo.

*`.loading-line-container`* - The outer wrapper around the widget

*`.loading-line`* - The part of the widget which shows progress

*`.loading-line-head`* - Section at the far right of the .loading-line `<div>`, can be used for overlay, glow or other creative effects