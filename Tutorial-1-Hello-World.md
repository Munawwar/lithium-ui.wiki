Here you will learn how to begin writing an App with Lithium UI. It will also cover the tools that are used with a typical Lithium UI App.

### Dependencies

LUI depends on jQuery.

LUI uses [assetgraph-builder](https://github.com/assetgraph/assetgraph-builder/) as the build tool and SystemJS, [plugin-css](https://github.com/systemjs/plugin-css) and [systemjs-plugin-ko-tpl](https://github.com/Munawwar/systemjs-plugin-ko-tpl/) for dependency management.

For layout I use CSS3 flexbox helper classes from [core/layout/](https://github.com/Munawwar/lithium-ui/tree/master/core/layout) (which was copied over from [flex-helper](https://github.com/Munawwar/flex-helper)).

### Let's begin!

Create an index.html file and add system.js. Then configure SystemJS. Then create a boot.js file and import it using `System.import()` (in an separate inline script tag):
```html
<script type="text/javascript">
System.config({
    baseURL: '',
    paths: {
        jquery: 'lib/jquery.js',
        'css': 'lib/plugin-css.js',
        'tpl': 'lib/systemjs-plugin-ko-tpl.js'
    }
});
</script>
<script type="text/javascript">
System.import('./boot.js');
</script>
```

```js
//boot.js
define([
    //Your app files
    'app.js',
    
    //Core libraries
    'jquery',

    //Lui files used by this example.
    'lib/lui/core/Box.js',
    'lib/lui/ui/Button.js',
    'lib/lui/core/layout/flex.css!css', //CSS3 Flexbox helper. Useful for layout
    'lib/lui/core/layout/flex.js' //Fixes Chrome bugs
], function(app, $, Li) {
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

Then write the body of the index.html file.
```html
<body class="vbox">
    <div class="flex hbox">
        <div style="width: 80px; text-align: center; border-right: 1px solid grey;">Sidebar</div>
        <div class="flex" style="margin-left: 20px;">
            Main content
            <br/>
            <li-button>Click me</li-button>
        </div>
    </div>
</body>
```

Note that `<li-button>` is a Lithium UI Component. It will be constructed and instantiated by the template engine.

Finally add the following to the callback function of define() in boot.js:
```js
define([
...
], function(app, $, Li) {
    $(document).ready(function () {
        var df = document.createDocumentFragment();
        df.appendChild(document.body.firstElementChild);

        var template = new Li.Template(df);
        document.body.appendChild(template.toDocumentFragment({}));
    });
});
```

Explanation of what we did there in the application boot code:

1. Moved the template into a DocumentFragment and created an instance of Li.Template.
2. Rendered the template to document (passed an empty data object).

Now, it's time to view it on a browser. Here is how it looks:

![preview](images/tutorial-1-preview.png)

Finally you can make the production build with:
```
node_modules/assetgraph-builder/bin/buildProduction --root . --outroot production-build/ index.html
```

That's all for this tutorial. You've now learned to use Lithium UI and existing OS tools for creating a basic app. [Next tutorial](Tutorial-2-Write-a-Component) is about writing components to move view and logic to manageable modules.
