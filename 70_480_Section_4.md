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

A pseudo-class is a keyword added to a selector that specifies the state of an element.



#### Pseudo Elements

#### Combinators

#### Multiple Selectors

### 4.1.3. CSS Values and Units

### 4.1.4. Cascade and Inheritance

### 4.1.5. Box Model

## 4.2. Styling Text

## 4.3. Styling Boxes

## 4.4. Adaptive UI

## 4.5. Animations