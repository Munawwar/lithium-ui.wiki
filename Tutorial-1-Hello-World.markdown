Here you will learn how to begin writing an App with Lithium UI. It will also cover the tools that are used with a typical Lithium UI App.

### Dependencies

LUI depends on jQuery, [Lithium](https://github.com/Munawwar/Lithium) and [Htmlizer](https://github.com/Munawwar/htmlizer/).

LUI uses [assetgraph-builder](https://github.com/assetgraph/assetgraph-builder/) as the build tool and RequireJS, [require-css](https://github.com/guybedford/require-css) and [requirejs-tpl](https://github.com/One-com/requirejs-tpl) for dependency management.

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
            'tpl': 'lib/requirejs-tpl/lib/tpl'
        }
    }
});

require([
    //Core libraries
    'jquery',

    //Bootstrap CSS - optional
    'css!lib/bootstrap.css',
    'css!lib/bootstrap-theme.css',

    //Lui files used by this example.
    'css!lib/lui/core/layout/flex.css', //CSS3 Flexbox helper. Useful for layout
    'lib/lui/core/Box',
    'lib/lui/ui/Button',

    //Your app files
    'app'
], function($, _2, _3, _4, Lui, _6){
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

Then write the body of the index.html.template file.
```html
<body class="vflex">
    <div class="flex hflex">
        <div style="width: 80px; text-align: center; border-right: 1px solid grey;">Sidebar</div>
        <div class="flex" style="margin-left: 20px;">
            Main content
            <br/>
            <x-lui-button>Click me</x-lui-button>
        </div>
    </div>
</body>
```

Note that <x-lui-button> is a LUI Component. It will be constructed and instantiated by the template engine.

Finally add the following to the callback function of require() in boot.js:
```js
require([
...
], function($, _2, _3, Lui, _5, _6, app) {
    $(document).ready(function () {
        var df = document.createDocumentFragment();
        df.appendChild(document.body.firstElementChild);

        var template = new Lui.Template(df),
            view = new Lui.Template.View(template, {});
        document.body.appendChild(view.render());
    });
});
```

Explanation of what we did there in the application boot code:

1. Moved the template into a DocumentFragment and created an instance of Lui.Template.
2. Used template to create an instance of Lui.Template.View. (Template and View are separated so that a view can be created from a template when an instance of a component is created...more on that in future tutorials).
3. Rendered the view instance to document.

Now, it's time to build the index.html file and to view it on a browser:
```
node_modules/assetgraph-builder/bin/buildDevelopment --root . index.html.template
```

Tada! Here is how it looks:

![preview](images/tutorial-1-preview.png)

Finally you can make the production build with:
```
node_modules/assetgraph-builder/bin/buildDevelopment --root . index.html.template
node_modules/assetgraph-builder/bin/buildProduction --root . --outroot production-build/ index.html
```

That's all for this tutorial. You've now learned to use Lithium UI and existing OS tools for creating a basic app. [Next tutorial](Tutorial-2-Write-a-Component) is about writing components to move view and logic to manageable modules.
