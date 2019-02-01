# 1. Implement and Manipulate Document Structures and Objects

## 1.0.1 Prerequisite Info

* The structure of HTML

Html enables to apply structure to a web page and to tell the browser how the content should be displayed.

Below is the anatomy of a simple html document. (Example 1.0)

```HTML
<!doctype html>
<html>       <!-- root html element -->
    <head>   <!-- head element is a container for document metadata -->
        <meta charset="utf-8">
        <title>My cheesy webpage example.</title>
    </head>
    <body>  <!-- body is the container for the visible elements on the page -->
        <p id="para">  
            Lorem ipsum dolor sit amet, consectetur adipiscing elit.
            Sed lectus dui, molestie a diam et, accumsan fermentum dolor.
            Integer et massa viverra, venenatis dui quis, sagittis lacus.
            Donec vel maximus lacus. In gravida sagittis fermentum.
        </p>
        <span>If you find this page useless,
        <a id="hyperlink" href="https://www.google.com">Go to Google!</a></span>
    </body>
</html>
```

One thing to keep in mind is that certain elements can be rendered differently and can affect the way the element is laid out in the browser window.  

* **Block** - block elements appear on its own line.  There is a line break before and after the element.  Examples are `<p>`, `<div>`, and `<table>` elements.  In the example above, the `<p id='para'>` element is a block element.

* **Inline** - elements that are inline sit on the same line.  Examples are `<span>`, `<a>`, `<strong>`, and `<em>` elements.  In the example above, `<a id="hyperlink">` is an inline element.

---

## 1.1 Create the document structure by using HTML

### 1.1.1  Structure the UI by using semantic markup including markup for search engines and screen readers such as `<section>`, `<article>`, `<nav>`, `<footer>` and `<aside>`

HTML5 introduces a set of elements called semantic elements.  **Semantic elements** are elements that define its contents.   Examples are `<form>, <table>,  <article>`.  **Non-semantic elements**  are elements that tell nothing about its content.  Examples are `<div> <span>`.

Below is a list of semantic elements introduced in HTML5

| Element                                                                                   | Description                                                                                                                          |
| ----------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| [`<article>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/article)          | A complete self contained composition in a document, page, appication or site                                                        |
| [`<aside>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/aside)              | Section of a page that is tangentially related to the content of the parenting sectioning content                                    |
| [`<details>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/details)          | Interactive element taht is collapsible which provides detail information.  Also see the `<summary>` element.                        |
| [`<figcaption>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/figcaption)    | caption for figure element.                                                                                                          |
| [`<figure>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/figure)            | grouping content that is self contained illustrations, diagrams, etc.                                                                |
| [`<footer>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/footer)            | footer for its nearest ancestor, main, sectioning content or sectioning root element.                                                |
| [`<header>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/header)            | introductory content for its nearest ancestor, main element, sectioning content or sectioning root element.                          |
| [`<mark>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/mark)                | represents a run of text to be highlighted.                                                                                          |
| [`<main>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/main)                | main content of body of a document or application                                                                                    |
| [`<nav>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/nav)                  | section of a page that links to other pages or parts within the page.                                                                |
| [`<section>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/section)          | thematic grouping of content typically with a heading.                                                                               |
| [`<summary>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/summary)          | summary, caption or legend for a `<details>` element.                                                                                |
| [`<time>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/time)                | element that represents a time with an optional machine readable date time attribute.                                                |
| [`<h1>-<h6>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/Heading_Elements) | headings for sections from highest (`<h1>`) to lowest (`<h6>`).                                                                      |
| [`<progress>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/progress)        | represents the completion progress of a task (determinate & indeterminate).                                                          |
| [`<hgroup>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/Heading_Elements)  | elements that allow the grouping of headers.   This element is not part of the W3C HTML specification but the WHATWG version of HTML |

Semantic elements aids search engine optimization (SEO) as well as screen readers.

### 1.1.2   Create a layout container in HTML

See <https://www.w3schools.com/html/html_layout.asp>

---

## 1.2 Write code that interacts with UI controls

Javascript provides the means to modify the web page.  The Document Object Model is the Javascript object model of the HTML document.  HTML elements can be added, deleted or manipulated via Javascript and the DOM.

### 1.2.1 Programmatically Add and Modify HTML Elements

#### 1.2.1.1 Selecting Items in the DOM

