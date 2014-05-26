Here you will learn how to begin writing an App with Lithium UI. It will also cover the tools that are used with a typical Lithium UI App.

### Dependencies

LUI depends on jQuery, [Lithium](https://github.com/Munawwar/Lithium) and [Htmlizer](https://github.com/Munawwar/htmlizer/).

LUI uses [assetgraph-builder](https://github.com/assetgraph/assetgraph-builder/) as the build tool and RequireJS, [require-css](https://github.com/guybedford/require-css) and [require-less](https://github.com/guybedford/require-less) for dependency management.

### Let's begin!

Create an index.html.template file. Create a boot.js file and add it as data-main attribute of require.js script tag:
```js
//boot.js
requirejs.config({
    baseUrl: '',
    paths: {
        jquery: 'lib/jquery'
    },
    map: {
        '*': {
            'css': 'lib/require-css/css',
            'less': 'lib/require-less/less'
        }
    }
});

(function () {
    //Load before any JS file can load.

    //Load templates
    //GETSTATICURL() is an API provided by assetgraph-builder, to recognize references to external files.
    loadTemplate(GETSTATICURL('lib/lui/ui/templates.html')); //Lithium UI templates
    loadTemplate(GETSTATICURL('templates.html')); //Your app's templates

    //Synchronously load template files.
    function loadTemplate(path) {
        var xhr = new XMLHttpRequest();
        xhr.open('GET', path, false);
        xhr.send();
        document.querySelector('head').insertAdjacentHTML('beforeend', xhr.responseText);
    }
}());

require([
    //Core libraries
    'jquery',

    //Bootstrap file - optional
    'css!lib/bootstrap.css',
    'css!lib/bootstrap-theme.css',

    //Core Lui files
    'lib/lui/core/Box',

    //Lui files used by this example.
    'css!lib/lui/core/layout/flex.css', //CSS3 Flexbox helper. Useful for layout
    'lib/lui/ui/Button'

    //Your app files
], function($, _2, _3, Lui, _5, _6){
    //Here will be the application boot logic.
});
```
Let's now create a basic 'app' object:
```js
//app.js
define(function () {
    var app = {}; //a real app would have much more here..but this is just an example.
    return app;
});
```

Next create a component that extends Lui.Box to begin with your app's main view. So create app/View.js with the following contents:
```js
//app/View.js
define(['lib/lui/core/Box', '../app'], function (Lui, app) {
    app.View = Lui.extend('app.View', Lui.Box, {});
    return app;
});
```

Next, modify boot.js to load View.js:
```js
...
require([
    ...
    //Your app files
    'app/View'
], function ($, _2, _3, Lui, _5, _6, app) {
    //Here will be the application boot logic.
});
```

Then write the body of the index.html.template file.
```html
<body class="vflex">
  <x-app-view class="flex hflex"></x-app-view>
</body>
```

And create template.html and write the view for app/View.js:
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

Finally add the following to the callback function of require() in boot.js:
```js
require([
...
], function($, _2, _3, Lui, _5, _6, app) {
    $(document).ready(function () {
        //Parse App UI to give plain JavaScript Object configs.
        var componentConfigs = Lui.makeConfigFromView(document.body);

        //Create component instances
        var componentInstances = Lui.create(componentConfigs);

        //Render the UI
        document.body.removeChild(document.body.firstElementChild);
        Lui.render(document.body, componentInstances);
    });
});
```

Now, it's time to build the index.html file and to view it on a browser:
```
node_modules/assetgraph-builder/bin/buildDevelopment --root . index.html.template
```

Tada!

![preview](images/tutorial-1-preview.png)

Note that the initialization of the UI is a 3 step process:

1. Make component configuration object from the static HTML markup.
2. Use the config to create instances of the components.
3. Render to document.

We could have avoided step 1 if we did everything in JS:
```js
...
var component = new app.View({
  cls: 'flex hflex'
  items: [
    '<div class="sidebar">Sidebar</div>',
    '<div class="flex">\
       Main content\
       <br/>',
    {
      type: 'Lui.Button',
      label: 'Click me'
    },
    '</div>'
  ]
});
var componentInstances = [component];
...
```
But that doesn't look nice in this case for a number of reasons:

1. We aren't doing anything "dynamic". So this isn't a good use case for doing all of it in JS.
2. Don't like entire views written in JS when the view written in HTML looks nicer.

Finally you can make the production build with:
```
node_modules/assetgraph-builder/bin/buildProduction --root . --outroot production-build/ index.html.template
```

That's all for this tutorial. You've now learned to use Lithium UI and existing OS tools for creating a basic app. [Next tutorial](Tutorial-2-Event-Handling) is about event handling.
