### Tests done on an observable array
Template used:
```html
<!-- ko foreach: list -->
    <span data-bind="text: $data"></span>
<!-- /ko -->
```
Adding 5000 items naively into the observable array took 723ms.
```js
var start = Date.now();
for (var i = 0; i < 5000; i++) {
    list.push(i);
}
console.log(Date.now() - start);
```
Note that each insert is updating the document. This test on KnockoutJS would show the "Script running for too long" popup on the browser (Tested on July 2015).

However refactoring to add items to a plain array first, and then updating the list takes 596ms (which is slightly faster than the previous code). With KO this took 1013ms.
```js
var start = Date.now(),
    arr = [];
for (var i = 0; i < 5000; i++) {
    arr.push(i);
}
list(arr);
console.log(Date.now() - start);
```