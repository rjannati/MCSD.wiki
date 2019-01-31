<!--
  So I thought I can take the exam objectives and effectively break them out into individual sections.  
  However, this approach is not the best way in terms of organizing content so that the subject matter 
  can easily be learned.  I felt the way the CSS tutorial was better presented at [MDN](https://developer.mozilla.com)
  Not only were the exam objectives covered, but the way CSS was presented and taught was much better.

  In light of this, I am going to summarize the content on MDN and reference the exam objectives covered 
  in the MDN summary sections.  I will have to go back and update the rest of the sections.
-->

# 4. Use CSS3 in Applications

CSS is a language that defines how documents are to be displayed.  It mainly deals with styling, and layout.  

## 4.1 Introduction

We define a set of rules on how an HTML, SVG, or XML element in a CSS stylesheet.  The browser parses HTML and CSS and converts it into a DOM tree.  The HTML DOM and CSS DOM are then "merged" to render the document.

There are three ways to apply CSS to an HTML Document

#### External Stylesheets

The `<link>` element in the `<head>` element references an external stylesheet in the html document.

```HTML

<!DOCTYPE html>
<html>
    <head>
        <link rel="stylesheet" href="styles.css">
    </head>
    <body></body>
</html>

```

#### Internal Stylesheet

```HTML

<!DOCTYPE html>
<html>
    <head>
        <style>
            body {
                color: green;
            }
            h1 {
                background-color: black;
                color: white;
            }
        <style>
    </head>
    <body> ... </body>
</html>

```

#### Inline styles

the `style` attribute can contain css rules that defines the style of that element.

```HTML

<p style="color:red; border: 1px solid black;"> Blah Blah blah </p>

```

### 4.1.1. Syntax

#### Breaking Down the Ruleset

CSS consistes of **properties** which identify which style to change (`color`, `font`, `background-color`).  Each property has a **value** that defines how the property should change.

A property value combination is a CSS **declaration**.  A group of declarations is a **declarations block**  In order to apply the declarations to an element or set of elements, we also need a **selector**.  A **selector** is an expression that matches an element or elements on an HTML page.  The selector plus the declaration block is called a **ruleset** or a **rule**.

```CSS
/*  Parts of a CSS rule */

p                /* <-- Selector */
{                /* <-- Start of the declaration block */
    color: red;  /* css declaration, 'color' is the property and 'red' is the value
}                /* end of declaration block */

```

#### At-rules

**At-rules** are used to convey metadata conditional information or other descriptive information.  They start with an `@` character and an identifier afterwards.

**List of Some At-Rules**

[`@charset`](https://developer.mozilla.org/en-US/docs/Web/CSS/@charset) - specifies the character encodine used in a stylesheeet.

Example:

```CSS

@charset "utf-8";

```

**Nested statements** are usually used in conjuction with some at-rules a block of css rules that will be applied if a condition has been met.  It is used in conjunction with the `@media`, `@supports`, and @document at-rules.

#### Comments

Comments in CSS are text in between the  `/*` and `*/` characters.

`/* This is a CSS comment. */`

### 4.1.2. Selectors

#### Basics

##### Type or Element Selectors

Case insensitive match for a particular element name.  

The following rule will apply the CSS rule to all `<p>` elements in the document.

```CSS
p {
    color: blue;
    background-color: yellow;
}

```

##### Class Selectors

Matches an element by the element's `class` attribute's value.

```CSS

/* will match any element that has the class="red-text" and apply that style */
.red-text {
    color:red;
}

```

##### Id Selectors

Matches an element by the element's `id` attribute value.  Ids must be unique to the element within the document.

```CSS

#notification {  /* will match an element with id="notification"  */
    color: orange;
    border: 1px solid black;
}

```

##### Universal selector

`*` - selects all elements in a page.  It is usually used with other selectors.

```CSS

* {  /* All elements will be matched */
    background-color: #ccc;
    border: 1px solid black;
}

```

#### Attribute Selectors

Attribute selectors will select elements based on attributes and attribute values.

##### Presence and Value Attribute Selectors

`[attr]` - selects elements with attribute `attr` regardless of value.
`[attr=val]` - selects elements with attribute `attr` and the value equal to `val`.  String values are in quotes.
`[attr~=val]` - selects elements with attribute `attr` and that attribute contains a space separated word of `val`

##### Substring Value Attribute Selectors

`[attr^=val]` - selects all elements with attribute `attr` where the value **starts** with `val`
`[attr$=val]` - selects all elements with attribute `attr` where the value **ends** with `val`
`[attr*=val]` - selects all elements with attribute `attr` where the value **contains** the substring `val`.

#### Pseudo-Classes

<https://developer.mozilla.org/en-US/docs/Web/CSS/Pseudo-classes>

A pseudo-class is a keyword added to a selector that specifies the state of an element.

This is useful, for instance when styling a checkbox when it is checked or disabled.  A common case is styling links.  An example is shown below.

```CSS

/* Assume the HTML document has anchor tags */

a{
    color: blue;
    font-weight: bold;
}

a:hover {  /* When mouse is over link, apply this rule. */
    color: green;
}

a:visited { /* when link has been visited, apply this rule */
    color: grey;
    text-decoration: none;
}

```

#### Pseudo Elements

<https://developer.mozilla.org/en-US/docs/Web/CSS/Pseudo-elements>

A pseudo-element is a keyword added to a selector that lets you style a specific part of the selected element.

```CSS

p::first-line {
    text-decoration: bold;
}

p::first-letter {
    font-size: 200%;
    background-color: grey;
}

```

#### Combinators

<https://developer.mozilla.org/en-US/docs/Learn/CSS/Introduction_to_CSS/Combinators_and_multiple_selectors>

Selectors can be grouped and combined.  

Below is a table of combinators.

| Name                        | Syntax  | Selects                                                                                                                     |
| --------------------------- | ------- | --------------------------------------------------------------------------------------------------------------------------- |
| Group of selectors          | `A, B`  | Any element matching `A` and/or `B`                                                                                         |
| Descendant Combinator       | `A B`   | Any element matching `B` that is a descendant of an element matching `A`                                                    |
| Child Combinator            | `A > B` | Any element `B` that is a direct child of element matching `A`                                                              |
| Adjacent Sibling Combinator | `A + B` | Any element matching `B` that is the next sibling of an element matching `A` ( that is, the next child of the same parent). |
| General Sibling Combinator  | `A ~ B` | Any element matching `B` that is one of the next siblings of an element matching `A`                                        |

### 4.1.3. CSS Values and Units

#### Numeric Values

There are properties that take numeric values that indicate size, position, etc.

##### Absolute Units

* `px` - pixel units are shown as `50px`
* `q` - quarter millimeters
* `mm` - millimeters
* `cm` - centimeters
* `in` - inches
* `pt` - point (a typographic unit that is 1/72 of an inch)
* `pc` - pica (12 points)
  
##### Relative Units

* `em` - value that is equal to the current font size.  Note that font sizes are inherited by elements from their parents so, the base size can change.
* `rem` - 1 `rem` represents the font size of the root element.  Inherited font sizes have no effect.
* `ex` - height of a lowercase x
* `ch` - width of the number zero
* `vw` - 1/100 of viewport width
* `vh` - 1/100 of viewport height

##### Unitless Values

Zero is going to be zero regardless of the unit.  So it could be possible to see something like `margin: 0;`.

Another example is line height, because it acts as a multiplying factor. `line-height: 1.5;`

#### Percentages

<https://developer.mozilla.org/en-US/docs/Learn/CSS/Introduction_to_CSS/Values_and_units#Percentages>

Percentages can also be used in width and height to specify a dimension based on a percentage of the parent container. Ex: `width: 45%;`

Also percentages can be used in font sizes as well and are sized as a percentage of parent font size like `em`s.

#### Colors

##### Keywords

Keyword values are string values that represent a color.  The color red is represented by the string `red`.

[Full list of keyword colors](https://developer.mozilla.org/en-US/docs/Web/CSS/color_value#Color_keywords)

##### Hexadecimal values

Hex values consist of a value with a hash/pound symbol followed by six hexadecimal numbers.

```CSS

p {
    color: #000000; /* black*/
    background-color: #00ff00; /* Green */
}

```

##### RGB/RGBA

RGB value is a function `rgb()` that takes three parameters.  A red color value, green color value, blue color value.  Each color value is a number between 0-255.

```CSS

p: {
    color: rgb(255, 0, 0); /* red */
}

```

`rgba()` is simliar to `rgb()` except it accepts a forth parameter for transparency which is a numerical decimal value between 0 and 1.  Zero is fully transparent and 1 is opaque.

##### HSL/HSLA

The HSL value is also a function that accepts three parameters to provide a color.

1. **hue** - the base shade of the color which is a value between 0 and 360. See <https://en.wikipedia.org/wiki/Hue>
2. **saturation** - a percentage value that denotes the saturation of the color.  0 is no color (shade of grey), where 100% is full color saturation.
3. **lightness** - a percentage value of how light/bright the color is.  O is black, and 100% is full light (appear white)

```CSS

p {
    color: hsl(0, 100%, 50%); /* red */

    background-color: hsl(240, 100%, 50%); /* blue */
}

```

`hsla()` is simliar to `hsl()` except it accepts a forth parameter for transparency which is a numerical decimal value between 0 and 1.  Zero is fully transparent and 1 is opaque.

##### Opacity

Another way to set transparency is to set the `opacity` property.  Again 0 is fully transparent, and 1 is fully opaque. Ex: `opacity: 0.5;`

#### Functions

CSS has functions that can operate as values. `rgb()` and `hsl()` are examples of them.

[List of CSS functions](https://www.w3schools.com/cssref/css_functions.asp).

### 4.1.4. Cascade and Inheritance

There may be cases where multiple CSS rules can match the same element.  This section deal which rules gets applied.

#### Cascade

There are three factors that determine which rules get applied.

1. Importance
2. Specificity
3. Source order

##### Importance

Any declaration that is marked as `!important` will win over all others.

Generally the use of `!important` is discouraged and is not considered a best practice, however, it is there if a rule cannot be rewritten.

Example: `color: blue !important`

##### Specificity

<https://developer.mozilla.org/en-US/docs/Learn/CSS/Introduction_to_CSS/Cascade_and_inheritance#Specificity>

This is a measure of how specific a selector is and how many elements it could match.  Depending on the selector being used, certain selectors can outweigh others in priority.

You can measure specificity in terms of a score that has 4 digits. Here is how specificity is scored:

1. If the css style is inside a style attribute, then its specificity score is 1000, otherwise it is zero.
2. If the selector has an id selector, then 100 points is added to the specificity score for each id selector.
3. If the selector has a class, attribute, or pseudo-class selector, then add 10 for each selector.
4. If the selector contains an element or a pseudo-element, then add 1 for each selector.

##### Source Order

If there are two rules, that have the same importance and specificity, the last rule defined in the stylesheet wins.

#### Inheritance

The idea of inheritance is that certain property values of the parent element are applied to its child elements.  

There will be some properties that are inherited, and some properties that do not.  Inheritance is useful because we wont have to redefine declarations for each selector.

* `font-family`, `color` is usually inherited
* `margin`, `padding`, `background-color` is not inherited.

Consult the [CSS Reference](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference) to be exactly sure which properties are inherited.

##### Controlling Inheritance

There are four property values for specifying inheritance

| Value                                                                 | Description                                                                                                                                                                                                                                             |
| --------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [`inherit`](https://developer.mozilla.org/en-US/docs/Web/CSS/inherit) | Sets the property value to a selected element to that of its parent.                                                                                                                                                                                    |
| [`initial`](https://developer.mozilla.org/en-US/docs/Web/CSS/initial) | Sets the property value to a selected element to the browser default stylesheet for that element.  If no value is set by the browser's default stylesheet and the property is naturally inherited, then the property value is set to `inherit` instead. |
| [`unset`](https://developer.mozilla.org/en-US/docs/Web/CSS/unset)     | Resets the property to its natural value.  If the property is naturally inherited, then it acts like `inherit` otherwise it acts like `initial`                                                                                                         |
| [`revert`](https://developer.mozilla.org/en-US/docs/Web/CSS/revert)   | Reverts the property to the value it would have had if the current origin had not applied any styles to it.  If the property                                                                                                                            |

### 4.1.5. Box Model

The box model is the foundation for layout and is represented by a rectangular box.

#### Box Properties

![The Box Model](https://mdn.mozillademos.org/files/13647/box-model-standard-small.png)

NOTE: The content box is the area in which content is displayed.

1. `width` and `height` directly control the size of the content box.
2. `padding` is the margin between the content box and the `border`.
3. `border` sits between the `padding` and `margin`.
4. `margin` surrounds the `border` and everything else inside it.  It pushes up against other CSS boxes.

#### Box Manipulation

##### Overflow

[`overflow`](https://developer.mozilla.org/en-US/docs/Web/CSS/overflow), `overflow-x`, `overflow-y` are properties that handle how the content is displayed if the content does not fit inside the box.

It can have the following values:

* `visible` - Overflowing content is not clipped and is visible outside of the box.
* `hidden` - Overflowing content is clipped and no scrollbar is provided to view the overflow.
* `scroll` - Content is clipped to fit the box and scrollbars are always displayed.
* `auto` - Content is clipped to fit the box and scrollbars are displayed if necessary.

##### Background Clip

[`background-clip`](https://developer.mozilla.org/en-US/docs/Web/CSS/background-clip) - property that sets an element's `background-color` or `background-image` extends underneath the border.

It can have the following values:

* `border-box` - The background extends to the outside edge of the border (but underneath the border in z-ordering).
* `padding-box` - The background extends to the outside edge of the padding. No background is drawn beneath the border.
* `content-box` - The background is painted within (clipped to) the content box.

##### Outline

[`outline`](https://developer.mozilla.org/en-US/docs/Web/CSS/outline) is similar to `border` but are different in the following:

* Outlines are drown outside of an element's content and never takes up space.
* According to the spec, outlines do not have to be rectangular.

`outline` syntax

```CSS

/* style */
outline: solid;

/* color | style */
outline: #f66 dashed;

/* style | width */
outline: inset thick;

/* color | style | width */
outline: green solid 3px;

/* Global values */
outline: inherit;
outline: initial;
outline: unset;

```

#### Type of CSS Boxes

The type of box defined applied to an element is specified by the [`display`](https://developer.mozilla.org/en-US/docs/Web/CSS/display) property.  The three common values for the property are listed below:

##### `block`

A box of type `block` can have a width or height applied to it. `block` elements have content before and after appear on a new line.

##### `inline`

A box of type `inline` flows with the document text and is pretty much the opposite of `block`.  Height and width settings dont apply to the element if it is inline.

##### `inline-block`

A box of type `inline-block` flows with the document and other inline elements and can have a height and width applied to it.

## 4.2. Styling Text

### 4.2.1. Fundamental Text and Font Styling

#### Fonts

##### `color`

[`color`](https://developer.mozilla.org/en-US/docs/Web/CSS/color) - specifies the color of either the foreground or text.

##### `font-family`

[`font-family`](https://developer.mozilla.org/en-US/docs/Web/CSS/font-family)

specify a font or a list of fonts to the selected elements.

```CSS

p {
    font-family: Arial, sans-serif;
}

```

There are five generic fonts

* `serif`
* `sans-serif`
* `monospace`
* `cursive` - font that emulates cursive writing
* `fantasy` - decorative fonts.

Not all fonts are available on a client, therefore it is a good idea to provide a **font stack** so the browser has multiple fonts to fall back on.

##### `font-size`

[`font-size`](https://developer.mozilla.org/en-US/docs/Web/CSS/font-size)

Specify the size of the font.  The most common units to size text are:

* `px`
* `em`
* `rem`

Percentages can also be used.

##### `font-style`

[`font-style`](https://developer.mozilla.org/en-US/docs/Web/CSS/font-style)

Property to italicize font.  Values are

* `normal` - sets text to normal font
* `italic` - sets text to italic version of font.  If italic font is not available, italics will be simulated with `oblique`.
* `oblique` - simulated version of the italic font.

##### `font-weight`

[`font-weight`](https://developer.mozilla.org/en-US/docs/Web/CSS/font-weight)

Sets how bold the text is.

* `normal` - regular weight of the font
* `bold` - bold font
* `lighter` - one step lighter than parent's boldness
* `bolder` - one step heaver than parent's boldness
* `100-900` - numeric boldness

##### `text-transform`

[`text-transform`](https://developer.mozilla.org/en-US/docs/Web/CSS/text-transform)

Allows text to be transformed. Values are:

* `none` - no transformations applied
* `uppercase` - all text is capitalized
* `lowercase` - all text is lowercase
* `capitalize` - all first letter of each word is capitalized
* `full-width`- transforms all glyphs to be written inside a fix width square.

##### `text-decoration`

[`text-decoration`](https://developer.mozilla.org/en-US/docs/Web/CSS/text-decoration)

Sets/unsets text decorations on fonts.  Values are:

* `none` - unsets any text decorations
* `underline` - text is underlined
* `overline` - gives text an overline
* `line-through` = puts a strikethrough over text.

Multiple values can be assigned to `text-decoration`.

##### `text-shadow`

[`text-shadow`](https://developer.mozilla.org/en-US/docs/Web/CSS/text-shadow) has the following syntax that takes four properties:

```CSS

h1 {
    text-shadow: 4px 5px 6px #999999;
}

```

1. horizontal offset - required value which indicates the horizontal offset;
2. vertical offset - required value which indicates the vertical offset.
3. blur radius - Default is 0, no blur, but a higher value means that the shadow is more blurred.
4. shadow color - default is `black`, but this is the shadow color.

Multiple shadows can be applied to the same text by including multiple shadow values separated by commas.

##### `font` Shorthand Property

[`font`](https://developer.mozilla.org/en-US/docs/Web/CSS/font) - allows you to set many properties related to fonts.

it is written in the following order:

`font`: [`font-style`] [`font-variant`] [`font-weight`] [`font-stretch`] [`font-size`] [`line-height`] [`font-family`]

#### Text Layout Styles

##### `text-align`

[`text-align`](https://developer.mozilla.org/en-US/docs/Web/CSS/text-align)

Controls how the text inside a content box is aligned.  Has the following values:

* `left` - left justifies the text
* `right` - right justifies the text
* `center` - centers the text
* `justify` - spreads out text so that all lines of text are the same width.

##### `line-height`

[`line-height`](https://developer.mozilla.org/en-US/docs/Web/CSS/line-height)

Sets the height of each line of text.  Can take most length and size units, and also takes a unitless value which is multiplied against `font-size` to get line height.

##### `letter-spacing`

[`letter-spacing`](https://developer.mozilla.org/en-US/docs/Web/CSS/letter-spacing)

Sets spacing between letters.  The value can take most length and size units.

##### `word-spacing`

[`word-spacing`](https://developer.mozilla.org/en-US/docs/Web/CSS/word-spacing)

Sets spacing between words.

#### Other Font and Layout Properties

<https://developer.mozilla.org/en-US/docs/Learn/CSS/Styling_text/Fundamentals#Other_properties_worth_looking_at>

### 4.2.2. Styling Lists

#### Handling List Spacing

When styling lists it is important to keep vertical rhythm.  Vertical rhythm allows for better structure and readability in text.

<https://zellwk.com/blog/why-vertical-rhythms/>
<http://typecast.com/blog/4-simple-steps-to-vertical-rhythm>

#### List Specific Styles

##### `list-style-type`

[`list-style-type`](https://developer.mozilla.org/en-US/docs/Web/CSS/list-style-type)

Sets the marker or the "bullet" point of a list item element and can have the following values:

* `disc` - A filled circle
* `circle`- A hollow circel
* `square` - A filled square
* `decimal` - Decimal numbers beginning with one.

The list above is not exhaustive: <https://developer.mozilla.org/en-US/docs/Web/CSS/list-style-type>

##### `list-style-position`

[`list-style-position`](https://developer.mozilla.org/en-US/docs/Web/CSS/list-style-position)

Sets whether the bullets appear inside the list items or outside them before the start of each item.  The default value is outside.

* `inside` - the bullet is inside of the content box of the list item element.
* `outside` - the bullet is outside of the content box of the list item element.

##### `list-style-image`

[`list-style-image`](https://developer.mozilla.org/en-US/docs/Web/CSS/list-style-image)

This property allows for a custom image to be used as a bullet.  An example is provided below:

```CSS

ul {
  list-style-image: url('myCustomBullet.svg');
}

```

##### `list-style` shorthand property

[`list-style`](https://developer.mozilla.org/en-US/docs/Web/CSS/list-style)

`list-style` is the single shorthand property for all three of the above properties.  The values can be listed in any order and you can use one, two or all three of the values for each of the respective properties.  The `list-style-type` value is used as a fallback if for some reason the image cannot be loaded.

#### Controlling List Counting

Controlling list counting primarily deals with ordered lists (`<ol>`).  There may be instances where you may want to number the list differently.

##### `start` Attribute

Specifying a `start` attribute on the ordered list element will start counting the list at the number specified.

###### `start` code

```HTML

<ol start="3">
    <li>This number should be 3</li>
    <li>This number should be 4</li>
    <li>This number should be 5</li>
</ol>
```

###### `start` output

<ol start="3">
    <li>This number should be 3</li>
    <li>This number should be 4</li>
    <li>This number should be 5</li>
</ol>

##### `reversed` Attribute

The list will count down instead of up.

###### `reversed` code

```HTML

<ol reversed>
    <li>This number should be 3</li>
    <li>This number should be 2/li>
    <li>This number should be 1</li>
</ol>
```

###### `reversed` output

<ol reversed>
    <li>This number should be 3</li>
    <li>This number should be 2</li>
    <li>This number should be 1</li>
</ol>

##### `value` Attribute

The `value` attribute allows you to assign a value to the list item specifically.

###### `value` code

```HTML

<ol>
    <li value="3">This is 3</li>
    <li value="5">This is 5</li>
    <li value="7">This is 7</li>
</ol>

```

###### `value` output

<ol>
    <li value="3">This is 3</li>
    <li value="5">This is 5</li>
    <li value="7">This is 7</li>
</ol>

#### See Also

* <https://developer.mozilla.org/en-US/docs/Web/CSS/@counter-style>
* <https://developer.mozilla.org/en-US/docs/Web/CSS/counter-increment>
* <https://developer.mozilla.org/en-US/docs/Web/CSS/counter-reset>

### 4.2.3. Styling Links

One thing to keep in mind is that pseudo-classes help style link states effectively.

#### Link States

Each state has a corresponding pseudo-class.

* `:link` - default state of the link when it isn't in any other state.
* `:visited` - a link that has already been visited per browser's history
* `:hover` - state when the link is hovered over by the mouse pointer
* `:focus` - state when the link has focus, link has been "tabbed" to or HTMLElement.focus() is called.
* `:active` - state when link is activated or clicked on.

#### Default Styles

* Links are underlined
* Unvisited links are blue
* Visited links are purple
* Hovering a link changes the pointer to a hand icon
* Focus links have an outline around them
* Active links are red.

The default behavior can be changed via these CSS properties

* `color`
* [`cursor`](https://developer.mozilla.org/en-US/docs/Web/CSS/cursor) - changes mouse pointer style
* [`outline`](https://developer.mozilla.org/en-US/docs/Web/CSS/outline)

##### LoVe Fears HAte

When styling links, order is important since each style builds off each other.  So, the mnemonic **L**o**V**e **F**ears **HA**te specifies an order that should be preserved when styling links.

```CSS

a {}
a:link {}
a:visited {}
a:focus {}
a:hover {}
a:active {}

```

#### Including Icons on Links

TODO:  Will include later as this is not a priority right now.

#### Styling Links as Buttons

Unordered lists can be styled as buttons.

### 4.2.4. Web Fonts

Web fonts allow custom fonts for your web page for customized styling.

#### `@font-face`

The [`@font-face`](https://developer.mozilla.org/en-US/docs/Web/CSS/@font-face) block allows you to define a custom `font-family` value for your css file.  The basic syntax is shown below:

```CSS

@font-face {
    font-family: "mySansSerifFont";
    src: url("mySansSerifFont.ttf");
}

html {
    font-family: "mySansSerifFont", sans-serif;
}

```

##### Bulletproof `@font-face` Syntax

There are more declarations to `@font-face` block.

<https://www.paulirish.com/2009/bulletproof-font-face-implementation-syntax/>

```CSS

@font-face {
    font-family: 'myfont';

    src: url('fonts/myfont.woff') format('woff'),
        url('fonts/myfont.woff2') format('woff2'),
        url('fonts/myfont.ttf') format('truetype'),
        url('fonts/myfont.svg') format('svg'),
        url('') format('');

    font-weight: normal;
    font-style: normal;
}

```

* `font-family` - Again, this is to define the name of the font
* `src` - value of the property has two parts.  First part is the url that specifies the location of the file.
  
  * `format` - defines the type of the font file.  The following values can be specified for this function:
    * `"woff2"`
    * `"woff"`
    * `"opentype"`
    * `"truetype"`
    * `"embedded-opentype"`
    * `"svg"`
  
* `font-weight` - specify the font weight for the `font-face` block (bold, normal, 100-900)
* `font-style` - specify whether the font is italic
  
## 4.3. Styling Boxes

### 4.3.1. Box Model Revisited

#### Box Properties Revisited

##### `width` and `height`

Box heights dont observe percentage lengths.  Box height always adopts the height of the box content unlext an absolute height is set.

Borders ignore percentage width settings as well.

Be aware of [margin collapsing](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Box_Model/Mastering_margin_collapsing) where if there are two boxes that touch each other, the distance between them is the largest margin (`margin-bottom` for the box above and `margin-top` for the box below).

##### width and height constraints

[`min-width`](https://developer.mozilla.org/en-US/docs/Web/CSS/min-width) - specify a minimum width for the box

[`max-width`](https://developer.mozilla.org/en-US/docs/Web/CSS/max-width) - specify a max width for the box

[`min-height`](https://developer.mozilla.org/en-US/docs/Web/CSS/min-height) - specify a min height for the box

[`max-height`](https://developer.mozilla.org/en-US/docs/Web/CSS/max-height) - specify a max height for the box

##### `overflow` Property

[`overflow`](https://developer.mozilla.org/en-US/docs/Web/CSS/overflow)

If a box is absolutely sized, then the content may not fit within the size.  The `overflow` property determines how the content overflows the box.  The values are below:

* `auto` - overflowing content is hidden and scroll bars are shown.
* `hidden`- overflowing content is hidden.
* `visible` - overflowing content is shown outside the box.

#### Advanced Box Properties

##### `box-sizing`

[`box-sizing`](https://developer.mozilla.org/en-US/docs/Web/CSS/box-sizing)

Defines how the browser should calculate the total width and height of an element.

Values are:

* `content-box` - default css sizing behavior.  Any border or padding will be added to the content width.
* `border-box` - tells the browser to size the border, padding and content inclusively to the defined width or height.

### 4.3.2. Backgrounds

The background of an element is the area that sits underneath the element's content, paddaing and porder.

#### Background Basics

##### `background-color`

[`background-color`](https://developer.mozilla.org/en-US/docs/Web/CSS/background-color)

Define a solid color for the background.

```CSS
p {
    background-color: blue;
}
```

##### `background-image`

[`background-image`](https://developer.mozilla.org/en-US/docs/Web/CSS/background-image)

Specifies a background image to display in the background of an element.  

```CSS

p {
    background-image: url('https://mydomain.com/someimage.png')
}

```

##### `background-repeat`

[`background-repeat`](https://developer.mozilla.org/en-US/docs/Web/CSS/background-repeat)

Specifies how the background image is repeated.  Most common values are:

* `no-repeat` - image is shown only once
* `repeat-x` - image is repeated horizontally
* `repeat-y` - image is repeated vertically
* `repeat` - image is repeated horizontally and vertically

##### `background-position`

[`background-position`](https://developer.mozilla.org/en-US/docs/Web/CSS/background-position)

Specify a position for the background image.  This property takes two values which specifies the horizontal and vertical coordinates of the image.  Top left corner is the origin.  The value types it can take can be of the following:

* Absolute Values such as pixels - ex: `background-position: 10px 30px;`
* Relative values such as rems - ex `background-position: 20rem 2.5rem;`
* Percentages - ex `background-position: 90% 25%;`
* Keywords such as `left`, `center`, `right`, `top`, `bottom`

The value types can be mixed and matched.  

#### Background Images

##### Gradients

A background image can also take a `linear-gradient()` function to apply a gradient background which takes at least 3 parameters.  

The parameters are

* direction (either an angle, or predefined directions: `to bottom`, `to top`, `to right`, `to left`, `to bottom right`, etc.)
* color stops

```CSS

p {
    background-image: linear-gradient(to bottom, red, white)
}

p .second {
    background-image: linear-gradient(to bottom, yellow, orange 40%, blue);
}

```

##### `background-attachment`

[`background-attachment`](https://developer.mozilla.org/en-US/docs/Web/CSS/background-attachment)

specify how the background moves when the content is scrolled and can have fthe following values:

* `scroll` - background will scroll when the page or content is scrolled.
* `fixed` - background will be in the same position when the content is scrollled
* `local` - fixes the background to the element that it is set on, so when you scroll the element, the background scrolls with it.

##### `background` Shorthand

[`background`](https://developer.mozilla.org/en-US/docs/Web/CSS/background)

The property is a shorthand that sets the following properties in a single declaration: `background-clip`, `background-color`, `background-image`, `background-origin`, `background-position`, `background-repeat`, `background-size`, and `background-attachment`.

##### Multiple Backgrounds

It is possible to attach multiple backgrounds to a single element.  The values are separated by commas

```CSS

p {
    background: url(image.png) no-repeat 99% center,
    url(background-tile.png),
    linear-gradient(to bottom, yellow, #dddd00 50%, orange)
}

```

The first background value appears on top, then the second, etc.  

`background-*` properties can have multiple values, but its better to use the background shorthand property in this case.

##### `background-size`

[`background-size`](https://developer.mozilla.org/en-US/docs/Web/CSS/background-size)

Allows you to alter the size of the background image.  This property takes two size values, one for the horizontal and the other for vertical.

```CSS

p {
    background-image: url(mypng.png);
    background-size: 20px 20px;
}

```

### 4.3.3. Borders

#### 4.3.3.1. Recap

##### Shorthand

[`border`](https://developer.mozilla.org/en-US/docs/Web/CSS/border)

Short hand border property to set the width style and color of the property to all 4 sides of the border.

##### Longhand Options

`border-top`, `border-right`, `border-bottom`, `border-left` - set thickness, color, and style to one side of the border

`border-width`, `border-style`, `border-color` - set respective property for all sides of the border.

`border-[side]-[property]` - (ex: `border-top-width`) set a single property for a single side.

#### 4.3.3.2. Border Radius

[`border-radius`](https://developer.mozilla.org/en-US/docs/Web/CSS/border-radius)

Allows you to set rounded corners on a border.  This can take 1, 2, 3, 4 parameters.

If using one value, then border radius is applied to all four corners

If using two values, the 1st value is for top left and bottom right corners, and the 2nd value is for top right and bottom left corners.

If using 3 values, 1st value is top left, 2nd value is top right and bottom left, and 3rd value is bottom right

If using 4 values, 1st is top left, 2nd top right, 3rd bottom right, 4th is bottom left

##### Elipitical corners

Eliptical corners can be created by specifying two radii  separated by `/`.

#### 4.3.3.3. Border Images

//TODO:

### 4.3.4. Styling Tables

#### `table-layout`

#### `border-collapse`

### 4.3.5. Advanced Box Effects

#### 4.3.5.1. Box Shadows

[`box-shadow`](https://developer.mozilla.org/en-US/docs/Web/CSS/box-shadow)

Allows you to apply a shadow to an element box.  

#### 4.3.5.2. CSS Filters

//TODO:

#### 4.3.5.3. Blend Modes

//TODO:

## 4.4. CSS Layout

### 4.4.1. Default FLow

Elements are laid out according to the element's box model properties.  The `display` property defines how an element is to be laid out in the document.

Things to note about `block` elements

* Element's content is 100% of the width of its parent.
* Element is tall as its content

Thing to note about `inline` elements

* width or height cannot be set on `inline` elements

Block level elements are laid out in the direction in the writing mode of the document.  Each block will appear on a new line.

Inline elements sit on the same line as long as there is space in the parent block level element.  If there is no space, elements will move down to a new line.

Margin collapsing is also applied on two adjacent block elements.

### 4.4.2. Flexbox

Flexbox or the flexible box layout model is a one dimensional layout method for laying out items in rows or columns.  

To apply the flexbox, layout, the parent element that contains the child elements to be laid out using flexbox should have a `display` property value of `flex`.

```HTML
<style>
div .parent {
    display: flex;
}

div .child {
    width: 50px;
    height: 50px;
    background-color: green;
    margin: 5px;
}
</style>
<div class="parent">
    <div class="child"></div>
    <div class="child"></div>
    <div class="child"></div>
    <div class="child"></div>
</div>
```

#### `flex-direction`

[`flex-direction`](https://developer.mozilla.org/en-US/docs/Web/CSS/flex-direction)

This property defines the direction of how the items inside the flexbox are to be laid out and can have the following values:

* row
* column
* row-reverse
* column-reverse

#### `flex-wrap`

Defines how items inside of the flex box are to be wrapped.

This property can have the following values:

* nowrap
* wrap
* wrap-reverse

#### `flex-flow`

[`flex-flow`](https://developer.mozilla.org/en-US/docs/Web/CSS/flex-flow)

`flex-flow` is a short hand property for `flex-direction` and `flex-wrap`.

Example:

`flex-flow: row wrap;`

#### `flex`

[`flex`](https://developer.mozilla.org/en-US/docs/Web/CSS/flex)

`flex` is a short hand property for `flex-grow`, `flex-shrink`, and `flex-basis`.

it is to be used in this manner:

`flex <flex-grow value> <flex-shrink value> <flex-basis value>`

#### Longhand Properties Related to `flex`

##### `flex-grow`

[`flex-grow`](https://developer.mozilla.org/en-US/docs/Web/CSS/flex-grow)

Sets how much available space in the flex container that should be assigned to that item.

example:

`flex-grow: 1;`

It is really more of a ratio to define how much space an item can take up inside the flex container.  It is a unitless value.

##### `flex-shrink`

[`flex-shrink`](https://developer.mozilla.org/en-US/docs/Web/CSS/flex-shrink)

sets the flex shrink factor of an item.  Again this is similar to `flex-grow` in that it is ratio, but specifically deals with shrinking.

##### `flex-basis`

[`flex-basis`](https://developer.mozilla.org/en-US/docs/Web/CSS/flex-basis)

property which sets the initial main size of the flex item.

it have two types of values:

`<width>` - an absolute value, a percentage, or the keyword `auto`.  Must be positive.  `auto` indicates to look at the items `width` and `height` property.

`content` - automatic sizing based on the item's content.

#### Horizontal and Vertical Alignment

##### `align-items`

[`align-items`](https://developer.mozilla.org/en-US/docs/Web/CSS/align-items)

This property controls where the item sits on the cross axis.  

It can have the following values:

* `stretch` (default) - item stretches across cross axis.
* `flex-start` - item starts starting edge of the cross axis
* `flex-end` - item starts at the end of the cross axis.
* `center` - centers the item along the cross axis.

See also [`align-self`](https://developer.mozilla.org/en-US/docs/Web/CSS/align-self).  `align-self` allows to override the `align-items` at the item level.

##### `justify-content`

[`justify-content`](https://developer.mozilla.org/en-US/docs/Web/CSS/justify-content)

Controls how items sit on the main axis.

It can have the following values:

* `flex-start` (default) - pack flex items at the start.
* `flex-end` - pack items from the end
* `center` - pack items around the center
* `space-around` - distribute items evenly and items have half-size space on either end.
* `space-between` - distributes items evenly and the first item is flush with the start and the last is flush with the end.
* `space-evenly` - distributes items evenly in the container.  `auto` sized items are stretched to fit.

#### Ordering Flex Items

[`order`](https://developer.mozilla.org/en-US/docs/Web/CSS/order)

example:

`order: 2;`

Order defines how items will be ordered.  

* all flex items by default will have `order` of 0
* flex items will appear first if they have a lower value.
* flex items with the same `order` value will appear in source order.
* A negative value can be set to make items appear earlier.

### 4.4.3. Grid Layout

CSS Grid layout is a two dimensional layout system for the web.

#### 4.4.3.1. Grid Layout Basics

#### 4.4.3.2. Creating a Grid

The container element that hold the elements to be laid out in a grid needs to have the following css property:

```CSS

.container {
    display: grid;
}

```

##### `grid-template-columns`

##### `grid-template-rows`

#### 4.4.3.3. Grid Lines

#### 4.4.3.4. Positioning with `grid-template-areas`

### 4.4.4. Floats

Floats allow text wrapping around an image or some other content.

#### `float` Property

[`float`](https://developer.mozilla.org/en-US/docs/Web/CSS/float)

`float` can have the following values:

* `left` - element must float on the left side of the containing block.
* `right` - element must float on the right side of the containing block.
* `none` - element does not float.

A floated element is taken out of the normal flow of the element.  The boxes of the following items actually is positioned behind the floated item.

#### `clear` Property

[`clear`](https://developer.mozilla.org/en-US/docs/Web/CSS/clear)

Property that specifies on which side of an element floating elements are not allowed to float.

`clear` is applied to non-floating blocks and can have the following values:

* `none` - the element is not moved down to clear past floating elements.
* `left` - element is moved down to clear past left floats.
* `right` - element is moved down to clear past right floats.
* `both` - element is moved down to clear past both right and left floats.

#### Clearing Boxes Wrapped Around a Float

##### clearfix hack

```CSS
.wrapper {
    content: "";
    clear:both;
    display:block;
}
```

##### Using `overflow`

Set the `overflow` property to `auto` in the wrapping container.

##### `display:flow-root`

The modern way of solving this issue is to add `display: flow-root;` to the wrapper.

### 4.4.5. Positioning

Positioning allows elements to be taken out of the normal document flow as well as make them behave differently.

#### `position` Property

[`position`](https://developer.mozilla.org/en-US/docs/Web/CSS/position)

The `position` property determines how an element is placed within an html document.

it can have the following values:

* `static`
* `relative`
* `absolute`
* `fixed`
* `sticky`

#### Static positioning

`static` positioning is the default positioning every element gets according to the normal document layout flow.

#### `top`, `left`, `bottom`, `right`

depending on the type of positioning, `top`, `left`, `bottom`, and `right` can behave differently.  With respect to `static` positioning, setting any one of these properties will not have an effect.

#### Relative Positioning

The element is position according to the normal flow of the document, then offset relative to its static position.

* `top` - specifies the distance the element's top edge is moved below its normal position
* `left` - specifies how far right the left edge is moved from its normal position.
* `bottom` - specifies how far above the bottom edge is moved from its normal position.
* `right` - specifies how far left the right edge is moved from its normal position.

#### Absolute positioning

An absolutely positioned element no longer exists in the normal document's layout flow.  The element sits on its own layer.  The element is positioned, using `top`, `left`, `bottom`, `right` within the containing block.

* `top` - specifies the distance between the element's top edge and the edge of its containing block.
* `left` - specifies the distance between the element's left edge and the left edge of its containing block.
* `bottom` - specifies the distance between the element's bottom edge and the bottom edge of its containing block.
* `right` - specifies the distance between the element's right edge and the right edge of its containing block.

#### Fixed Positioning

Fixed positioning is similar to absolute positioning, except the element is placed relative to the browser viewport.

* `top` - specifies the distance between the element's top edge and the edge of the browser viewport.
* `left` - specifies the distance between the element's left edge and the left edge of the browser viewport.
* `bottom` - specifies the distance between the element's bottom edge and the bottom edge of the browser viewport.
* `right` - specifies the distance between the element's right edge and the right edge of the browser viewport.

#### `sticky` Positioning

a stickily positioned element is treated as relatively positioned until it crosses a certain threshold which after the threshold is crossed, is then treated as a fixed element.

`top`, `left`, `bottom`, `right` behaves like the position is relative when the element is inside the viewport, and fixed when it is outside fo the viewport

#### Positioning Contexts

TODO:

#### `z-index` Property

[`z-index`](https://developer.mozilla.org/en-US/docs/Web/CSS/z-index)

property that sets the z-order of an element.  In other words, is this going to be the top most element on the page in terms of stacking.

it can have the following values

* `auto` - inherits from the parent
* `<integer>` - Higher the number, the higher the stacking context.

### 4.4.6. Multiple Column Layout

#### Defining Columns

##### `column-count`

[`column-count`](https://developer.mozilla.org/en-US/docs/Web/CSS/column-count)

Controls the number of columns for an element's content.

##### `column-width`

[`column-width`](https://developer.mozilla.org/en-US/docs/Web/CSS/column-width)

Specifies the ideal column width in a multi column layout.

The container will have as many columns as can fit without any of them having a width less than the column-width value.  THe actual column width may differ from the specified value.  It can be wider to fill available space, or narrower when there is not enough space.

#### Styling Columns

##### `column-gap`

[`column-gap`](https://developer.mozilla.org/en-US/docs/Web/CSS/column-gap)

property that specifies the amount of space in between the columns.

it can have the values:

* `normal` - default spacing which is specified as `1em`
* `<length>` - size of the gap as a specified length
* `<percentage>` - size of gap specified as a percentage.

##### `column-rule` and `column-rule-*`

Property that styles the line between columns.

[`column-rule`](https://developer.mozilla.org/en-US/docs/Web/CSS/column-rule)

short hand property for `column-rule-color`, `column-rule-style` and `column-rule-width`

* [`column-rule-color`](https://developer.mozilla.org/en-US/docs/Web/CSS/column-rule-color) - controls the color of the column line
* [`column-rule-style`](https://developer.mozilla.org/en-US/docs/Web/CSS/column-rule-style) - controls the style of the line drawn, eg solid, dotted, etc.
* [`column-rule-width`](https://developer.mozilla.org/en-US/docs/Web/CSS/column-rule-width) - thickness of the line drawn

#### Columns and Fragmentation

It may be necessary to control how the content breaks when using columns.  This can lead to a poor reading experience.

If for instance, you have content that is a block content such a styled content box, you dont want that box to spill over to the next column.

In this case, the following property, `break-inside` will help

[`break-inside`](https://developer.mozilla.org/en-US/docs/Web/CSS/break-inside)

defines how breaks should behave inside a box.

Example:

```CSS

.card {
    break-inside: avoid;
    page-break-inside: avoid;
}

```

For more detail, see [CSS Fragmentation](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Fragmentation)

## 4.5. CSS Exclusions (Draft Spec)

TODO:  This is a microsoft browser specific concept.  I am leaving this out for now.

### 4.5.1. Defining Exclusions

### 4.5.2. Declaring Exclusions

## 4.6. Regions, Grouping and Nesting (Draft Spec)

TODO:  This is a microsoft browser specific concept.  I am leaving this out for now.

## 4.7. Transitions & Animations

### 4.7.1. CSS Transitions

#### 4.7.1.1. Fundamentals

A transition occurs when one element changes from one state to another.  It is a type of animation.  However, not all animations are transitions as we will see.

#### 4.7.1.2. Properties that can be Transitioned

The following url provides properties that can either be animated or transitioned:

<https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_animated_properties>

#### 4.7.1.3. Defining Transitions

##### Transition Longhand Properties

[`transition-property`](https://developer.mozilla.org/en-US/docs/Web/CSS/transition-property) - the property or properties to which the transistion effect should be applied.

[`transition-duration`](https://developer.mozilla.org/en-US/docs/Web/CSS/transition-duration) - the duration of the transition.  The time or duration specified either in seconds (`s`) or milliseconds (`ms`).

[`transition-timing-function`](https://developer.mozilla.org/en-US/docs/Web/CSS/transition-timing-function) - this is a property how the intermediate values are calculated between the start and the end of a transition.

[`transition-delay`](https://developer.mozilla.org/en-US/docs/Web/CSS/transition-delay) - how long to wait befor starting a transition.  This is defined as a time value in either seconds or milliseconds.

##### `transition` Shorthand Property

[`transition`](https://developer.mozilla.org/en-US/docs/Web/CSS/transition)

This is a shorthand property for the above longhand properties.

```CSS
div {
    transition: <property> <duration> <timing-function> <delay>;
}

```

##### Transition Example

<https://codepen.io/rjannati/pen/yGMyPO>

### 4.7.2. CSS Animations

There are three advantages to use CSS animations over JavaScript driven animations

1. They are simpler to use for simple animations.
2. For the most part the animations run well
3. The browser controls the animation

#### 4.7.2.1. Testing for CSS Animation

Code to check for CSS Animation support
ref: <https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Animations/Detecting_CSS_animation_support>

```JavaScript
var animation = false,
    animationstring = 'animation',
    keyframeprefix = '',
    domPrefixes = 'Webkit Moz O ms Khtml'.split(' '),
    pfx  = '',
    elem = document.createElement('div');

if( elem.style.animationName !== undefined ) { animation = true; }

if( animation === false ) {
  for( var i = 0; i < domPrefixes.length; i++ ) {
    if( elem.style[ domPrefixes[i] + 'AnimationName' ] !== undefined ) {
      pfx = domPrefixes[ i ];
      animationstring = pfx + 'Animation';
      keyframeprefix = '-' + pfx.toLowerCase() + '-';
      animation = true;
      break;
    }
  }
}
```

#### 4.7.2.2. Using CSS Animations

Animations consist of two components.  

1. A CSS style describing the CSS animation
2. A set of keyframes which describes how the element in question is to be animated.

The `animation` property does not configure how the animation appears.  This is done using `@keyframes` at-rule.

##### 4.7.2.2.1. `animation` and its Longhand Properties

[`animation`](https://developer.mozilla.org/en-US/docs/Web/CSS/animation)

###### `animation-name`

[animation-name](https://developer.mozilla.org/en-US/docs/Web/CSS/animation-name)

Sets one or more animations to apply to an element.

Each name is a `@keyframes` at-rule.

Example

`animation-name: slidein, bounce;`

###### `animation-timing-function`

[`animation-timing-function`](https://developer.mozilla.org/en-US/docs/Web/CSS/animation-timing-function)

Configures how the animation progresses from one state to another.  This property is set by defining a timing function.

###### `animation-delay`

[`animation-delay`](https://developer.mozilla.org/en-US/docs/Web/CSS/animation-delay)

Configure the delay time between the time the animation is loaded and when it starts.

Example:

`animation-delay: 5s;`

###### `animation-iteration-count`

[`animation-iteration-count`](https://developer.mozilla.org/en-US/docs/Web/CSS/animation-iteration-count)

Configures the number of times the animation should repeat.  This property is set by a single number or the value `infinite`.

###### `animation-direction`

[`animation-direction`](https://developer.mozilla.org/en-US/docs/Web/CSS/animation-direction)

Property that sets whether an animation should play forwards, backwards, alternating, etc.

Example:

`animation-direction: [normal | reverse | alternate | alternate-reverse]`

###### `animation-fill-mode`

[`animation-fill-mode`](https://developer.mozilla.org/en-US/docs/Web/CSS/animation-fill-mode)

sets how the CSS animation applies styles to its target before and after its execution.

###### `animation-play-state`

[`animation-play-state`](https://developer.mozilla.org/en-US/docs/Web/CSS/animation-play-state)

Sets whether an animation is running or paused.

Example:

`animation-play-state: [ paused | running ];`

##### 4.7.2.2.2. `@keyframes`

The `@keyframes` at-rule defines a set of steps within an animation.  

Essentially @keyframes is a collection of selectors that contain css rules defining the properties of the element at each point within the animation.

The `from` selector is the rule defining the properties of the element at the start of the animation.
The `to` selector is the rule defining the properties of the element at the end of the animation.

```CSS

@keyframes slidein {  /* slidein is the animation-name */
    from {                /* starting keyframe equivalent to 0% */
        margin-left: 100%;
        width: 300%;
    }
    to {                  /* ending keyframe equivalent to 100% */
        margin-left: 0%;
        width: 100%;
    }
}

```

Alternatively, a keyframe selector can be named as a percentage value between `0%` and `100%`

```CSS

@keyframes myanimation {
    0% {
        top: 0%;
        background-color: red;
    }
    25% {
        top: 25%;
    }
    50% {
        top: 50%;
        background-color: green;
    }
    75% {
        top: 75%;
    }
    100% {
        top: 100%;
        background-color: blue;
    }
}
```

##### 4.7.2.2.3. Animation Example

TODO:

## 4.8. Media Queries

Media queries are used when the site needs to be modified depending on the device type or specific characteristics of the device such as screen resolution or browser viewport width.

<https://developer.mozilla.org/en-US/docs/Web/CSS/Media_Queries/Using_media_queries>

### 4.8.1 Syntax

#### Media Types

* `all` - suitable for all devices
* `print` - intended for paged material and documents viewd on a screen in print preview mode.
* `screen` - intended for visible screens
* `speech` - intended for speech synthesizers

#### Media Features

Media features describe specific characteristics of the user agent, output device or environment.

Here is a subset of media features:

* `width` - width of viewport
* `height` - height of viewport
* `aspect-ratio` - width to height aspect ratio of viewport
* `orientation` - orientation of viewport
* `resolution` - pixel density of output device

#### Logical Operators

`and` - and operator is used to combine multiple media features together into a single media query.

`not` - negation operator

`only` - apply a style only if an entire query matches

`,` (comma) - used to combine multiple media queries into a single rule.

### 4.8.2. Targeting Media Types

Example:

```CSS
@media screen {
    /* rules go here */
}
```

### 4.8.3. Targeting Media Features

Example:

```CSS
@media (max-width: 800px) {
    /* rules go here */
}
```

### 4.8.4. Creating Complex Media Queries

Example

```CSS

@media (min-width: 480px) and (max-width: 600px) {
    /* rules go here */
}

```