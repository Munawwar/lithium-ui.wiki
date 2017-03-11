Usage
```html
<li-component
  ref="myComp"
  class="hbox"
  data-attr1="1"
  config="addAttribute: { data-attr2: '2' }">
Test
</li-component>
```

Output
```
<div id="cmp-1" data-type="Li.Component"
data-attr1="1" data-attr2="2" class="li-component hbox">
Test
</div>
```

API
----
Access element from component instance:
```js
this.myComp.el
```

Access component from element (use for debugging only):
```js
element.liComponent
```

Trigger a custom event (Custom events are not using DOM custom events):
```js
this.trigger('acustomevent', {a: 1});
```

Attach event listeners to root element and/or child components/elements:
```js
this.divElement = this.el.querySelector('div');
this.childComponent = new Li.Box({});

this.on({
  click: function () { /* This click event is attached to root element of component, this.el*/ }
  divElement: {
    click: function () { /* This click event is attached to div element, this.divElement*/ }
  },
  childComponent: {
    click: function () { /* This click event is attached to root element of this.ChildComponent*/ },

    $acustomevent: function (event, payload) {
      // This listens to custom events of this.childComponent
      // event.publisher === this
      // event.eventType === 'acustomevent'
      // 'payload' is the optional payload which was passed as second parameter
      // during a trigger() call.
    }
  }
});
```