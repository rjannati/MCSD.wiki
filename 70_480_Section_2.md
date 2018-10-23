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

[`Array.push(item[item1, item2, itemN...])`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/push) - Adds an item to the end of array.

##### Remove From the End of Array

[`Array.pop()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/pop) - Removes the last element in the array and returns that item.

##### Add to the Front of the Array

[`Array.unshift(item[item1, item2, itemN, ...])`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/unshift) - Adds one of more items to the front of the array and returns the new length of the array.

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

[`Array.sort([compareFunction])](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/sort) - An optional compare function can be provided that would define the sort order.

##### Test if all elements pass a condition

[`Array.every(`predicateFunction`)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/every) - returns true if all the elements in the array pass the test.

##### Test if one or more elements pass a condition

[`Array.some(predicateFunction)`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/some)

##### Filter items

##### `Array.map()`

[`Array.map(callbackFunction(currentValue[, index[, array]])`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/map) - returns a new array with the results of the calling function on each element in the array.

TODO:  JavaScript Example

##### `Array.reduce()`

[`Array.reduce(callback[, initialValue])`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/Reduce) - applies a function against an accumulator and each element in the array to reduce it to a single value.

[`arr.reduceRight(callback[, initialValue])`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/ReduceRight) - same as `reduce` but operates from right (end of array) to left (start of array).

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
for(var item in arr) {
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

### 2.1.2.3. Evaluate Expressions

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

TODO: add example...

```

### 2.2.1. Handle Common Events Exposed by the DOM

#### 2.2.1.1. Change Events

#### 2.2.1.2. Focus Events

#### 2.2.1.3. Keyboard Events

#### 2.2.1.4. Mouse Events

#### 2.2.1.5. Drag and Drop

#### 2.2.1.6 Creating Custom Events

### 2.2.2. Declare and Handle Bubbled Events

### 2.2.3. Handle an Event by Using an Anonymous Function

## 2.3. Implement Exception Handling

### 2.3.1. Set and respond to error codes

### 2.3.2. Throw an Exception

### 2.3.3. Request for Null Checks

### 2.3.4. Implement `try` `catch` `finally` blocks

## 2.4. Implement Asynchronous Programming

### 2.4.1. Receive messages from the HTML5 WebSocket API

### 2.4.2. Use JQuery to Make an AJAX Call

### 2.4.3. Wire up an Event

### 2.4.4. Implement a Callback by Using Anonymous Functions

### 2.4.5 Handle the `"this"` Pointer

## 2.5. Create a Web Worker Process

### 2.5.1. Start and Stop a Web Worker

### 2.5.2. Pass Data to a Web Worker

### 2.5.3. Configure Timeouts and Intervals on the Web Worker

### 2.5.4. Limitations of a Web Worker