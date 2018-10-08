# 1. Implement and Manipulate Document Structures and Objects

## 1.0.1 Prerequisite Info
* The structure of HTML

Html enables to apply structure to a web page and to tell the browser how the content should be displayed.

Below is the anatomy of a simple html document. (Example 1.0)

```HTML
<!doctype html>
<html>       <!-- root html element -->
    <head>   <!-- head eleemnt is a container for document metadata -->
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
*  **Block** - block elements appear on its own line.  There is a line break before and after the element.  Examples are `<p>`, `<div>`, and `<table>` elements.  In the example above, the `<p id='para'>` element is a block element.
*  **Inline** - elements that are inline sit on the same line.  Examples are `<span>`, `<a>`, `<strong>`, and `<em>` elements.  In the example above, `<a id="hyperlink">` is an inline element.  


## 1.1 Create the document structure by using HTML
### 1.1.1  Structure the UI by using semantic markup including markup for search engines and screen readers such as `<section>`, `<article>`, `<nav>`, `<footer>` and `<aside>`.

HTML5 introduces a set of elements called semantic elements.  **Semantic elements** are elements that define its contents.   Examples are `<form>, <table>,  <article>`.  **Non-semantic elements**  are elements that tell nothing about its content.  Examples are `<div> <span>`.

Below is a list of semantic elements introduced in HTML5

<!--TODO:  Group these elements by function and provide examples in codepen. -->
Element    | Description
-----------|---------
[`<article>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/article)|A complete self contained composition in a document, page, appication or site|
[`<aside>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/aside)| Section of a page that is tangentially related to the content of the parenting sectioning content|
[`<details>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/details)|Interactive element taht is collapsible which provides detail information.  Also see the `<summary>` element.|
[`<figcaption>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/figcaption)|caption for figure element.|
[`<figure>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/figure)|grouping content that is self contained illustrations, diagrams, etc.|
[`<footer>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/footer)|footer for its nearest ancestor, main, sectioning content or sectioning root element.|
[`<header>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/header)|introductory content for its nearest ancestor, main element, sectioning content or sectioning root element.|
[`<mark>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/header)|represents a run of text to be highlighted.|
[`<main>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/main)|main content of body of a document or application|
[`<nav>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/nav)|section of a page that links to other pages or parts within the page.|
[`<section>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/section)|thematic grouping of content typically with a heading.|
[`<summary>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/summary)|summary, caption or legend for a `<details>` element.|
[`<time>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/time)|element that represents a time with an optional machine readable date time attribute.|
[`<h1>-<h6>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/Heading_Elements)|headings for sections from highest (`<h1>`) to lowest (`<h6>`).|
[`<progress>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/progress)| represents the completion progress of a task (determinate & indeterminate).|
[`<hgroup>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/Heading_Elements)|elements that allow the grouping of headers.   This element is not part of the W3C HTML specification but the WHATWG version of HTML|

Semantic elements aids search engine optimization (SEO) as well as screen readers.

### 1.1.2   Create a layout container in HTML

   ---

##  1.2 Write code that interacts with UI controls
1.  Programmatically add and modify HTML elements

2.  Implement Media Controls
3.  Implement HTML5 Canvas
4.  Implement SVG Graphics
##  1.3 Apply styling to HTML elements programmatically
1.  Change the location of an element
2.  Apply a transform.
3.  Show and hide elements
##  1.4 Implement HTML5 APIs
1.  Implement Storage APIs
2.  Geolocation API
##  1.5 Establish the scope of objects and variables
1.  Define the lifetime of variables 
2.  keep objects out of the global namespace 
3.  use the “this” keyword to reference an object that fired an event 
4.  scope variables locally and globally
##  1.6 Create and implement objects and methods
1.  Implement native objects
2.  Create custom objects and custom properties for native objects using prototypes and functions 
3.  Inherit from an object
4.  Implement native methods and create custom methods