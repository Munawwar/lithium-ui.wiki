Yet another UI library? Why?
------

Short answer: Because this is awesome.

Long Answer:

At work I've been using ExtJS 3 for a long time. I liked their component architecture which is great for creating UI on-the-fly. However Ext3 is old and not using modern HTML5 features.

I looked into completely different technologies to see how they build UIs, example GTK+, .Net WPF and [Kivy](http://kivy.org/). Of which I liked GTK+ layout system, WPFs XAML and it's expressive UI building syntax and Kivy with their KV language for similar purpose. These speed up development a lot and that's when I realized that the JS and HTML world is lacking stuff like these.

This UI library is a combination of ideas that I picked from the above mentioned libraries and a few more with a JS,HTML twist.

Design motivation
--------
Ext3 API is nice for creating components dynamically.
```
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
Include the following to the head tag of index.html:
```
<!-- Dependencies -->
<script src="jquery.js"></script>
<script src="lui/lib/lithium/src/lithium.js"></script>
<script src="lui/lib/lithium/src/lithium.observable.js"></script>
<script src="lib/lui/lib/Htmlizer/src/js-object-literal-parse.js"></script>
<script src="lib/lui/lib/Htmlizer/src/htmlizer.js"></script>

<!-- Optionally add Bootstrap CSS -->
<link rel="stylesheet" href="bootstrap.css">

<!-- First load Lithium UI templates synchronously. -->
<!-- Alternatively copy-paste the templates (which are actually script tags) to head -->
<script>
(function () {
    //Load before other JS files can load.

    //Load templates
    loadTemplate('lib/lui/ui/templates.html');

    //Synchronously load template files.
    function loadTemplate(path) {
        var xhr = new XMLHttpRequest();
        xhr.open('GET', path, false);
        xhr.send();
        document.querySelector('head').insertAdjacentHTML('beforeend', xhr.responseText);
    }
}());
</script>

<!-- Include Lithium UI core files -->
<link rel="stylesheet" href="/lib/lui/core/layout/flex.css">
<script src="lib/lui/core/lui.js"></script>
<script src="lib/lui/util/util.js"></script>
<script src="lib/lui/core/util/Template.js"></script>
<script src="lib/lui/core/Component.js"></script>
<script src="lib/lui/core/Box.js"></script>

<!-- Lithium UI component (The example here will be using Lui.Button) -->
<script src="lib/lui/ui/Button.js"></script>
```
Note: Using assetgraph-builder would make dependency management easier.

First create a component that extends Lui.Box to begin with your app's main viewport.
```
Lui.extend('web.AppView', Lui.Box, {});
```

Then write the body of the index.html file.
```
<body class="vflex">
  <x-web-appview class="flex hflex">
    <div class="sidebar">Sidebar</div>
    <div class="flex">
       Main content
       <br/>
       <x-lui-button>Click me</x-lui-button>
    </div>
  </x-web-appview>
</body>
```

Finally boot your app:
```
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

Tada!

Realize that the initialization is a 3 step process:

1. Make component configuration object from the static HTML markup.
2. Use the config to create instances of the components.
3. Render to document.

We could have avoided step 1 if we did everything in JS:
```
var component = new web.AppView({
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
```
But that doesn't look nice in this case for number of reasons:

1. Don't like entire views written in JS
2. The view written in HTML looks nicer
3. We aren't doing anything "dynamic", so this isn't a good use case for doing all of it in JS.

Hope that gives the feel of the power of LUI. More coming soon.
