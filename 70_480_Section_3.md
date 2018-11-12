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

A regular expression defines a pattern to match text within a string.

#### Creating a Regular Expression

A regular expression in JavaScript can be created in two ways:

1. Literal - this should be used when the regular expression is constant.
2. Creating a [`RegExp`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp) object

```JavaScript

//creating a regular expression that matches 'abc'

var regex1 = /abc/; //literal version

var regex2 = new RegExp('abc');

```

#### Regular Exprssion Pattern Syntax

<https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_Expressions#Writing_a_regular_expression_pattern>

A pattern is composed of either literal or special characters/symbols to match or test text.

An example of a literal character is the actual character itself.  

Here are some special characters/symbols:

| Symbol   | Description                                                                                                                                                                   |
| -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `^`      | Indicates the beginning of a string                                                                                                                                           |
| `$`      | Indicates the end of a string                                                                                                                                                 |
| `.`      | Matches any character                                                                                                                                                         |
| `\`      | Escape character indicator.  `$` matches the end of a string where as `\$` matches the dollar sign character.                                                                 |
| `*`      | Matches the preceding character zero or more times.                                                                                                                           |
| `+`      | Matches the preceding character or expression one or more times.                                                                                                              |
| `?`      | Matches the preceding expression zero or one times.                                                                                                                           |
| `[]`     | The contents inside the brackets matches a character set.  So `[A-Z]` matches all uppercase letters from A to Z.  Likewise `[a-z]` matches all lowercase letters from a to z. |
| `[^]`    | Negation of character set.                                                                                                                                                    |
| `{n}`    | Matches exactly `n` occurrences of the preceeding expression.                                                                                                                 |
| `{n,}`   | Matches at least `n` occurrences of the preceeding expression.                                                                                                                |
| `{n, m}` | Matches at least `n` occurrences and not more than `m` occurrences of the preceeding expression.                                                                              |
| `\d`     | Matches a digit                                                                                                                                                               |
| `\s`     | Matches whitespace characters                                                                                                                                                 |
| `\w`     | Matches any alpha numeric character including the underscore                                                                                                                  |

So for example, to match a US zip code a regex can be constructed as such `var zipCodeRegex = /\d{5}/;`.

#### Methods That Use Regular Expressions

| Method                                                                                                                                  | Description                                                                            |
| --------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| [`RegExp.exec(str: string)`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp/exec)              | Returns an array of matches against `str` against the regular expression.              |
| [`RegExp.test(str: string)`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp/test)              | Returns true or false if the string matches against the regular expression.            |
| [`String.match(regex: RegExp)`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/match)          | Returns an array of the matched string.  Returns null if no matches were found.        |
| [`String.search(regex: RegExp)`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/search)        | Returns the index of the first match given the regular expression.                     |
| [`String.replace(regex, replacement)`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/replace) | returns a string with the replacement where the regular expression was matched.        |
| [`String.split(regex| string)`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/split)          | Returns an array of the split string split where a regular expression match was found. |

### 3.2.2. Validate for the Right Kind of Data Type by Using Built-In Functions

`isFinite(expression)` - check if Expression is a number
`isNaN(expression)` - check if Expression is not a number

### 3.2.3. Prevent Code Injection

1. Prevent user input to inject JavaScript to be entered.
2. Prevent the use of the `eval()` function and not allow it to be called.
3. HTML Encode input if needed.
4. If using `<iframe>`, utilize the sandbox attribute to restrict what the iframe can do.  It can be a possible attack vector.

Possible `<iframe> sandbox` Attribute Values

A combination of these string tokens can be used in the sandbox attribute to specify the security restrictions on the `<iframe>`

| Attribute                | Description                                                              |
| ------------------------ | ------------------------------------------------------------------------ |
| `allow-forms`            | Allows the iframe to submit forms.                                       |
| `allow-modals`           | Allows the iframe to open modal windows.                                 |
| `allow-orientation-lock` | Allows the iframe to disable the ability to lock the screen orientation  |
| `allow-popups`           | Allow popups from the iframe                                             |
| `allow-same-origin`      | Allows the content in the iframe to be treated as the same origin.       |
| `allow-scripts`          | Allows the iframe to run scripts.  If not defined, scripts will not run. |
| `allow-top-navigation`   | The frame can load content from the containing document.                 |

## 3.3 Consume Data

### 3.3.1. Load Data or Get Data From Other Sources By Using `XMLHttpRequest`

The [`XMLHttpRequest`](https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest) object allows for making asynchronous HTTP requests from javascript without refreshing the browser.  This a core part of AJAX (Asynchronous JavaScript And XML).

#### Basics of Using `XMLHttpRequest`

1. Create the `XMLHttpRequest` object
2. Set the `XMLHttpRequest.onreadystatechange` property.
3. Call `XMLHttpRequest.open()` to initialize the request.
4. Call `XMLHttpReqeust.send()` to send the request.

```JavaScript

    function myReadyStateChange() {
        if (xhRequest.readyState === 4 && xhRequest.status === 200) {
            var ajaxOutput = document.getElementById("ajax-output");
            ajaxOutput.innerText = xhRequest.responseText;
        }
    }

    var xhRequest = new XMLHttpRequest();
    xhRequest.onreadystatechange = myReadyStateChange;
    xhRequest.open("GET", "https://api.icndb.com/jokes/random");
    xhRequest.send();

