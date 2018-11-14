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

CSS has functions that can operate as values. `rgb()` and `hsl()` are examples of them. [List of CSS functions](https://www.w3schools.com/cssref/css_functions.asp).

### 4.1.4. Cascade and Inheritance

### 4.1.5. Box Model

## 4.2. Styling Text

## 4.3. Styling Boxes

## 4.4. Adaptive UI

## 4.5. Animations