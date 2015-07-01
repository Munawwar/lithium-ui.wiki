#### Structure
KnockoutJS view-models could be plain function constructors. Whereas with LUI, in addition to providing a templating/binding engine, LUI gives a thin base class (or base "view model") to work with. There is tighter integration between view model (LUI calls them "components") and template engine which makes you write cleaner code and makes it easier to write your app logic.
(The idea of providing a minimal base class for components is also seen in ReactJS with their React.createClass).

One example of tight integration is removing the need to explicitly pass data to the templating engine. An instance of a component will automatically pass itself to the template during render.

Another example is the ability to reference a child component that was created by the templating engine from within the instance of it's parent component (using a special "ref" attribute).
```html
<lui-button ref="myBtn"></lui-button>
```
Now the parent component instance can access the button instance as `this.myBtn` within it. The parent can use the API of the child component as well.

#### One-way binding
LUI only supports one-way binding. Libraries like ReactJS (from Facebook) advocates one-way binding and mentions that it makes code more easier to understand and easier to maintain.

#### No ko.computed - one less thing to think about
An LUI binding keeps track of observables without the need for special functions like ko.computed. That is, all the observables called directly or indirectly (like if you use a function that in turn uses observables even deep in the call stack) by a template, will be tracked as dependency of the specific bindings.

Example taken from KO documentation:
```javascript
function AppViewModel() {
    this.firstName = ko.observable('Bob');
    this.lastName = ko.observable('Smith');
 
    this.fullName = ko.computed(function() {
        return this.firstName() + " " + this.lastName();
    }, this);
}
```
```html
The name is <span data-bind="text: fullName"></span>
```
With LUI the above example would be modified to:
```javascript

    this.getFullName = function() {
        return this.firstName() + " " + this.lastName();
    };
```
```html
The name is <span data-bind="text: getFullName()"></span>
```

However the advantage of ko.computed is that one can use it to track non-view related changes (like to change data by tracking changes to other data, without ever using it directly or indirectly in a view). But even though there may be use cases for data-to-data changes, I consider this to be outside the scope of a UI framework. It could be a library on its own.

#### Inheritance and the new template binding
With KO, a template binding finds the template using an id to it's script tag. With LUI, the template binding syntax takes an instance of a Lui.Template. The core templating engine doesn't fetch the template on it's own, rather the component is responsible for fetching the template. This gives two advantages

1. Flexibility: The web app can decide how to load templates. By default, it fetches script tags that have data-outer and data-inner attribute for the specific class type. This can be overridden.
2. Inheriting parts of a template: This can be used by components to inherit the base component's template.
When used wisely, one can make parts of a template changeable by a derived component, so that the derived component can reuse parts of the base component's template.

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
<script type="text/html" data-inner="web.myComponent">
    <label>Note data-inner.</label>
</script>
```
Lui.Component by default has code that would fetch the inner template using the derived class name and data-inner attributes of the script tag and the template engine would stitch the base template wrapper div with the inner template to create the final template.

Think of how advantageous this feature would be when say creating a base class for a "window" component.
```html
<script type="text/html" data-outer="web.Window">
    <div data-bind="attr: {id: id, data-type: type, class: getCssClass(), style: style}">
        <div class="body"><!-- ko template: innerTpl --><!-- /ko --></div>
        <div class="body"><!-- ko template: buttonsTpl --><!-- /ko --></div>
    </div>
</script>
```
Then you could add the JS for managing window positioning etc, without having to rewrite that for derived classes. Ofcourse alternatively you could have done this with DOM, but is DOM API this expressive in syntax (even with jQuery)?

#### Render to DocumentFragment - Makes markup testing a lot easier with NodeJS.
~~LUI component architecture is designed in a way that makes it possible to render components into DocumentFragments. As long as a component developer doesn't use browser render engine specific
APIs like CSSOM, element.clientHeight, element.offsetTop etc, component can be rendered into a DOM structure using jsdom and nodejs. This can help in writing unit tests to test markup of components, without having to use full render engines like PhantomJS.~~

At the moment components cannot be rendered in NodeJS, however the core templating engine works in NodeJS.
Note: The tests written for the templating engine itself uses this ability, and it has helped a lot in spotting regressions.

#### Event handling
A template for a button component in KO would look like this:
```html
<button data-bind="click: myClickHandler">Save</button>
```
Here:
  * hard-coded function name is added "API" for the consumer of the component to remember
  * how to attach multiple event handlers to one component from different parts of your app?

With LUI, one would add event listeners as an anonymous function with `component.on(..)` method.

#### More control over component render
LUI component framework gives good control over the render of the component. KO still [doesn't give an afterRender event for it's components](https://github.com/knockout/knockout/issues/1475).
With LUI, you can control what happens before the render and/or after render, by simply overriding the `render` and `postRender` method of Lui.Component.
Or alternatively listen to the 'afterrender' event triggered by the component instance - `componentInstance.on({$afterRender': function () { /*code goes here*/ });`