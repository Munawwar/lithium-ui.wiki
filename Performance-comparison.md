### Rendering a large list
**TL;DR**: Without optimization LUI took 480ms to render 5000 spans. KO took 1535ms and React took 187ms.
**With optimization**, LUI took 309ms, KO took 119ms and React same (since no optimization to do on React).

Details:

Template used:
```html
<!-- ko foreach: list -->
    <span data-bind="text: $data"></span>
<!-- /ko -->
```
Adding 5000 items naively into the observable array took 480ms.
```js
var start = Date.now();
for (var i = 0; i < 5000; i++) {
    list.push(i);
}
console.log(Date.now() - start);
```
Note that each insert is updating the document. KO took 1535ms. Older versions of KO (v3.2) would take forever (till the browser prompts to stop executing the script).

However refactoring to add items to a plain array first, and then updating the list takes 309ms (which is slightly faster than the previous code). With KO this took 119ms.
```js
var start = Date.now(),
    arr = [];
for (var i = 0; i < 5000; i++) {
    arr.push(i);
}
list(arr);
console.log(Date.now() - start);
```

A similar test with ReactJS took only 187ms:
```js
var start = Date.now();
    
var HelloMessage = React.createClass({
  render: function() {
    var arr = [];
    for (var i = 0; i < 5000; i++) {
        arr.push(<span>{i}</span>);
    }
    return <div>{arr}</div>;
  },

  componentDidMount: function () {
    console.log(Date.now() - start);
  }
});

React.render(<HelloMessage name="John" />, mountNode);
```

### Appending single item to a large list
After rendering 5000 items, I further tested to see how fast the libraries are when appending a single item to the list (which is a commonly used operation).

Appending single item to LUI observable took 1ms, with KO 2ms and with React 87ms.
```js
//With LUI and KO
var start = Date.now();
list.push(5000);
console.log(Date.now() - start);
```
```js
//ReactJS
var start;
var HelloMessage = React.createClass({
    getInitialState: function() {
    return {times: 4999};
  },
  render: function() {
    var arr = [];
    for (var i = 0; i < this.state.times; i++) {
        arr.push(<span>{i}</span>);
    }
    return <div>{arr}</div>;
  },

  componentDidMount: function () {
    setTimeout(function () {
        start = Date.now();
        this.setState({times: 5000});
    }.bind(this), 100);
  },
  
  componentDidUpdate: function () {
    console.log(Date.now() - start);
  }
});

React.render(<HelloMessage name="John" />, mountNode);
```

### My insight

Test 1: Rendering 5000 divs may not be a common scenario. If at all one hits the scenario, recent KO version (v3.3+) would win in performance.

(However a real-world React app may have 1000s of vdoms which React may have to recompute..which can slow it down. Check - https://aerotwist.com/blog/react-plus-performance-equals-what/. One would have to use shouldComponentUpdate() to improve the performance in that case.)

Test 2: LUI and KO performed great here.

I consider the performance of small updates that are done commonly (while the application is being used) as more important than the performance of the first render. Hence LUI and KO (v3.3+) is better overall and shows consistent performance irrespective of list size.
[Also note the tests are done on desktop. On mobile, all of them would be slower of course.]