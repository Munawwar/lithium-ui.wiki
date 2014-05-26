In the previous tutorial, you wrote your application view in the index.html.template file.

However you will quickly realize that your index.html.template file will get unmanageable as you add in more and more HTML.

Also I didn't show you how to nicely add an event handler to that button. So these are the stuffs that I'll cover in this tutorial

### Let's begin

We'll be creating a component that extends Lui.Box and then move the HTML view from index.html.template to make it part of the view of that component. Consequently the component becomes independent and reusable.

So create app/View.js with the following code:
```js
//app/View.js
define(['lib/lui/core/Box', '../app'], function (Lui, app) {
    app.View = Lui.extend('app.View', Lui.Box, {
        //Here we will later add event handlers
    });
    return app;
});
```

Create template.html file in root directory and write the view for app/View.js:
```html
<script type="text/html" data-inner="app.View">
   <div style="width: 80px; text-align: center; border-right: 1px solid grey;">Sidebar</div>
   <div class="flex" style="margin-left: 20px;">
      Main content
      <br/>
      <x-lui-button>Click me</x-lui-button>
   </div>
</script>
```
data-inner="app.View" indicates that this is the inner HTML of an app.View component. The outer HTML is inherited from Lui.Box (which is just a div with a few attributes).

Modify the &lt;body&gt; of index.html.template file:
```html
<body class="vflex">
  <x-app-view class="flex hflex"></x-app-view>
</body>
```

Finally we need to add app/View.js and template.js to the boot script:
```js
...
    loadTemplate(GETSTATICURL('lib/lui/ui/templates.html')); //Lithium UI templates
    loadTemplate(GETSTATICURL('templates.html')); //Your app's templates
...
require([
    ...
    //Your app files
    'app/View'
], function ($, _2, _3, Lui, _5, _6, app) {
    //Here will be the application boot logic.
});
```

Now you application look exactly like how it was in Tutorial 1, except now with cleaner code :)

### Event Handling

Let's add a event handler to that button, by modifying app/View.js and it's template. First modify template:
```html
<script type="text/html" data-inner="app.View">
...
      <x-lui-button ref="myBtn">Click me</x-lui-button>
...
</script>
```
We added a "ref" attribute to the button, so that we can register for an event, even before the component is actually rendered to the document.
```js
//app.View.js
...
    app.View = Lui.extend('app.View', Lui.Box, {
        constructor: function (cfg) {
            this.super(arguments);
            this.addListeners({
                "myBtn.rootEl": {
                    click: function () {
                        console.log('Hey! Stop clicking me');
                    }
                },
                scope: this
            });
        }
    });
...
```
If you've seen ExtJS 3 in the past you'd see some similarities with the API. The event registration with Lithium UI is like a superset of Ext's API.

There are 2 types of events one can listen to:

1. Non-DOM events (also known as "Component events"): This is done with `eventname: <function>` pairs. Eg:
```js
this.addListeners({
    "afterrender": function () {
        console.log('afterrender event fired');
    },
    scope: this
});
```

2. DOM events: This can be done in two ways:

    i. Referencing a property of the component. Example of this was shown earlier when we used "myBtn.rootEl".
      Combining the previous two examples, we'd get the following:
```js
this.addListeners({
    "afterrender": function () {
        console.log('afterrender event fired');
    },
    myBtn.rootEl: {
        click: function () {
            console.log('Hey! Stop clicking me');
        }
    },
    scope: this
});
```
      Note how "Component event" is just a `eventname:<function>` pair whereas when using reference it has to be in the format `reference: {eventname:<function>, eventname2: <function>}`.
    
    ii. CSS selector. Eg:
```js
this.addListeners({
    '(button[ref="myBtn"])': {
        click: function () {
            console.log('Hey! Stop clicking me');
        }
    },
    scope: this
});
```
Note that the CSS selector is in parentheses (this is to differentiate between a reference and a CSS selector).

That's all for this tutorial.