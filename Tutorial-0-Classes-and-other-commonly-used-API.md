# Classes

LUI isn't using ES6 classes yet. It instead has an ES5 classes implementation:
```js
var BaseClass = Li.extend(Object, {
    constructor: function (config) {
        Object.assign(this, config);
    }
});
var Class = Li.extend(BaseClass, {
    constructor: function (config) {
        return this.super(arguments);
    }
});
var instance = new Class({});
```
Yes, `this.super()` works like the ES6 `super()` keyword, except that an array of arguments (or array-like) should be passed rather than individual arguments. 99% of the time I just pass `arguments` to it.

# Other commonly used APIs

### `Li.slice(arrayLike[, start, end])`
Used to slice array-like structures. Works pretty much like `Array.prototype.slice()`.

Example: `Li.slice(arguments, 1)` gives all arguments excluding the first one.



### `Li.on(element, eventName, handler[, context])`
### `Li.off(element, eventName, handler[, context])`
Adds or removes an event listener and also manages context binding.

The reason for the existence of this function is that, when listening for an event using a function with bounded context (i.e. `func.bind(this)`), one cannot simply remove the event listener by doing a `element.removeEventListener('eventname', func.bind(this))`. Surprised? `bind()` always creates a new function. So to workaround that, one has to keep a reference to the created bounded function...which gets ugly when you have many event listeners. With `Li.on()` and `Li.off()`, you can safely remove an event listener by passing the context as well.


```js
var handler = function () { console.log(this.name); },
    context = {name: 'me'};

button.addEventListener('click', handler.bind(context));
button.removeEventListener('click', handler.bind(context)); //This won't unsubscribe from the click event.

Li.on(button, 'click', handler, context);
Li.off(button, 'click', handler, context); //This will work as expected. No more click events.
```

### `Li.forEach(object, callback(value, key))`
Used to iterate through objects. Callback gets value and key as arguments. If object is an array, then array.forEach is used internally.

Examples:
```js
Li.forEach({a: 0, b: 1}, function (value, key) {
    console.log('Arguments: ' + value + ', ' + key);
});

/* Output:
Arguments: 0, a
Arguments: 1, b
*/
```

```js
Li.forEach(['a', 'b'], function (value, key) {
    console.log('Arguments: ' + value + ', ' + key);
});

/* Output:
Arguments: 0, a
Arguments: 1, b
*/
```

### Polyfills

Some JS and DOM standard APIs are polyfilled. Check [core/base/polyfills.js](https://github.com/Munawwar/lithium-ui/blob/master/core/base/polyfills.js) for all the polyfills defined.