Tutorial 1: Hello World
--------

### Dependencies

LUI depends on jQuery, [Lithium](https://github.com/Munawwar/Lithium) and [Htmlizer](https://github.com/Munawwar/htmlizer/).

LUI uses [assetgraph-builder](https://github.com/assetgraph/assetgraph-builder/) as the build tool and RequireJS, [require-css](https://github.com/guybedford/require-css) and [require-less](https://github.com/guybedford/require-less) for dependency management.

Create a index.html file. Create a boot.js file and add it as data-main attribute of require.js script tag:
```js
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
    loadTemplate(GETSTATICURL('lib/lui/ui/templates.html'));

    //Synchronously load template files.
    function loadTemplate(path) {
        var xhr = new XMLHttpRequest();
        xhr.open('GET', path, false);
        xhr.send();
        document.querySelector('head').insertAdjacentHTML('beforeend', xhr.responseText);
    }
}());

define([
    //Core libraries
    'jquery',

    //Bootstrap file - optional
    'css!lib/bootstrap.css',

    //Core Lui files
    'css!lib/lui/core/layout/flex.css',
    'lib/lui/core/Box',

    //Lui files used by this example.
    'lib/lui/ui/Button'

    //Your app files
], function($, Lui){
    //Here will be the application boot logic.
});
```

Lets now create a component that extends Lui.Box to begin with your app's main view. So create View.js with the following contents and add it to boot.js:
```js
define(['lib/lui/core/Box', 'app'], function (Lui) {
    app.View = Lui.extend('app.View', Lui.Box, {});
    return app;
});
```

app.js: 
```js
define(function () {
    var app = {}; //a real app would have much more here..but this is just an example.
    return app;
});
```

Modify boot.js:
```js
...
define([
    ...
    //Your app files
    'View'
], function ($, Lui, app) {
    //Here will be the application boot logic.
});
```

Then write the body of the index.html file.
```html
<body class="vflex">
  <x-app-view class="flex hflex">
    <div class="sidebar">Sidebar</div>
    <div class="flex">
       Main content
       <br/>
       <x-lui-button>Click me</x-lui-button>
    </div>
  </x-app-view>
</body>
```

Finally add the following to boot.js:
```js
$(document).ready(function () {
  //Parse App UI to give plain JavaScript Object configs.
  var componentConfigs = Lui.makeConfigFromView(document.body);

  //Create component instances
  var componentInstances = Lui.create(componentConfigs);

  //Render the UI
  document.body.removeChild(document.body.firstElementChild);
  Lui.render(document.body, componentInstances);
});
```

Now view index.html on a browser. Tada!

Note that the initialization of the UI is a 3 step process:

1. Make component configuration object from the static HTML markup.
2. Use the config to create instances of the components.
3. Render to document.

We could have avoided step 1 if we did everything in JS:
```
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
