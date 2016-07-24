LUI is more like a library built on top of KO. However KO itself couldn't be integrated into the library since a component cannot know when it has been rendered (Have a look at [this KO issue](https://github.com/knockout/knockout/issues/1533)).

#### Better Components (Conventions over configuration)
KnockoutJS doesn't enforce standard conventions to write view-models or components (for example like React JS's React.createClass). Having a convention is important to manage larger projects.

LUI, in addition to providing a templating/binding engine, also gives a thin base class (or base "view model") to work with. There is tighter integration between view model (LUI calls them "components") and template engine which makes it easier and cleaner to write UI so you can concentrate on your app logic.

One example of "simplifying things for devs" is removing the need to explicitly pass data to the templating engine. An instance of a component will automatically pass itself as data for the template during render.

Another example is the ability to reference a child component that was created by the templating engine from within the instance of it's parent component (using a special "ref" attribute).
```html
<lui-button ref="myBtn"></lui-button>
```
Now the parent component instance can access the button instance as `this.myBtn` within it. The parent can use the API of the child component now if needed.

#### One-way binding
One-way binding puts **you** in control of event handling and thus makes code easier to understand and easier to maintain. Libraries like ReactJS (from Facebook) advocates one-way binding.

#### Template inheritance and new template binding
With KO, template binding takes an id to a script tag that would contain the template markup. With LUI, the same is the default behavior of Li.Component but the template binding instead takes an instance of Li.Template. The core templating engine doesn't fetch the template on it's own, rather the component is responsible for fetching the template.

This gives ability to write an "abstract template" (or "abstract component"), which can be reused by one or more derived components. All they have to do is to "fill in the blanks" (i.e parts of the base component's template must be defined or overridden by a derived component). For example, have a look at the template for Li.Component:
```html
<script type="text/html" id="lui-component-outer">
    <div>
        <!-- ko template: innerTpl --><!-- /ko -->
    </div>
</script>
```
Any component inheriting Li.Component don't need to define the wrapper div (it is common for a large number of components in an app to inherit Li.Component or Li.Box). Rather the derived component, only needs to define innerTpl.
```html
<script type="text/html" id="web-myComponent-inner">
    <label>Note the id attribute convention.</label>
</script>
```
Li.Component by default has code that would search for the inner template (by searching for script tag with id = "&lt;derived class name&gt;-inner") and the template engine would place the inner template at the innerTpl template binding to create the final template.

Think of how advantageous this feature would be when say creating a base class for a "window" component.
```html
<script type="text/html" id="li-modal-outer">
    <div>
        <div class="modal-header">
            <!-- ko template: headerTpl --><!-- /ko -->
        </div>
        <div class="modal-content">
            <!-- ko template: innerTpl --><!-- /ko -->
        </div>
    </div>
</script>
```
Then you could add the JS for managing window positioning etc, without having to rewrite the wrapper for each derived classes or each instance. Of course alternatively one could have done this with DOM, but this is more expressive and simpler.

#### NodeJS testing.
LUI component architecture is designed in a way that makes it possible to render components into `DocumentFragment`s. As long as a component developer doesn't use browser render-engine-only APIs like CSSOM (element.clientHeight, element.offsetTop, getComputedStyle() etc), component can be rendered into a DOM structure using jsdom, jquery-node and [systemjs-emulator](https://github.com/Munawwar/lithium-ui/blob/master/test/setup.js). This can help in writing unit tests to test markup of components, without having to use full rendering engines like PhantomJS.

EDIT: Things have changed since I wrote this. It is possible now to write node unit tests with KO without PhantomJS.

#### Event handling
LUI allows multiple components to add events listeners on root (or any) element of another component. This is useful in some cases for form field components and composite components. One would add event listeners as an anonymous function from JS with `this.on({..})` or `component.on(..)`.

#### Component after-render event
I previously mentioned about KO's lack of afterRender event for component. With LUI, one can control what happens before the render and/or after render, by simply [overriding](https://en.wikipedia.org/wiki/Method_overriding) the `render` method of Li.Component.