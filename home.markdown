Yet another UI library? Why?
------

Short answer: Because this is awesome.

Long Answer:

At work I've been using ExtJS 3 for a long time. I liked their component architecture which is great for creating UI on-the-fly. However Ext3 is old and not using modern HTML5 features.

I looked into completely different technologies to see how they build UIs, example GTK+, .Net WPF and [Kivy](http://kivy.org/). Of which I liked GTK+ layout system, WPFs XAML and it's expressive UI building syntax and Kivy with their KV language for similar purpose. These speed up development a lot and that's when I realized that the JS and HTML world is lacking stuff like these.
Parallelly I developed [Htmlizer](https://github.com/Munawwar/Htmlizer/) that uses KnockoutJS-ish template syntax.

This UI library is a combination of ideas that I picked from the above mentioned libraries with a JS,HTML twist.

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
Include jQuery. Optionally add Bootstrap's CSS. Then include all the files in Lui/core, Lui/lib and Lui/ui/Button.js.
First create a component that extends Lui.Box to begin with your app's main viewport.
```
Lui.extend('web.AppView', Lui.Box, {});
```

Then write the index.html file.
```
<html>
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
</html>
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

Realize that the initialization is a 3 step process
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
2. The HTML view alternative looks nicer
3. We aren't doing anything "dynamic", so this isn't a good use case for doing it all in JS.

Hope that gives the feel of the power of LUI. More coming soon.
