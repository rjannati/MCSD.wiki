# 3 Access and Secure Data

## 3.1 Validate user input by using HTML5 Elements

### 3.1.1. Choose the Appropriate Controls Based on Requirements

#### `<input>` and its Types

The `<input>` is primarily used to collect user input and has several variants which can be specified using the type attribute.

##### Single Line Text Fields

| Type       | Description                                                            |
| ---------- | ---------------------------------------------------------------------- |
| `email`    | Allows for inputting an email address.                                 |
| `password` | Hides the inputted text within the text field.                         |
| `search`   | Input to enter search strings.  Line breaks are automatically removed. |
| `tel`      | Allows for the input of a phone number.                                |
| `text`     | Allows for the input of plain ol' text.                                |
| `url`      | Allows for entering a url.                                             |

##### Inputs for Time

| Type             | Description                                                                                         |
| ---------------- | --------------------------------------------------------------------------------------------------- |
| `date`           | A control for entering a date (with no time component)                                              |
| `datetime-local` | Control to enter a date an a time with no time zone.                                                |
| `month`          | A control for entering just the month and the year.                                                 |
| `time`           | A control for entering a time with no time zone                                                     |
| `week`           | A control for entering a date consisting of a week year number and a week number with no time zone. |

##### Numerical Inputs

| Type     | Description                                                                  |
| -------- | ---------------------------------------------------------------------------- |
| `number` | allows for the input of a number.                                            |
| `range`  | Allows the input of a number whose exact value is not important to the user. |

##### Interactive Inputs (buttons, checkboxes, etc)

| Type       | Description                                                                                    |
| ---------- | ---------------------------------------------------------------------------------------------- |
| `button`   | a clickable button with no default behavior                                                    |
| `checkbox` | a checkbox which allows a single value to be selected or deselected                            |
| `radio`    | a control which allows a single value to be selected out of multiple options                   |
| `reset`    | button which resets a form to the default values                                               |
| `submit`   | A button that submits a form                                                                   |
| `image`    | A graphical submit button where the `src` attribute is used to define the image of the button. |

##### Other Inputs

| Type     | Description                                                                                                     |
| -------- | --------------------------------------------------------------------------------------------------------------- |
| `color`  | This essentially creates a color picker.                                                                        |
| `file`   | allows the user to select a file to upload to the server.                                                       |
| `hidden` | a input that is not displayed and not directly editable, but the value of the input is submitted to the server. |

#### `<textarea>`

<https://developer.mozilla.org/en-US/docs/Web/HTML/Element/textarea>

The `<textarea>` element allows is an editable multi-line text control which has the following attributes:

* `rows` - number of text lines for the control.
* `cols` - specify the width in number of characters
* `maxlength` - maximum number of characters that can be entered by the user.
* `wrap` - how the control wraps text and has the possible values
  * `'hard'` - The browser automatically inserts line breaks so that each line is not bigger than the width of the control; the cols attribute must be defined in order for this to take effect.
  * `'soft' (default)` - browser ensures all line breaks in the value of a CR+LF pair.
  * `'off'` - non standard value

#### `<select>`

Allows a user to select from a list of options.  There are two flavors of the select control.

```HTML
<label for='city'>
Select city:
<select id="city-select" name="city-select">
    <option value="NYC">New York</option>
    <option value="LAX">Los Angeles</option>
    <option value="CHI">Chicago</option>
</select>
</label>
```

##### Select Single Value from Options

This is the default behavior of the control.   This will display a drop down control where a user will be allowed to select a single value from a list of options.

##### Select Multiple Values from Options

If the `multiple` attribute is defined in the `<select>` element, then the user is permitted to select multiple values from the control.  Some browsers will render this as a list control versus a drop down.

#### `<button>`

`<button>` is an element that renders a clickable button that allows for better styling than `<input type='button'>`.  The content data of the `<button>` control can be HTML and be richer in terms of presentation.

The button's type can be set to either `submit`, `reset`, or `button` and behaves similarly to the corresponding input types.

### 3.1.2. Implement HTML Input Types and Content Attributes to Collect User Input

#### Global Attributes

Global attributes are attributes that are common to all HTML elements.

The complete list can be found at: <https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes>

#### Input Attributes

The following attributes are common to all input attributes:

| Attribute      | Description                                                                                                 |
| -------------- | ----------------------------------------------------------------------------------------------------------- |
| `autocomplete` | indicates whether autocomplete functionality should be allowed on the control.                              |
| `autofocus`    | the control automatically gains focus when the page is presented.                                           |
| `disabled`     | disables the control so no input or activity is allowed.                                                    |
| `form`         | associates the control with the `id` of the a `form` element                                                |
| `name`         | the name of the input; also the name is associated with the value when the form is submitted to the server. |
| `required`     | indicates that an input value is required when the form is validated.                                       |
| `tabindex`     | defines the order in which a control receives focus.  This is a number and the tab order is sequential      |
| `type`         | defines the type of the control as defined earlier.                                                         |
| `value`        | if defined, `value` would be the default value of the control.  This can be manipulated via JavaScript      |
| `pattern`      | A regular expression used to validate the input                                                             |

A complete list can be found at the following url: <https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input#Attributes_common_to_all_input_types>

## 3.2 Validate user input by using JavaScript

### 3.2.1. Evaluate a Regular Expression to Validate the Input Format

### 3.2.2. Validate for the Right Kind of Data Type by Using Built-In Functions

### 3.2.3. Prevent Code Injection

## 3.3 Consume Data

### 3.3.1. Consume JSON and XML Data

### 3.3.2. Retrieve Data by Using Web Services

### 3.3.3. Load Data or Get Data From Other Sources By Using XMLHTTPRequest

## 3.4 Serialize, Deserialize, and Transmit Data

### 3.4.1. Handle Binary Data

### 3.4.2. Handle Text Data Such as JSON and XML

### 3.4.3. Implement the JQuery Serialize Method

### 3.4.4. Handle Web Forms With Form.Submit

### 3.4.5. Parse Data

### 3.4.6. Send Data by Using XMLHTTPRequest

### 3.4.7. Sanitize Input By Using URI/form Encoding