```

#### `XMLHttpRequest` Properties

| Property                                                                                                                  | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| ------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [`XMLHttpRequest.onreadystatechange`](https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest/onreadystatechange) | event handler that is called whenever `readystate` changes.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| [`XMLHttpRequest.readystate`](https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest/readyState)                 | indicates the status of the request and can be of the following numerical values:<br/><ul><li>UNSENT (0) - `open()` not called</li><li>OPENED (1) - `open()` has been called</li><li>HEADERS_RECEIVED (2) - `send()` has been called and headers and status are available.</li><li>LOADING (3) - Downloading the response</li><li>DONE (4) - Completed operation</li></ul>                                                                                                                                                                                         |
| [`XMLHttpRequest.response`](https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest/response)                     | returns the response body content.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| [`XMLHttpRequest.responseText`](https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest/responseText)             | returns the text received from the server                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| [`XMLHttpRequest.responseXML`](https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest/responseXML)               | if the response is XML or HTML, then a `Document` object will be returned that can be parsed                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| [`XMLHttpRequest.responseType`](https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest/responseType)             | the enumerated string value of the type of response received from the server.  The values can be of the following:<br/><ul><li><code>""</code> (empty string) - same as `text`</li><li><code>"arraybuffer"</code> - JavaScript array buffer containing binary data</li><li><code>"blob"</code> - binary data containing `Blob` data</li><li><code>"document"</code> - response is either HTML or XML</li><li><code>"json"</code> - response is a javascript object created by parsing the received json.</li><li><code>"text"</code> - plain text string.</li><ul> |
| [`XMLHttpRequest.status`](https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest/status)                         | returns the HTTP status code (200: OK, 401: Unauthorized, 500: Server error, etc.)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| [`XMLHttpRequest.timeout`](https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest/timeout)                       | get or set the timeout in milliseconds                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |

#### `XMLHttpRequest` Methods

| Method                                                                                                                                                                  | Description                                                                                                                         |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| [`XMLHttpRequest.abort()`](https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest/abort)                                                                       | Aborts the request and the the `status` is set to zero.                                                                             |
| [`XMLHttpRequest.getAllResponseHeaders()`](https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest/getAllResponseHeaders)                                       | returns all response headers received separated by a new line as a string.                                                          |
| [`XMLHttpRequest.getResponseHeader(headerName: string)`](https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest/getResponseHeader)                             | returns the value of the response header name parameter                                                                             |
| [`XMLHttpRequest.open(method:string, url:string[, async:boolean, user:string, password:string])`](https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest/open) | Initiates the request object.                                                                                                       |
| [`XMLHttpRequest.overrideMimeType(mimeType:string)`](https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest/overrideMimeType)                                  | overrides a mime type returned by the server.  Must be called before calling `send()`.                                              |
| [`XMLHttpRequest.send(body: string)`](https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest/send)                                                             | Sends the request to the server.  Body is the content to be set to the server.  You can set the body when doing a `POST` operation. |
| [`XMLHttpRequest.setRequestHeader(headerName, value)`](https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest/setRequestHeader)                                | Sets a request header when making a request.  This should be called before calling `send()`.                                        |

### 3.3.2. Consume JSON and XML Data

JSON and XML are the two ways to consume data using Web or REST services.

### 3.3.3. Retrieve Data by Using Web Services

If you have control over your web services, then you can control the response.  If you don't, such as in the case of using a 3rd party api, then you need to conform to the responses sent by that 3rd party api.

## 3.4 Serialize, Deserialize, and Transmit Data

### 3.4.1. Handle Binary Data

#### `ArrayBuffer`

//TODO:

#### `Blob`

//TODO:

### 3.4.2. Handle Text Data Such as JSON and XML

#### JSON

To parse a json string, `JSON.parse(string)` will return a JavaScript object of the json string.

To serialize a JavaScript object to a json string, call `JSON.stringify(myObject)`.

#### XML

##### Parsing XML

To parse XML, this can be done in the following ways:

1. If making an `XMLHttpRequest` and the expected response is XML, the `XMLHttpRequest.responseXML` returns a `Document` object where the nodes can be traversed.
2. [`DOMParser`](https://developer.mozilla.org/en-US/docs/Web/API/DOMParser) can be used to parse an xml string manually.

```JavaScript

