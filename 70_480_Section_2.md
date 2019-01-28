# 2. Implement Program Flow

## 2.1. Implement Program Flow

### 2.1.1. Iterate Across Collections and Array Items

#### 2.1.1.1 Operations over arrays

##### Create an Array

```JavaScript
var items = [];
var items = [1, 2, 3];
var items = new Array();
```

##### Access an Array Item

```JavaScript
var first = items[0];
var last = items[items.length - 1];
```

##### Loop Over Array with `forEach`

[`Array.forEach(item, index, array)`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/forEach)
function to execute over each item in an array.

```JavaScript
var fruits = ['Apple', 'Orange', 'Banana', 'Kiwi', 'Pear'];

fruits.forEach(function(item, index, array) {
    console.log(item); //will log the current items in fruits.
})
```

##### Add to the End of Array

[`Array.push(item[,item1, item2, itemN...])`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/push) - Adds an item to the end of array.

##### Remove From the End of Array

[`Array.pop()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/pop) - Removes the last element in the array and returns that item.

##### Add to the Front of the Array

[`Array.unshift(item[,item1, item2, itemN, ...])`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/unshift) - Adds one of more items to the front of the array and returns the new length of the array.

##### Remove from the Front of the Array

[`Array.shift()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/shift) - Removes the first element in the array and returns that item.

##### Get the Index of Item in an Array

[Array.indexOf(searchElement[, fromIndex])](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/indexOf) - returns the index of the first item that matches the searchElement.  Returns -1 if not found.

##### Remove Item by Index Position

[Array.splice(startIndex, [deleteCount[,item1, item2, ...]])](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/splice) - `splice` does more than just remove.  Elements can also be added to the array at the `startIndex`.

##### Copying an Array

Copying an array can be achieved by calling `splice()` on the array.

```JavaScript
var copy = arrayToCopy.splice();
```

##### Joining Two Arrays

[`Array.concat(value1, [value2, ...])`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/concat) - returns a new array of the joined arrays or elements.

```JavaScript
var fruitsAndVegetables = fruits.concat(vegetables);
```

##### Find the last index of a given item

[`Array.lastIndexOf(searchElement)`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/lastIndexOf) - returns the last index of the searchElement

##### Reverse items in an array

