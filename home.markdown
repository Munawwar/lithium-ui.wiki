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

1.  This is how easy it would be to create UI:

```html
<body class="vflex">
  <x-lui-box class="app-view flex hflex">
    <div class="sidebar">Sidebar</div>
    <div class="flex">
       Main content
       <br/>
       <x-lui-button>Click me</x-lui-button>
    </div>
  </x-lui-box>
</body>
```

Tutorial
------
1. [Hello world](Tutorial-1-Hello-World)
2. [Writing components](Tutorial-2-Write-a-Component)