[`document.getElementById(id:string)`](https://developer.mozilla.org/en-US/docs/Web/API/Document/getElementById) - Returns an element where the element matches the `id` attribute of the element.

[`document.getElementByClassName(class:string)`](https://developer.mozilla.org/en-US/docs/Web/API/Document/getElementsByClassName) - Returns an array of elements where the elements matches the `class` attribute.

[`document.getElementByTagName(name:string)`](https://developer.mozilla.org/en-US/docs/Web/API/Document/getElementsByTagName) - Returns an array of elements where the elements matches the HTML element.

[`document.querySelector(cssSelector:string)`](https://developer.mozilla.org/en-US/docs/Web/API/Document/querySelector) - Returns the first element where the elements satisfies the query selector.

[`document.querySelectorAll(cssSelector:string)`](https://developer.mozilla.org/en-US/docs/Web/API/Document/querySelectorAll) - Returns an array of elements where the elements satisfies the query selector.

#### 1.2.1.2 Altering the DOM

##### 1.2.1.2.1 Creating and Placing New Nodes

[`document.createElement(tagname:string, options:object)`](https://developer.mozilla.org/en-US/docs/Web/API/Document/createElement) - Creates an HTML element

[`Node.appendChild(child)`](https://developer.mozilla.org/en-US/docs/Web/API/Node/appendChild) - Adds a child at the end of the list of children of the Html element `Node` and returns a reference to the newly added node.

[`parentNode.insertBefore(newNode, referenceNode)`](https://developer.mozilla.org/en-US/docs/Web/API/Node/insertBefore) - inserts a node before the reference node as a child of the parent node.  ReferenceNode is not optional; either pass a node or null.  Returns the added child except when a new node is a document fragment.

##### 1.2.1.2.2 Useful properties on Node/Element

[`childNodes`](https://developer.mozilla.org/en-US/docs/Web/API/Node/childNodes) - collection of all child elements of the parent element.

[`firstChild`](https://developer.mozilla.org/en-US/docs/Web/API/Node/firstChild) - the first child of the parent element.

[`lastChild`](https://developer.mozilla.org/en-US/docs/Web/API/Node/lastChild) - the last child of the parent element.

[`hasChildNodes()`](https://developer.mozilla.org/en-US/docs/Web/API/Node/hasChildNodes) - returns true if the parent element has children.  A good practice is to check before accessing other properties.

##### 1.2.1.2.3 Removing Elements/Nodes

[`Node.removeChild(child)`](https://developer.mozilla.org/en-US/docs/Web/API/Node/removeChild) - child is the node to be removed.  Returns the removed element/node.

##### 1.2.1.2.4 Replacing elements

[`parentNode.replaceChild(newChild, oldChild)`](https://developer.mozilla.org/en-US/docs/Web/API/Node/replaceChild) - replaces `oldChild` node with the `newChild` given the `parentNode`'s children.  Returns the `oldChild`.

### 1.2.2  Implement Media Controls

#### 1.2.2.1 Video

[`<video>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/video)

##### Attributes

* [`src`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/video#attr-src) - path to video
* [`controls`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/video#attr-controls) - displays video playback controls and volume

<p data-height="313" data-theme-id="dark" data-slug-hash="pxdMxY" data-default-tab="html,result" data-user="rjannati" data-pen-title="Video Example" class="codepen"><a href="https://codepen.io/rjannati/pen/pxdMxY/"> Video Example </a></p>
 <script src="https://static.codepen.io/assets/embed/ei.js"></script>

##### Children

Fallback content is displayed when video is not supported by the browser.

```HTML
<video><p>This browser does not support embedded video</p></video>
```

Not all browsers support the same codec.  In order to support multiple codecs, the `<source>` tag can be used.

```HTML
<video>
    <source src="video.mp4" type="video/mp4"/>
    <source src="video.avi" type="video/avi"/>
</video>
```

`<source>` has the follwing attributes

* `src` - path of the video file
* `type` - mime type of the video file.

##### Other attributes

* `width` & `height` - can be controlled via css
* `autoplay` - plays the video immediately
* `loop` - loops video playback
* `muted` - play with sound turned off by default
* `poster` - url of image to display before a video is played
* `preload` - how to preload the video
  
  * `none` - does not buffer file
  * `auto` - buffers media file only
  * `metadata` - buffers only the metadata of the video file.

##### Video Text Tracks

`<track>` - new child element of video which should be placed after all source elements.

attributes

kind - type of track, subtitles, captions, descriptions
src - path of `vtt` file
srclang - language of subtitles

#### 1.2.2.2 Audio

`<audio>`

It is essentially the same as the video element, but has no width and height attribute (no visual component) nor a poster attribute.

### 1.2.3  Implement HTML5 Canvas

`<canvas>` is an element used to draw graphics in JavaScript.

When no `width` and `height` is specified, the width and height will be 300 x 150 pixels.

If renderings seem distorted, specify the width and height either by setting the HTML attributes, or manipulating the canvas via the DOM using JavaScript.

`<canvas>` has fallback content; therefore, an ending tag is required.

rendering context - used to create & manipulate content in a canvas. Typically, the context provides methods to draw.

```JavaScript
var canvas = document.getElementById('canvas');
if(canvas.getContext) {
    var ctx = canvas.getContext('2d');
    //drawing code here...
} else {
    console.log('canvas is not supported by the browser');
}
```

`<canvas>` by default, has a coordinate system where the top left corner is the origin (0,0).  The x-axis starts at the top left corner and increases as you move right.  The y-axis also starts at the top left corner and increases  as you move down.

The origin can be translated to a different position.

#### 1.2.3.1 Drawing Rectangles

[`ctx.fillRect(x, y, width, height)`](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/fillRect) - Creates a rectangle at the coordinate (x, y) with the specified width and height.

[`ctx.strokeRect(x, y, width, height)`](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/strokeRect) - Creates a rectangle using the current stroke style.

[`ctx.clearRect(x, y, width, height)`](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/clearRect) - Sets all pixels in the rectangle defined to transparent black, erasing all content.

[`ctx.rect(x,y, width, height)`](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/rect) - creates a rectangle at (x, y) with given width and height.  It does not render anything, however subsequently calling `ctx.fill()` or `ctx.stroke()` will render the rectangle.

#### 1.2.3.2 Drawing Paths

Paths are a list of points that are connected.

Steps to create paths:

1. Create the path - `ctx.beginPath()`
2. Use drawing commands
3. Once path as been created, stroke or fill the path to render.

[`ctx.beginPath()`](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/beginPath) - starts a new path.

##### 1.2.3.2.1 Path Methods

[`ctx.moveTo(x, y)`](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/moveTo) - Moves the pen to the specified coordinates.

[`ctx.lineTo(x, y)`](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/lineTo) - Draws a line from the current position to (x, y)

[`ctx.arc(x, y, radius, startAngle, endAngle, antiClockwise)`](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/arc) - draws an arc where (x,y) is the center.
The `startAngle` and `endAngle` are in radians.  `antiClockwise` is an optional parameter where if true, then draws the arc counter clockwise.

[`ctx.arcTo(x1, y1, x2, y2, radius)`](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/arcTo) - adds a circular arc with the given control points and radius.  This method is commonly used to make rounded corners.

#### 1.2.3.3 Bezier and Quadratic Curves

[`ctx.quadraticCurveTo(cp1x, cp1y, x, y)`](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/quadraticCurveTo) - draws a quadratic bezier curve from the current pen position to (x,y) specified by control point (cp1x, cp1y).

[`ctx.bezierCurveTo(cp1x, cp1y, cp2x, cp2y, x, y)`](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/bezierCurveTo) - Draws a cubic bezier curve from the current pen position to (x,y) given control points (cp1x, cp1y) and (cp2x, cp2y).

[`ctx.closePath()`](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/closePath) - Adds a straight line to the path going to the start of the subpath.

[`ctx.stroke()`](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/stroke) - Draws the shape by stroking the outline.

[`ctx.fill()`](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/fill) - fills the path.  When calling fill, `ctx.closePath()` does not need to be called.

#### 1.2.3.4 Path2D Objects

A `Path2D` object can be created where a reference of a path can be stored or can accept a svg path that can be drawn on the canvas.

```JavaScript
//Existing Path
var path1 = new Path2D();
path1.rect(10, 10, 100,100);

var path2 = new Path2D(path1);
path2.moveTo(220, 60);
path2.arc(170, 60, 50, 0, 2 * Math.PI);

ctx.stroke(path2);

//SVG Path
var p = new Path2D('M10 10 h 80 v 80 h -80 Z');
ctx.fill(p);
```

#### 1.2.3.5 Applying Styles and Colors

There are two important properties

* [`ctx.fillStyle`](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/fillStyle)
* [`ctx.strokeStyle`](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/strokeStyle)

Both of these properties can be set to a string representing CSS color, gradient object, or a pattern according to the css specification.  The default value for both will be set to black (`#000000`).

```JavaScript
//css hex color
ctx.fillStyle = '#cc0000';
//rgb values
ctx.fillStyle = 'rgba(255, 165, 0, 1)';
```

Also [`globalAlpha`](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/globalAlpha) or a global transparency can be set across the canvas.

```JavaScript
ctx.globalAlpha = 1.0 //range is 0.0 (fully transparent) to 1.0 (fully opaque)
```

#### 1.2.3.6 Line Styles

Lines can be styled using the following properties:

[`lineWidth`](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/lineWidth) - set width of line in space units.

[`lineCap`](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/lineCap) - sets the appearance of the ends of lines.  Can be of the following values:

* `butt`
* `round`
* `square`

[`lineJoin`](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/lineJoin) - sets the appearance of the corners where the lines meet.  Can be of the following values:

* `bevel`
* `round`
* `miter`

[`miterLimit`](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/miterLimit) - determines how far the outside connection point can be placed from the inside connection point.

[`ctx.getLineDash()`](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/getLineDash) - returns the dash patterns as an array of numbers.

[`ctx.setLineDash()`](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/setLineDash) - sets the current line dash pattern where `segments` is an array of numbers specifing the dash pattern.

#### 1.2.3.7 Gradients

[`ctx.createLinearGradient(x1, y1, x2, y2)`](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/createLinearGradient) - creates a linear gradient object with a starting point of (x1,y1) and ending point of (x2, y2).
Returns a [`gradient`](https://developer.mozilla.org/en-US/docs/Web/API/CanvasGradient) object.

[`ctx.createRadialGradient(x1, y1, r1, x2, y2, r2)`](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/createRadialGradient) - creates a radial gradient.
Returns a [`gradient`](https://developer.mozilla.org/en-US/docs/Web/API/CanvasGradient) object.

[`gradient.addColorStop(offset, color)`](https://developer.mozilla.org/en-US/docs/Web/API/CanvasGradient/addColorStop) - adds a new stop defined by the `offset` and `color`.  
`offset` - value between 0 and 1 and denotes the relative position of the color within the gradient.
`color` - represents a CSS color string.

The gradient can be applied by setting the `fillStyle` or `strokeStyle` to the gradient object.

```JavaScript

(function() {
  var canvas = document.getElementById("canvas");
  
  if(canvas.getContext) {
   var ctx = canvas.getContext("2d");

   ctx.moveTo(25, 25);
   ctx.rect(25,25, 100, 100);

   var gradient = ctx.createLinearGradient(25, 25, 25, 125);
   gradient.addColorStop(0, '#fff');
   gradient.addColorStop(.3, '#00f');
   gradient.addColorStop(.6, '#0f0');
   gradient.addColorStop(.9, '#f00');

   ctx.fillStyle = gradient;
   ctx.fill();
  }
})();

```

#### 1.2.3.8 Patterns

[`ctx.createPattern(image, type)`](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/createPattern) - creates and returns a new canvas pattern object.  

* `image` - can be HTML image, HTML video, another canvas.
* `type` - specifies how to create the pattern with the following string values below:

  * `repeat` - tiles image in both vertical and horizontal directions.
  * `repeat-x` - tiles image horizontally
  * `repeat-y` - tiles image vertically
  * `no-repeat` - image is not tiled or repeated.  It is used only once.

The pattern can be applied by setting the `fillStyle` or `strokeStyle` to the pattern object.

```JavaScript

(function() {
  var canvas = document.getElementById("canvas");
  
  if(canvas.getContext) {
   var ctx = canvas.getContext("2d");

   ctx.moveTo(25, 25);
   ctx.rect(25,25, 100, 100);

   var image = document.createElement('img');
   image.src = 'https://5.imimg.com/data5/JD/RK/MY-27600317/car-parking-tile-500x500.png';

   var pattern = ctx.createPattern(image, "repeat");

   ctx.fillStyle = pattern;
   ctx.stroke();
   ctx.fill();

  }
})();
```

#### 1.2.3.9 Shadows

There are only four properties when setting shadows:

* [`ctx.shadowOffsetX`](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/shadowOffsetX) - horizontal offset of shadow (float value)
* [`ctx.shadowOffsetY`](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/shadowOffsetY) - vertical offset of shadow (float value)
* [`ctx.shadowBlur`](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/shadowBlur) - indicates the size of the blurring effect.
* [`ctx.shadowColor`](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/shadowColor) - css color value as a string that indicates the color of the shadow.

```JavaScript
(function() {
  var canvas = document.getElementById("canvas");
  
  if(canvas.getContext) {
   var ctx = canvas.getContext("2d");

   ctx.moveTo(25, 25);
   ctx.rect(25,25, 100, 100);
   ctx.fillStyle = "#c00";

   ctx.shadowColor = "#999";
   ctx.shadowBlur = 20;
   ctx.shadowOffsetX = 15;
   ctx.shadowOffsetY = 15;

   ctx.stroke();
   ctx.fill();

  }
})();
```

#### 1.2.3.10 Drawing Text

Text can also be drawn in the canvas in the following manner:

[`ctx.fillText(text, x, y, [maxWidth])`](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/fillText) - Fills given text at the position (x,y) with an optional maximum width
[`ctx.strokeText(text, x, y, [maxWidth])`](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/strokeText) - Strokes given text at the position (x,y) with an optional maximum width

Text can be styled using the following properties on the context object:

* [`ctx.font`](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/font) - string that uses the same syntax as the css font property to set the text style.
* [`ctx.textAlign`](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/textAlign) - set the text alignment with the following possible string values:
  * `start` (default)
  * `end`
  * `left`
  * `right`
  * `center`
* [`ctx.textBaseline`](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/textBaseline) - baseline alignment setting with the following possible string values:
  * `top`
  * `hanging`
  * `middle`
  * `alphabetic` (default)
  * `ideographic`
  * `bottom`
* [`ctx.direction`](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/direction) - direction of text with the following possible string values:
  * `ltr` - left to right (english, spanish)
  * `rtl` (arabic, hebrew)
  * `inherit` (default)

```JavaScript
(function() {
  var canvas = document.getElementById("canvas");
  
  if(canvas.getContext) {
   var ctx = canvas.getContext("2d");

   ctx.fillStyle = "#0cc";
   ctx.font = "48px Helvetica";
   ctx.fillText("Hello World", 55, 55);
   ctx.strokeText("Hello World", 55, 55);

  }
})();
```

#### 1.2.3.11 Drawing Images

There is a two step process to drawing images on the `<canvas>`

1. Get a reference to the HTML image, canvas, svg, or video.
2. Draw the image using `ctx.drawImage(...)`.

`ctx.drawImage(...)` has several variants:

[`ctx.drawImage(image, x, y)`](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/drawImage) - draws the image at the specified (x,y) coordinate.
[`ctx.drawImage(image, x, y, width, height)`](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/drawImage) - the image can be scaled to the specified width and height.
[`ctx.drawImage(image, sx, sy, sWidth, sHeight, dx, dy, dWidth, dHeight)`](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/drawImage) - allows cropping ability and parameters are specified below:

* `image` - the image to draw
* `sx` - starting x value of the source image
* `sy` - starting y value of the source image
* `sWidth` - width of the source rectangle to crop
* `sHeight` - height of the source rectangle to crop
* `dx` - destination x coordinate value
* `dy` - destination y coordinate value
* `dWidth` - the value to scale the destination width
* `dHeight` - the value to scale the destination height

```JavaScript
(function() {
  var canvas = document.getElementById("canvas");
  
  if(canvas.getContext) {
   var ctx = canvas.getContext("2d");

   ctx.fillStyle = "#c00";
   ctx.font = "20px Helvetica";
   ctx.fillText("Autobots, transform and roll out!", 55, 55);

   var image = document.createElement("img");
   image.src = "https://tfwiki.net/mediawiki/images2/3/3a/G1OptimusPrimeStockFootage.jpg";
   ctx.drawImage(image, 55, 70, 100, 200);
  }
})();
```

### 1.2.4  Implement SVG Graphics

SVG is an xml based markup language to describing 2D vector graphics.

SVG elements can have event handlers such as `onClick` and `onMouseOver`.

TODO: SVG Example.

---

## 1.3 Apply styling to HTML elements programmatically

### 1.3.1 Change the location of an element

It is important to know some things about CSS positioning.  

To change the type of positioning for an element: `element.style.position = ['absolute' | 'relative' | 'fixed' | 'static' | 'sticky']`

To change the positioning values: `element.style.top, element.style.left`

### 1.3.2 Apply a transform (2d)

#### 1.3.2.1 `transform` Property

[`transform`](https://developer.mozilla.org/en-US/docs/Web/CSS/transform) - allows you to transform the element using the following transformation functions:

* `translate(tx, ty)` - moves an element on the x-axis by `tx` and on the y-axis by `ty`.
* `translateX(tx)` - moves an element horizontally by `tx`.  
* `translateY` - moves an element vertically by `ty`.
* `scale(sx, sy)` - scales an element along the x-axis by `sx` and along the y-axis by `sy`
* `scaleX(sx)` - scales an element horizontally by `sx`.
* `scaleY(sy)` - scales an element vertically by `sy`
* `skew(ax, ay)` - distorts an element along the x-axis by the angle `ax` and along the y-axis by the angle `ay`.
* `skewX(ax)` - skew along the x-axis by angle `ax`
* `skewY(ay)` - skew along the y-axis by angle `ay`
* `rotate(a)` - rotates the element by an angle value `a`.  A positve value will be in the clockwise direction where as a negative value will be counter clockwise.
* `rotateX(a)` - rotates an element along the x-axis by angle value `a`.
* `rotateY(a)` - rotates an element along the y-axix by angle value `a`;

Note:  the angle can be expressed in degrees, radians, gradians, or turns. See <https://developer.mozilla.org/en-US/docs/Web/CSS/angle>

#### 1.3.2.2. `transform-origin` Property

[`transform-origin`](https://developer.mozilla.org/en-US/docs/Web/CSS/transform-origin)

The transformation origin is the point around which a transformation is applied.

`transform-origin` can have one, two or three values.

`transform-origin {horizontal} {vertical} {z-offset}`

Valid horizontal values are length, percentages or the keywords `center`, `left` and `right`.

Valid vertical values are length, percentage, or the keywords `top`, `center`, or `bottom`.

Valid z-offset values must be a length.

[`<length>`](https://developer.mozilla.org/en-US/docs/Web/CSS/length)
[`<percentage>`](https://developer.mozilla.org/en-US/docs/Web/CSS/percentage)

### 1.3.3 Show and hide elements

There are two ways to show and hide elements.

`element.style.display` - if this property is set to `none`, not only will the element be not visible, but the element will not exist in the rendered page.  The other values such as `block` and `inline` will show the element.  The value `block` will render the element as a block element where as `inline` will render the element as an inline element.

`element.style.visibility` - if the value of the property is set to `hidden`, then the element will not be visble on the page, but will still take up space as if it were on the page.  The value `visible` will display the element or make it visible.

---

## 1.4 Implement HTML5 APIs

### 1.4.1 Implement Storage APIs

The Web Storage API allows you to store data items via JavaScript. [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/Storage)

The browser provides two types of storage mechanisms.  A different storage object is used for each origin.

* [`window.sessionStorage`](https://developer.mozilla.org/en-US/docs/Web/API/Window/sessionStorage) - gets cleared when the browser is closed for the current origin.
* [`window.localStorage`](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage) - stored data is saved across browser sessions indefinitely for the current origin.

[`Storage.length`](https://developer.mozilla.org/en-US/docs/Web/API/Storage/length) - read only property which gives the number of items stored.

[`Storage.getItem(key)`](https://developer.mozilla.org/en-US/docs/Web/API/Storage/getItem) - returns item with the given key.  This is also equivalent to `localStorage[key]`

[`Storage.setItem(key, value)`](https://developer.mozilla.org/en-US/docs/Web/API/Storage/setItem) - sets the storage for the given key value combination.  This is also equivalent to the following:

* `localStorage[key] = value;`
* `localStorage.key = value;`

[`Storage.removeItem(key)`](https://developer.mozilla.org/en-US/docs/Web/API/Storage/removeItem) - removes the item for the specified key.

[`Storage.clear()`](https://developer.mozilla.org/en-US/docs/Web/API/Storage/clear) - clears the storage.

TODO: Storage Example.

### 1.4.2 Geolocation API

A reference to the geolocation api can be obtained via this path: [`window.navigator.geolocation`](https://developer.mozilla.org/en-US/docs/Web/API/Navigator/geolocation).

`geolocation` has the following methods:

* [`geolocation.getCurrentPosition(success, error, [options])`](https://developer.mozilla.org/en-US/docs/Web/API/Geolocation/getCurrentPosition) - gets the current position of the device
  * `success` - callback function for success that takes a [`Position`](https://developer.mozilla.org/en-US/docs/Web/API/Position) object as its sole parameter.
  * `error` - callback function for error that takes a [`PositionError`](https://developer.mozilla.org/en-US/docs/Web/API/PositionError) object as its sole parameter.
  * `options` - optional [`PositionOptions`](https://developer.mozilla.org/en-US/docs/Web/API/PositionOptions) argument
* [`geolocation.watchPosition(success, error, [options])`](https://developer.mozilla.org/en-US/docs/Web/API/Geolocation/watchPosition) - returns an long value as the id and invokes callback functions when the position changes.
* [`geolocation.clearWatch(watchId)`](https://developer.mozilla.org/en-US/docs/Web/API/Geolocation/clearWatch) - removes the particular handler previously installed when using `watchPosition`

TODO: Geolocation Example

---

## 1.5 Establish the scope of objects and variables

### 1.5.1. Define the lifetime of variables

Declaring variables in JavaScript:

```JavaScript
    var x = 0.0;
//  ^        ^
//  |        |________________ variable initialization
//  |________ variable declaration
```

Uninitialized variables have a value of `undefined`.

TODO: Add Detail???  

### 1.5.2. keep objects out of the global namespace

The global namespace is where all the native JavaScript libraries "live".
For example in the browser, the global namespace is `window`.  In NodeJS, it is `global`.

It is best to avoid creating variables in the global namespace.

There are two ways to do this:

#### Create a Namespace Object

```JavaScript
var com = {};
com.Bookstore = {};
com.Bookstore.Book = {
    title: 'A Tale of Two Cities',
    genre: 'Fiction',
    author: 'Charles Dickens'
};

```

#### Use an IIFE

An IIFE (pronounced iffy) is an immediately-invoked function expression.  As the name says, this function expression is executed immediately.

It usually has the form of the following:

```JavaScript
//basic iife
(function() {
    /* Your code goes here... */
})();

//passing variables into the scope...
(function(geoLocation, storage){

    //Do work with geoLocation and storage parameters...

})(window.navigator.geolocation, window.localStorage);

```

### 1.5.3. Use the “this” Keyword to Reference an Object That Fired an Event

TODO: Format this section so the content is structured better...

The `this` keyword can be a bit confusing and needs to be explained more thoroughly.  

Global Context - `this` refers to the global object whether in strict mode or not.

Function Context - value of `this` depends on how the function was called.

Simple Call

If not in strict mode, `this` refers to the global object.

In strict mode, the value of `this` remains at whatever it was set to when entering the execution context.

```Javascript

function f2() {
    "use strict";
    return this;
}

var x = f2(); //the value of x is undefined.

var y = window.f2(); ///the value of y is window.
```

To pass the value of `this` from one context to another, use `call` or `apply`

`function.call(thisArg, arg1, arg2, ...)`

* `thisArg` - the value of `this`
* `arg1`, `arg2`, ... - arguments of the function.

`call` returns the result of the calling function with the specified `thisArgs` and arguments.

`function.apply(thisArg, argsArray)`

* thisArg - the value of `this` provided to the function
* argsArray = array specifing the arguments that should be passed to the function.

`function.bind(thisArg, arg1, arg2, arg3, ...)`

Returns a copy of the given function where `thisArg` is this and `argsX` are parameters passed to the function.
The function returned is permanently bonded to the `thisArg`.

Arrow Functions

`this` retains the value of the enclosing lexical context's `this`.  In global code, `this` will be the global object.

As an Object Method

When a function is called as a method of an object, its `this` is set to the object the method is called on.

```JavaScript
var o = {
    age: 37,
    getAge: function() {
        return this.age;
    }
};

console.log(o.f()) //37
```

This behavior is not at all affected by how or where the function was defined.  The same notion holds true on the object's prototype chain.

Also the same notion holds true with JavaScript getters and setters.

As a Constructor

When a function is used as a constructor, its `this` is bound to the new object being constructed.

```JavaScript
function MyObject() {
    this.a = 37;
}

var o = new MyObject();
o.a === 37; //true
```

As a DOM Event Handler

When a function is used as an event handler, its `this` is set to the element the event fired from.

```JavaScript
//assume there is an element with id of 'testElement'
function bluify(e) {
    console.log('id of this: ', this.id)
    this.style.backgroundColor = '#a5d9f3';
}

var element = document.getElementById('testElement');
element.addEventListener('click', bluify, false);

//on the click event, the console will log 'testElement'
```

In an Inline Event Handler

When the code is called from an inline event handler, its `this` is set to the DOM element on which the listener was placed.

```HTML
<button id='Hello' onClick='alert(this.id);'>
Click Me
</button>
<!-- The alert should display the id with string 'Hello' -->
```

### 1.5.4. Scope Variables Locally and Globally

TODO: summarize [this](https://toddmotto.com/everything-you-wanted-to-know-about-javascript-scope/)

---

## 1.6 Create and implement objects and methods

TODO: format section

### 1.6.1. Implement native objects

Native objects are available to the developer directly through javascript.

```JavaScript

//static native object
Math.sqrt(144);

//instance of native object
var arr = new Array(1, 2, 3, 4);
```

`new` - instructs the runtime to allocate a new object of the type specified.

wrapper object - wraps up native types such as a string or number.  The runtime creates a wrapper object dynamically.

```JavaScript
var txt = 'Hello World!';
txt.indexOf('ell'); // <--- a wrapper object is of string is automatically created for txt.
```

### 1.6.2. Create Custom Objects and Custom Properties for Native Objects Using Prototypes and Functions

#### 1.6.2.1. Creating an Object Using an Object Literal

```JavaScript
var book = {
    isbn: "5555",
    length: 520,
    flipTo: function(page) {
        console.log('flipping to page ', page);
    }
};
```

#### 1.6.2.2. Create an Object using a Constructor Function

```JavaScript
function Person(name) {
    this.name = name;
    this.greet() = function() {
        console.log("Hello I am " + name);
    }
};

var p = new Person('Bob');
```

#### 1.6.2.3. Creating an Object Using an Object Constructor

```JavaScript
var person = new Object();
person.name = 'Bob';
```

This is essentially the equivalent to

```JavaScript
var person = {};
person.name = 'Bob';
```

#### 1.6.2.4. Creating an Object Using `Object.create()`

```JavaScript
var person = {
    name: 'Bob',
    age: 35
}

var newPerson = Object.create(person);
```

[TODO: Incorporate reference into this section.](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/create)

#### 1.6.2.5. Prototypes

**prototype** - Objects in JavaScript have a prototype object where inherited members (methods and properties) are defined.

TODO: Summarize following link: <https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Objects/Object_prototypes>

### 1.6.3. Inherit from an object

Inheritance in JavaScript is acheieved via prototypical inheritance.  

Lets take the following example:

```JavaScript
function Car(make, model, year) {
    this.make = make;
    this.model = model;
    this.year = year;
}

Car.prototype.start = function() {
    console.log('Car started.');
}
```

Lets create another function constructor called SportsCar.  The example below will use the `Function.call()` method to inherit properties from the parent.

```JavaScript

function SportsCar(make, model, year, topSpeed) {
    Car.call(this, make, model, year);
    this.topSpeed = topSpeed;
}

```

Unfortunately methods, such as `Car.start()` in this particular case, are not inherited by `SportsCar` using `Function.call()`

In addittion to we must also do the following:

```JavaScript
// Set the prototype of SportsCar to that of Car
SportsCar.prototype = Object.create(Car.prototype);
// Set the prototype.constructor property to SportsCar.
SportsCar.prototype.constructor = SportsCar;
```

<https://stackoverflow.com/questions/8453887/why-is-it-necessary-to-set-the-prototype-constructor>

The `start()` method can be overridden in `SportsCar` by doing the following

```JavaScript

SportsCar.prototype.start = function() {
    console.log('VROOM!');
}

```

### 1.6.4. Implement native methods and create custom methods

TODO: Write this section up...