var parser = new DOMParser();

var xmlDoc = parser.parseFromString(stringXml, "application/xml");

```

##### Serializing XML

There are also two ways to serialize XML.

###### `XMLSerializer`

The [`XMLSerializer`](https://developer.mozilla.org/en-US/docs/Web/API/XMLSerializer) can be utilized to serialize a document object to a string.

An xml document can be created by creating a [DOM tree](https://developer.mozilla.org/en-US/docs/Web/API/Document_object_model/How_to_create_a_DOM_tree).

Once a DOM tree is created, The xml serializer can be invoked in the following manner:

```JavaScript

var serializer = new XMLSerializer();
var xmlAsString = serializer.serializeToString(document);

```

###### `innerHTML` and `outerHTML` properties

Alternatively, the serialized xml can be obtained by getting the `innerHTML` and `outerHTML` properties on the document or element.

* `innerHTML` - returns just the serialized descendants of the node
* `outerHTML` - returns the serialized node/element/document and its descendants.

See also:
[Creating an XML Document](https://stackoverflow.com/questions/14340894/create-xml-in-javascript)

### 3.4.3. Implement the JQuery Serialize Method

[`jQuery.serialize`](https://api.jquery.com/serialize/) - this method encodes a form or form control and url encodes the values entered.

There are several caveats to using this:

1. Each form control should have a name property.
2. Values from checkboxes and radio buttons will only be serialized if checked.

Example:

```HTML
    <!-- Assume JQuery has been loaded -->

    <form id="my-form">
        <label>
        First Name:
        <input name="firstName" type="text">
        </label>
        <label>
        Last Name:
        <input name="lastName" type="text">
        </label>
        <input type="submit">
    </form>
    <script type="text/javascript">
        //Assume value of firstName input is "Bruce" and lastName input is "Wayne"

        $('#my-form').submit(function() {
            console.log($(this).serialize()); // will output "firstName=Bruce&lastName=Wayne"
        })
    </script>
```

### 3.4.4. Handle Web Forms With Form.Submit

The [`HTMLFormElement.submit`](https://developer.mozilla.org/en-US/docs/Web/Events/submit) event can be handled so that an AJAX call can be made using `XMLHTTPRequest` or `jQuery.ajax()` to send the form data to the server so that the page will not reload on submission.

### 3.4.5. Parse Data

This has already been covered.

### 3.4.6. Send Data by Using XMLHttpRequest

This has already been covered.

### 3.4.7. Sanitize Input By Using URI/form Encoding

* `encodeURI(string)` - URL encodes a string but does not encode certain characters that are reserved to formulate a URL.
* `encodeURIComponent(string)`- URL encodes a string and also encodes the reserved characters.

For reference, the reserved url characters are the following:

`A-Z a-z 0-9 ; , / ? : @ & = + $ - _ . ! ~ * ' ( ) #`