[`Array.reverse()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/Reduce)

##### Sort array

[`Array.sort([compareFunction])`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/sort) - An optional compare function can be provided that would define the sort order.

##### Test if all elements pass a condition

[`Array.every(predicateFunction)`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/every) - returns true if all the elements in the array pass the test.

##### Test if one or more elements pass a condition

[`Array.some(predicateFunction)`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/some)

##### Filter items

##### `Array.map()`

[`Array.map(callbackFunction(currentValue[, index[, array]])`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/map) - returns a new array with the results of the calling function on each element in the array.

```JavaScript

var example = [1, 2, 3, 4, 5];

var exampleDoubled = example.map(function(item) {
    return item * 2;
});

//contents of exampleDoubled are: [2, 4, 6, 8, 10]

```

##### `Array.reduce()`

[`Array.reduce(callback[, initialValue])`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/Reduce) - applies a function against an accumulator and each element in the array to reduce it to a single value.

[`arr.reduceRight(callback[, initialValue])`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/ReduceRight) - same as `reduce` but operates from right (end of array) to left (start of array).

The `callback` function has the following form

``` JavaScript
function callback(accumulator, currentValue[, currentIndex , array]) : accumulatedValue
```

* `accumulator` - the accumulated value of the previous callback invocation on the previous item.
* `currentValue` - the item in the array
* `currentIndex` - the current index of the currentValue in the array
* `array` - the array itself.

#### 2.1.1.2 Looping

##### `for()`

```for ([initialization]; [condition]; [final-expression])```

The ever classic for loop

```JavaScript

var numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9];

for(var i = 0; i < numbers.length; i++) {
    console.log(numbers[i]);
}

```

##### `for ... in`

Iterate over enumerable properties of an object.

```JavaScript

var object1 = {
 a: 1,
 b: 500,
 c: 300
};

for(var prop in object1) {
    console.log(prop)
}

//Will output 1, 500, 300.

```

##### `for ... of`

Loop over iterable objects

```JavaScript

var arr = [1, 2, 3, 4, 5];
for(var item of arr) {
    console.log("item value is:", item)
}

//Will output 1,2,3,4,5

```

##### `while`

Loop where a condition is tested first before executing the body of the loop.

```JavaScript

while(someCondition === true) {
    //Do some work....
}

```

##### `do while`

Loop where body of loop is executed first before the check.

```JavaScript

do {
    //Do work...
}
while (someCondition === true);

```

##### `break`

The `break` statement in the body of the loop will trigger an exit of the loop completely.

```JavaScript

for(var i = 0;i<items.length; i++) {
    if(item[i] == -1) {
        break; //loop will terminate...
    }
}

```

##### `continue`

The `continue` statement breaks out of the current iteration and moves to the next.

```JavaScript

for(var i = 0; i< jobResults.length; i++) {
    if(!jobResults[i].success) {
        console.log("This particular job has failed.  Processing is not needed.");
        continue;
    }
}

```

### 2.1.2. Manage Program Decisions by using `switch`, conditional statements, and operators

#### 2.1.2.1. `switch` Statement

//TODO: Write this section

#### 2.1.2.2. Conditional Statements

//TODO: Write this section

#### 2.1.2.3. Evaluate Expressions

//TODO: Write this section

## 2.2. Raise and Handle an Event

`Event` - represents an event that takes place in the DOM.

### Declarative Event Handling

Declare the event as an attribute of the HTML element

```HTML

<body onload="function()">

```

### Assignment Event Handling

```JavaScript

window.onload = foo();

function foo() {
    alert('foo');
}

```

### Add Event Listener to Element

[`element.addEventListener(type, listener)`](https://developer.mozilla.org/en-US/docs/Web/API/EventTarget/addEventListener) - attach an event listener/handler to an element on an event

* `type` - the name of the event (`click`, `keypress`, `mousemove`)
* `listener` - a function that handles the event or an object with the method `handleEvent(event)`

### Remove Event from Element

[`element.removeEventListener(type, listener)`](https://developer.mozilla.org/en-US/docs/Web/API/EventTarget/removeEventListener) - removes the event from an element.  The parameters are the same as `addEventListener`

### Cancel an Event

There are several ways to cancel an event:

1. `element.returnValue = false;`
2. `return false;` in body of event handler
3. `event.preventDefault();`

### Raise an Event

```JavaScript

function simulateClick() {
  // 1. Create the Event object
  var event = new MouseEvent('click', {
    view: window,
    bubbles: true,
    cancelable: true
  });

  // 2. Get the Element
  var cb = document.getElementById('checkbox');

  // 3. Send the Event
  var cancelled = !cb.dispatchEvent(event);
  if (cancelled) {
    // A handler called preventDefault.
    alert("cancelled");
  } else {
    // None of the handlers called preventDefault.
    alert("not cancelled");
  }

```

### 2.2.1. Handle Common Events Exposed by the DOM

#### 2.2.1.1. Change Events

`'change'` - occurs when value in input element changes.

#### 2.2.1.2. Focus Events

* `'focus'` - raised when element receives focus
* `'blur'` - raised when element loses focus
* `'focusin'` - raised just before element receives focus
* `'focusout'` - raised just before element loses focus

#### 2.2.1.3. Keyboard Events

* `'keydown'` - raised when key is pushed
* `'keyup'` - raised when key is released
* `'keypress'` - raised when key is completely pressed.

The keyboard event raised emits a [`KeyboardEvent`](https://developer.mozilla.org/en-US/docs/Web/API/KeyboardEvent)

#### 2.2.1.4. Mouse Events

* `'click'` - raised on a single click
* `'dblclick'` - raised on a double click
* `'mousedown'` - raised when mouse button is pressed down
* `'mouseup'` - raised when mouse button is released
* `'mouseover/mouseenter'` - moved onto element
* `'mouseleave/mouseout'` - moved off element
* `'mousemove'` - when mouse moves over element

The mouse events emit a [`MouseEvent`](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent)

#### 2.2.1.5. Drag and Drop

##### Events

* `'drag'` - fired when element or text selection is being dragged
* `'dragend'` - fired when a drag operation is being ended.
* `'dragenter'` - fired when a drag element enters a valid drop target
* `'dragexit'` - fired when an element is no longer the drag operation's immediate selection target
* `'dragleave'` - fired when an element leaves a valid drop target
* `'dragover'` - fired when an element is being dragged over a valid drop target
* `'dragstart'` - fired when a user starts dragging an element
* `'drop'` - fired when an element is dropped on a valid target

##### Steps for Implementing Drag and Drop

###### 1. Identify What is `draggable`

`draggable` elements require two things:

1. A `draggable` attribute on the element
2. A global event handler for `dragstart`

```HTML

<script>
    function dragstart_handler(e) {
        console.log("dragStart");
        e.dataTransfer.setData("text/plain", ev.target.id);
    }
</script>
<body>
    <div id="my-draggable" draggable="true" ondragstart='dragstart_handler(event)'>
</body>

```

###### 2. Define the Drag's Data

Each drag event has a `dataTransfer` property that holds the event's data.  
The `DataTransfer` object acts as a data store.  The `setData()` method is used to add items to the `DataTransfer` object.  

```JavaScript

function dragstart_handler(ev) {
    ev.dataTransfer.setData("text/plain", ev.target.id);
    ev.dataTransfer.setData("text/html", "<p>Some Paragraph</p>");
    ev.dataTransfer.setData("text/uri-list", "http://developer.mozilla.org");
}

```

[`DataTransfer`](https://developer.mozilla.org/en-US/docs/Web/API/DataTransfer)
[`DataTransfer.setData`](https://developer.mozilla.org/en-US/docs/Web/API/DataTransfer/setData)
<https://developer.mozilla.org/en-US/docs/Web/API/HTML_Drag_and_Drop_API/Drag_operations#dragdata>

###### 3. Define the Drag Image

By default, the browser supplies an image that appears beside the mouse pointer during a drag.  The `DataTransfer.setDragImage()` allows you to customize that image.

```JavaScript

function dragstart_handler(ev) {

//Create an image and use for the drag image.
var img = new Image();
img.src = 'example.gif';
ev.dataTransfer.setDragImage(img, 10, 10);

}

```

[`setDragImage()`](https://developer.mozilla.org/en-US/docs/Web/API/DataTransfer/setDragImage)

###### 4. Define the Drag Effect

The `DataTransfer.dropEffect` property is used to control the feedback the user is given during a drag and drop operation.

The browser's cursor may indicate the type of operation that will occur.  The property can have the following values:

* `copy` - indicates that the data being dragged will be copied to the drop location.
* `move` - indicates that the data will be moved.
* `link` - indicates that a relationship will be formed between source and drop locations.

```JavaScript

function dragstart_handler(ev) {
    ev.dataTransfer.dropEffect = "copy";
}

```

[`DataTransfer.dropEffect`](https://developer.mozilla.org/en-US/docs/Web/API/DataTransfer/setDragImage)

###### 5. Define a Drop Zone

For an element to be a drop zone, it must have the following:

1. `dragover` event handler defined for the element
2. `ondrop` event handler defined for the element

<https://developer.mozilla.org/en-US/docs/Web/API/HTML_Drag_and_Drop_API/Drag_operations#droptargets>

```HTML

<script>
    function dragover_handler(ev) {
        ev.preventDefault();  //prevent additional event processing
        ev.dataTransfer.dropEffect = "move";
    }

    function drop_handler(ev) {
        ev.preventDefault(); //prevent additional event processing
        var data = ev.dataTransfer.getData("text/plain");
        ev.target.appendChild(document.getElementById(data));
    }
</script>

<body>
    <div id="target" ondrop="drop_handler(event)" ondragover="dragover_handler(event);">Drop Zone</div>
</body>

```

###### 6. Handle the Drop Effect

The handler for the `drop` event is free to process the drag data in an application specific way.  `getData()` can be used to retrieve data and process the drop accordingly.

###### 7. Drag End

At this point, the `dragend` event fires at the source element which is the element that was the target of the drag start.  This event fires whether the drag was completed or canceled.

##### Example

<https://codepen.io/rjannati/pen/XOdNQP>

#### 2.2.1.6 Creating Custom Events

Events can be created as such:

```JavaScript

var evt = new Event('myevent');

element.addEventListener('myevent', function(e) { ... }, false);

element.dispatchEvent(event);

```

To add more data to the event object, a [`Custom`](https://developer.mozilla.org/en-US/docs/Web/API/CustomEvent) object needs to be created.

```JavaScript

var myEvent = new CustomEvent("ajaxpost", { detail: {success: true}, bubbles = false});

```

See also <https://developer.mozilla.org/en-US/docs/Web/Guide/Events/Creating_and_triggering_events>

### 2.2.2. Declare and Handle Bubbled Events

Given the following example

```HTML

<div onclick="alert('div')">
    I am Div Content
    <p onclick="alert('p')">Hello I am a paragraph</p>
    I am more Div Content
</div>

```
When an event is fired, such as the `click` event in this particular case, browsers do what is called capturing and bubbling.

Capturing is when a browser checks the outer most element `<html>` and checks to see if there is an on click event.  The ancestor's `click` event handler runs and executes each `click` event handler for each ancestor moving towards the actual element clicked.  At this point the actual element's event handler runs.

Bubbling is the reverse of this.  The event handler at the element level is run first and then moves up to the ancestor.

On most modern browsers, bubbling is the default event propogation behavior.  If capturing is desired, then the `addEventListener` method provides a means to do so via an optional parameter.

To stop event bubbling, the following method on the event object of the event handler must be called.

[`event.stopPropagation()`](https://developer.mozilla.org/en-US/docs/Web/API/Event/stopPropagation)

```JavaScript

element.onclick = function(e) {
    e.stopPropagation();
    doWork();
}

```

### 2.2.3. Handle an Event by Using an Anonymous Function

Here are some examples below:

```JavaScript

targetButton.addEventListener('click', function(e) {

});

targetButton.onclick = function(e) { ... };

```

## 2.3. Implement Exception Handling

### 2.3.1. Set and respond to error codes

`Error.prototype.number` - This is a Microsoft specific implementation, but error codes can be set and handled via this property.

### 2.3.2. Throw an Exception

`throw` - just about anything can be thrown, but there are error types.

[`Error`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Error)



### 2.3.3. Request for Null Checks

Checking for nulls involves the use of if statements to check if an object is null.

```JavaScript

if(response === null) {
    throw new Error('Response not received.');
}

```

### 2.3.4. Implement `try` `catch` `finally` blocks

`try` - the block containing statements to be error handled
`catch` - the block where errors that may occur in the `try` block are handled.
`finally` - the block where statements are always executed whether an exeception was thrown or not.

```JavaScript

try {
    saveModelToTheServer(model);
}
catch(e) {
    console.log('An error occurred.');
}
finally {
    console.log('wrapping up operations');
    wrapUp();
}

```

## 2.4. Implement Asynchronous Programming

### 2.4.1. Implement a Callback by Using Anonymous Functions

A callback is a design pattern where a function or method is passed as a parameter of another function so that it can be executed asynchronously.

```JavaScript

function successOperation(position) {
    console.log("Your position is: (" + position.coords.latitude + ', ' + position.coords.longitude + ')');
}

function errorOperation(error) {
    console.log('An error occured: ' + error.code + ' - ' + error.message);
}

window.navigator.geolocation.getCurrentPosition(successOperation, errorOperation);

```

The above example is fairly simple or trivial.  However, things can get quite hairy if the callback function requires another callback.  

```JavaScript

doSomething(function(result) {
  doSomethingElse(result, function(newResult) {
    doThirdThing(newResult, function(finalResult) {
      console.log('Got the final result: ' + finalResult);
    }, failureCallback);
  }, failureCallback);
}, failureCallback);

```

Promises help alleviate this nested mess of callbacks.

### 2.4.2. Promises

TODO: Write Summary

### 2.4.3. `async/await` Programming

TODO: Write Summary

### 2.4.4. Receive messages from the HTML5 WebSocket API

The [`WebSocket`](https://developer.mozilla.org/en-US/docs/Web/API/WebSocket) API allows two way interactive communication between the browser and server.  

Example: <https://codepen.io/rjannati/pen/qJzQwR>

```JavaScript

(function() {
  var webSocketUri = "wss://echo.websocket.org";
  var connected = false;
  var webSocket = null;

  var messageInput = document.getElementById("message-input");
  var sendButton = document.getElementById("send-button");
  var consoleElement = document.getElementById("console");
  var connectButton = document.getElementById("connect-button");

  connectButton.onclick = onConnectClick;
  sendButton.onclick = onSendClick;

  function appendToConsole(message, className) {
    var lineToAppend = document.createElement("div");

    lineToAppend.className = className;
    lineToAppend.textContent = message;

    consoleElement.appendChild(lineToAppend);
  }

  function onSendClick(e) {
    console.log("onSendClick invoked...");
    if (webSocket && webSocket.readyState === 1) {
      console.log("onSendClick(): sending message ", messageInput.value);

      webSocket.send(messageInput.value);
      appendToConsole(messageInput.value, "sent");
    }
  }

  function onConnectClick(e) {
    console.log("onConnectClick() called...");

    if (!webSocket || webSocket.readyState === 3) {
      console.log("onConnectClick(): connecting web socket...");
      webSocket = new WebSocket(webSocketUri);
      webSocket.onopen = ws_onOpen;
      webSocket.onclose = ws_onClose;
      webSocket.onmessage = ws_onMessage;
      webSocket.onerror = ws_onError;

      connectButton.innerHTML = "Connecting...";
      connectButton.disabled = true;
      appendToConsole("Connecting...", "system");
    } else {
      console.log("onConnectClick(): closing web socket...");
      webSocket.close();
    }
  }

  function ws_onOpen(e) {
    console.log("WebSocket is open.");
    connected = true;
    connectButton.innerHTML = "Disconnect";
    connectButton.disabled = false;
    appendToConsole("Connected", "system");
  }

  function ws_onClose(e) {
    console.log("WebSocket is closing.");
    connected = false;
    connectButton.innerHTML = "Connect";
    webSocket = null;
    appendToConsole("Closed", "system");
  }

  function ws_onMessage(e) {
    appendToConsole(e.data, "received");
  }

  function ws_onError(e) {
    alert("An error occurred.");
    connected = false;
    webSocket = null;
    connectButton.value = "Connect";
  }
})();

```

### 2.4.5. Use JQuery to Make an AJAX Call

[JQuery](https://www.jquery.com) is a cross browser JavaScript library that provides numerous functions.  It allows for the manipulation of the DOM, string and collection utilities, animation, its own implementation of promises, as well as provide a means to make AJAX calls.

[`JQuery.ajax(url [, settings])`](https://api.jquery.com/jQuery.ajax/) or `JQuery.ajax([settings])`

* `url` - the string of the url to where the http request is sent.
* `settings` - settings is an optional argument of type object with the following object keys available.  A full list of the object keys can be obtained at <https://api.jquery.com/jQuery.ajax/>

```JavaScript

var settings =
{
    // callback function when the request finishes and executes regardless of success or error.
    complete: function() {},

    // Can be an object, string or array.  Object must be a simple JavaScript object.  
    // If the request is a GET, then it is converted into a query string.
    data: {foo: 'bar' },

    // type of data that you are expecting back from the server.
    dataType: 'json',

    //callback function when an error occurs.
    error: function(jqXHR, textStatus, errorThrown) {},

    //headers to add to the request.  This is a simple object.
    headers: { authorization: 'foo'},

    ///the HTTP method to use for the request ('GET', 'POST', 'PUT', 'DELETE') which is a string.
    method: 'POST',

    //callback function that is executed when the response is successful.
    success: function(data, textStatus, jqXHR) {},

    //the url to which the request is sent.
    url: 'http://foo.com/update/'
};

```

One thing to note is that `jQuery.ajax()` implements the jQuery promise interface.  As of jQuery 3.0, the callback functions defined in the settings are deprecated and the promise interface should be used.  

Example: <https://codepen.io/rjannati/pen/KrPOWJ>

### 2.4.5. Wire up an Event (jQuery)

Wiring up an event in jQuery is fairly easy.  There are several ways to accomplish this.

To Attach an an event handler to an element, a reference to the element must be obtained.  JQuery has its own
method of selecting elements using the CSS selector syntax similar to `document.querySelector(...)`.A [jQuery](https://learn.jquery.com/using-jquery-core/jquery-object/) object will be returned that may or may not contain a collection of multiple elements depending on the selector used.  The [jQuery](https://learn.jquery.com/using-jquery-core/jquery-object/) object provides methods that operate against the query selector criteria.

``` JavaScript

//using jQuery.on
$('#my-element').on('click', function(e) {
    console.log('"my-element" was clicked.');
});

//shortcut method of above example.
$('#my-element').click(function(e) {
    console.log('"my-element" was clicked.');
});

```

In the latter way of attaching the event handler, there is usually a shortcut method to add the event handler that has the same name as the event (`.keyup()`, `.keydown()`, `.keypress()`, etc).  See: <https://api.jquery.com/category/events/>.


### 2.4.6 Handle the `"this"` Pointer (jQuery)

When selecting items in the DOM using jQuery, the `$(this)` expression in jQuery refers to the object or objects found by the selector.

```JavaScript

//Example 1
$('#messageContainer').on('click', function() {
    //$(this) refers to $('#messageContainer') or the element with id of 'messageContainer'
    $(this).addClass('clicked-message-container-style');
});

//Example 2
$('#messageContainer').on('click', function() {

    $('.messages').each(function() {
        //$(this) refers to all elements with css class of 'messages'
        $(this).css('background-color', 'green');
    });
});

```

## 2.5. Create a Web Worker Process

JavaScript has a single threaded environment.  Web Workers allow for multithreading in that environment. There are two types of Web Workers.  One is a dedicated worker, and the other is shared.  The shared web worker will be covered later.

A web worker can be created by calling the `Worker` constructor on the global object.

[`Worker(scriptURL [, options])`](https://developer.mozilla.org/en-US/docs/Web/API/Worker) - creates a web worker.

* `scriptURL` - url of the script the worker will execute.
* `options` - option properties for the web worker.

### 2.5.1. Start and Stop a Web Worker

Once a web worker has been instantiated, it can be started by calling the `postMessage()` method.

To stop a web worker, it can be done in two ways.  

1. From the client code, call `worker.terminate()`

2. From the worker itself, call `close()` on the global scope.

### 2.5.2. Pass Data to a Web Worker

#### From Client to Worker

To send a message to the Worker, call `postMessage()` method on the worker object by passing an object that can be serialized (no methods in the object).

To receive a message from the Worker, the `'message' or worker.onmessage` event must be handled.  

#### From Worker to Client

To send a message to the client, call the `postMessage` function on the global scope of the worker.

To receive a message from the client, the `'message' or worker.onmessage` event must be handled on the global scope.  

### 2.5.3. Configure Timeouts and Intervals on the Web Worker

The methods `setTimeout` and `setInterval` can be used to send messages to the web worker and back to the client.  

### 2.5.4. Limitations of a Web Worker

1. No access to the DOM
2. Can only send messages that are of type string or serializable.  Objects with methods cannot be sent using `postMessage()`
3. There is no limit to how many web workers can be created, but it is the programmer's responsibility to ensure effective use of system resources.

### 2.5.5. Shared Web Workers

TODO: