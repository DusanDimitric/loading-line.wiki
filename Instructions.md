# Using the Widget

Download the [repository](https://github.com/DusanDimitric/loading-line) and look into the demo folder to see the working examples.

### Creating the Widget - Step by Step

0. Download the `.css` and `.js` files from this repository

1. Link the widget `.css` and `.js` files to your document (insert the code below into your document's `<head>` element):

		<link href="css/skins/loading-line.css" type="text/css" rel="stylesheet">
		<script src="js/loading-line.js" type="text/javascript"></script>

2. Create a `<div>` element which will contain the widget, and insert it into the `<body>` of your page:

		<div id="loading-line"></div>

3. In JavaScript, get that element from the DOM:

		var loadingLineDiv = document.getElementById('loading-line');

	or:

		loadingLineDiv = $('loading-line');

4. Define an options object:


		var options = {
			div: loadingLineDiv, // The div element which will contain the widget
			percent: 50,         // A number from 0 to 100 which will set the initial widget percentage
			minWidth: 5          // Minimum loading line width (0 - 100, 0 is default)
		}

5. Create the widget

		var loadingLine = new LoadingLine(options);

* You can also do steps 3-5 in one step like this:

		var loadingLine = new LoadingLine({
			div: $('loading-line'),
			percent: 50,
			minWidth: 5
		});

### Widget Methods

*`.hide()`* - Hides the widget

*`.show()`* - Shows the widget

*`.getPercent()`* - Returns the percentage value of the widget (0 - 100)

*`.setPercent(percent`* - Sets the percentage value of the widget (0 < percent < 100)

*`.addPercent(percent)`* - Adds to the percentage value of the widget (0 < percent < 100)

### CSS Styling Guide

Here's a quick overview of CSS classes used for this widget. Feel free to create your own skins and contribute them to this repo.

*`.loading-line-container`* - The outer wrapper around the widget

*`.loading-line`* - The part of the widget which shows progress

*`.loading-line-head`* - Section at the far right of the .loading-line `<div>`, can be used for overlay, glow or other creative effects