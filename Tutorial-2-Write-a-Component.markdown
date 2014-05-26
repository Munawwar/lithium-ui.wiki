In the previous tutorial, you wrote your application view in the index.html.template file.
However you will quickly realize that your index.html.template file will get unmanageable as you add in more and more HTML. Also I didn't show you how to nicely add an event handler to that button. These are the stuffs that will be covered in this tutorial

### Let's begin

We'll be creating a component that extends Lui.Box and move the HTML view from index.html.template to make it part of the view of that component. Consequently the component becomes independent and reusable.

So create app/View.js with the following contents:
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