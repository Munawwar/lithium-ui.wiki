#### Convention
KnockoutJS didn't came up with standard convention to write view-models or components (for example like React JS's React.createClass). Having a convention is important to manage larger projects.

LUI, in addition to providing a templating/binding engine, also gives a thin base class (or base "view model") to work with. There is tighter integration between view model (LUI calls them "components") and template engine which makes it easier and cleaner to write UI so you can concentrate on your app logic.

One example of "simplifying things for devs" is removing the need to explicitly pass data to the templating engine. An instance of a component will automatically pass itself to the template during render.

Another example is the ability to reference a child component that was created by the templating engine from within the instance of it's parent component (using a special "ref" attribute).
```html
<lui-button ref="myBtn"></lui-button>
```
Now the parent component instance can access the button instance as `this.myBtn` within it. The parent can use the API of the child component now if needed.

#### One-way binding
One-way binding puts **you** in control of event handling and updating. Libraries like ReactJS (from Facebook) advocates one-way binding and mentions that it makes code more easier to understand and easier to maintain.

#### New template binding (template inheritance and nodejs testability)
With KO, a template binding finds the template using an id to it's script tag. With LUI, the same is the default behavior but can be overridden. The template binding takes an instance of a Lui.Template. The core templating engine doesn't fetch the template on it's own, rather the component is responsible for fetching the template. This gives two advantages

1. Flexibility: The web app can decide how to load templates. By default, it fetches script tags that have id as &lt;component type&gt;-outer and &lt;component type&gt;-inner. This can be overridden and can be useful for unit testing through node.js.
2. Inheriting parts of a template: This can be used by components to inherit the base component's template.
When used wisely, one can write an "abstract component". i.e parts of the template must be defined or overridden by a derived component.

This can be utilized by a derived component to reuse parts of the base component's template.
For example, the following is the template for Lui.Component:
```html
<script type="text/html" data-outer="Lui.Component">
    <div data-bind="attr: {id: id, data-type: type, class: getCssClass(), style: style}">
        <!-- ko template: innerTpl --><!-- /ko -->
    </div>
</script>
```
Any component inheriting Lui.Component don't need to rewrite the wrapper div that would be common for many components of an app. Rather the derived component, only needs to define innerTpl.
```html
<script type="text/html" id="web-myComponent-inner">
    <label>Note the id attribute convention.</label>
</script>
```
Lui.Component by default has code that would search for the inner template (by searching for script tag with id = "&lt;derived class name&gt;-inner") and the template engine would place the inner template at the innerTpl template binding to create the final template.

Think of how advantageous this feature would be when say creating a base class for a "window" component.
```html
<script type="text/html" data-outer="web.Window">
    <div data-bind="attr: {id: id, data-type: type, class: getCssClass(), style: style}">
        <div class="body"><!-- ko template: innerTpl --><!-- /ko --></div>
        <div class="footer"><!-- ko template: buttonsTpl --><!-- /ko --></div>
    </div>
</script>
```
Then you could add the JS for managing window positioning etc, without having to rewrite the wrapper for each derived classes or each instance. Ofcourse alternatively you could have done this with DOM, but this is more expressive and simpler.

#### Render to DocumentFragment - Makes markup testing a lot easier with NodeJS.
~~LUI component architecture is designed in a way that makes it possible to render components into DocumentFragments. As long as a component developer doesn't use browser render engine specific
APIs like CSSOM, element.clientHeight, element.offsetTop etc, component can be rendered into a DOM structure using jsdom and nodejs. This can help in writing unit tests to test markup of components, without having to use full render engines like PhantomJS.~~

At the moment components cannot be rendered in NodeJS, however the core templating engine works in NodeJS.
Note: The tests written for the templating engine itself uses this ability, and it has helped a lot in spotting regressions.

#### Event handling
LUI supports multiple events handlers on an element. One would add event listeners as an anonymous function from JS with `component.on(..)` method.

#### More control over component render
With LUI, one can control what happens before the render and/or after render, by simply overriding the `render` and `postRender` method of Lui.Component.
Or alternatively listen to the 'afterrender' event triggered by the component instance - `componentInstance.on({$afterRender': function () { /*code goes here*/ });`
(KO still [doesn't give an afterRender event for it's components](https://github.com/knockout/knockout/issues/1475)).
