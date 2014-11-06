Yet another UI library? Why?
------

Short answer: Because this is awesome.

Long Answer:

At work I've been using ExtJS 3 for a long time. I liked their component architecture which is great for creating UI on-the-fly. However Ext3 is old and not using modern HTML5 features.

I looked into KnockoutJS and like their templating syntax. However KO is a library, not a framework. I've recognized some added benefits of combining a templating engine such as that of KOs with a component architecture as that of Exts to make a more integrated tool.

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
  <div class="app-view flex hflex">
    <div class="sidebar">Sidebar</div>
    <div class="flex">
       Main content
       <br/>
       <x-lui-button>Click me</x-lui-button>
    </div>
  </div>
</body>
```

Tutorial
------
1. [Hello world](Tutorial-1-Hello-World)
2. [Writing components](Tutorial-2-Write-a-Component)
3. [Data-Binding](Tutorial-3-Data-Binding)