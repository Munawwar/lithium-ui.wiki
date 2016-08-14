In the previous tutorial, you wrote your application view in the index.html file.

However you will quickly realize that your index.html file will get unmanageable as you add in more and more HTML.

Also I didn't show you how to nicely add an event handler to that button. So these are the topics that I'll cover in this tutorial.

### Let's begin

We'll be creating a component that extends Li.Box and then we'll move the relevant HTML from index.html to the view of that component. Consequently the component becomes independent and reusable.

So create app/View.js with the following code:
```js
//app/View.js
define(['lib/lui/core/Box.js', '../app', './View.ko!tpl'], function (Li, app) {
    app.View = Li.extend('app.View', Li.Box, {
        //Here we will later add event handlers
    });
    return app;
});
```

Create app/View.ko file and write the view template:
```html
<script type="text/html" id="app-view-inner">
   <div style="width: 80px; text-align: center; border-right: 1px solid grey;">Sidebar</div>
   <div class="flex" style="margin-left: 20px;">
      Main content
      <br/>
      <li-button>Click me</li-button>
   </div>
</script>
```
id="app-view-inner" indicates that this is the inner HTML of an app.View component. The outer HTML is inherited from Li.Box (which is just a div with a few attributes).

Modify the &lt;body&gt; of index.html file:
```html
<body class="vbox">
  <app-view class="flex hbox"></app-view>
</body>
```

Finally we need to add app/View.js to the boot script:
```js
...
define([
    ...
    //Your app files
    'app/View.js'
], function (app, $, Li) {
    ...
});
```

Now you application looks exactly like how it was in Tutorial 1, except with cleaner code :)

### Event Handling

Let's add an event handler to that button, by modifying app/View.js and it's template. First modify template:
```html
<script type="text/html" id="app-view-inner">
...
      <li-button ref="myBtn">Click me</li-button>
...
</script>
```
We added a "ref" attribute to the button, so that we can use the reference to register for an event.
```js
//app.View.js
...
    app.View = Li.extend('app.View', Li.Box, {
        constructor: function () {
            this.super(arguments);
            this.on({
                myBtn: {
                    click: function () {
                        console.log('Hey! Stop clicking me');
                    }
                }
            });
        }
    });
...
```
There are 2 types of events one can listen to:

1. DOM events: One can reference a property of the component that points to a Li.Component or DOM element. Example of this was shown earlier when we used "myBtn". One can also attach a listener to the root element of the component itself (by not pointing to any sub-property):
    ```js
    this.on({
        click: function (e) { /*...*/ }
    });
    ```
        
2. Publisher-Subscriber events: This is done with `$eventname: <function>` pairs. The `$` prefix denotes that the component want's to subscribe/listen to a publisher's event. Eg:
   ```js
   this.on({
       $afterrender: function () {
           console.log('afterrender event fired');
       }
   });
   ```
   In the above example the component is listening to it's own `afterrender` event. A component can also listen to a child component's Pubsub events. Taking the button example:
   ```js
   this.on({
       myBtn: {
           $afterrender: function () {
               console.log('afterrender event fired');
           }
       }
   });
   ```
   Combining the previous examples together, we'd get the following:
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
        }
    });
    ```
That's all for this tutorial. [Next tutorial](Tutorial-3-Data-Binding) we'll learn about the templating system that LUI provides and on how to keep view updated when state/data changes.