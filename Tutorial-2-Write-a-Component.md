In the previous tutorial, you wrote your application view in the index.html.template file.

However you will quickly realize that your index.html.template file will get unmanageable as you add in more and more HTML.

Also I didn't show you how to nicely add an event handler to that button. So these are the topics that I'll cover in this tutorial.

### Let's begin

We'll be creating a component that extends Lui.Box and then we'll move the relevant HTML from index.html.template to the view of that component. Consequently the component becomes independent and reusable.

So create app/View.js with the following code:
```js
//app/View.js
define(['lib/lui/core/Box', '../app', 'tpl!./View.html'], function (Lui, app) {
    app.View = Lui.extend('app.View', Lui.Box, {
        //Here we will later add event handlers
    });
    return app;
});
```

Create app/View.html file and write the view template:
```html
<script type="text/html" data-inner="app.View">
   <div style="width: 80px; text-align: center; border-right: 1px solid grey;">Sidebar</div>
   <div class="flex" style="margin-left: 20px;">
      Main content
      <br/>
      <lui-button>Click me</lui-button>
   </div>
</script>
```
data-inner="app.View" indicates that this is the inner HTML of an app.View component. The outer HTML is inherited from Lui.Box (which is just a div with a few attributes).

Modify the &lt;body&gt; of index.html.template file:
```html
<body class="vbox">
  <app-view class="flex hbox"></app-view>
</body>
```

Finally we need to add app/View.js to the boot script:
```js
...
require([
    ...
    //Your app files
    'app/View'
], function ($, _2, _3, _4, Lui, _6, app) {
    ...
});
```

Now you application looks exactly like how it was in Tutorial 1, except with cleaner code :)

### Event Handling

Let's add an event handler to that button, by modifying app/View.js and it's template. First modify template:
```html
<script type="text/html" data-inner="app.View">
...
      <lui-button ref="myBtn">Click me</lui-button>
...
</script>
```
We added a "ref" attribute to the button, so that we can use the reference to register for an event.
```js
//app.View.js
...
    app.View = Lui.extend('app.View', Lui.Box, {
        constructor: function () {
            this.super(arguments);
            this.on({
                myBtn: {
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
If you've seen ExtJS 3 in the past then you'd see some similarities between the API. The event registration with Lithium UI is like a superset of Ext's API.

There are 2 types of events one can listen to:

1. Publisher-Subscriber events: This is done with `$eventname: <function>` pairs. The `$` prefix denotes that the component want's to subscribe/listen to a publisher's event. Eg:
   ```js
   this.on({
       $afterrender: function () {
           console.log('afterrender event fired');
       },
       scope: this
   });
   ```
   In the above example the component is listening to it's own `afterrender` event. A component can also listen to a child component's Pubsub events. Taking the button example:
   ```js
   this.on({
       myBtn: {
           $afterrender: function () {
               console.log('afterrender event fired');
           }
       },
       scope: this
   });
   ```

2. DOM events: This can be done in two ways:

    i. Referencing a property of the component. Example of this was shown earlier when we used "myBtn".
       Combining the previous two examples, we'd get the following:
    ```js
    this.on({
        $afterrender: function () {
            console.log('afterrender event fired');
        },
        myBtn: {
            $afterrender: function () {
                console.log('afterrender event fired');
            },
            click: function () {
                console.log('Hey! Stop clicking me');
            }
        },
        scope: this
    });
    ```
    
    ii. CSS selector. Eg:
    ```js
    this.on({
        '(button[ref="myBtn"])': {
            click: function () {
                console.log('Hey! Stop clicking me');
            }
        },
        scope: this
    });
    ```
    Note that the CSS selector is in parentheses (this is needed for the library to differentiate between a reference and a CSS selector).

That's all for this tutorial. [Next tutorial](Tutorial-3-Data-Binding) we'll learn about the templating system that LUI provides and about keeping view updated using Observables.