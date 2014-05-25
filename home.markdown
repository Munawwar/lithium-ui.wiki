Yet another UI library? Why?
------

Short answer: Because this is awesome.

Long Answer:

At work I've been using ExtJS 3 for a long time. I liked their component architecture which is great for creating UI on-the-fly. However Ext3 is old and not using modern HTML5 features.

I looked into completely different technologies to see how they build UIs, example .Net WPF, [Kivy](http://kivy.org/) and GTK+Glade. Of which I liked WPFs XAML and it's expressive UI building syntax and Kivy with their KV language for similar purpose. These speed up development a lot and that's when I realized that the JS and HTML world is lacking stuff like these.

This UI library is a combination of ideas that I picked from the above mentioned libraries and a few more with a JS,HTML twist.

Design motivation
--------
Ext3 API is nice for creating components dynamically.
```js
Ext.create({
  xtype: 'container',
  cls: 'box',
  renderTo: '#id',
  items: [{
    xtype: 'button',
    text: 'Click here'
  }]
});
```

But most of our rendered markup is static and needs to be rendered only once. So instead of having to make the view completely in JS it would be nice to write it in HTML..ideally with a mix of vanilla HTML and something like [x-tags](http://www.x-tags.org/) for the components.

Lithium UI Example
------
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

Lets now create a component that extends Lui.Box to begin with your app's main view. So create AppView.js with the following contents and add it to boot.js:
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
    'app/View'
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

Hope that gives you the feel of LUI. More coming soon.
