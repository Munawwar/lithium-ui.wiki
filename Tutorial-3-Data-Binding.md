### Templating


A component's view can access any property of the component using KnockoutJS-ish binding syntax.

Lets add some properties to app.View component's constructor so that we can show them in the view:
```js
   this.groceryList = ['Apple', 'Orange'];
```

Now update the relavent section of View.html with the following:
```html
    ...
    <div class="hbox" style="margin-left: 20px;">
        <div data-bind="foreach: groceryList">
            <div data-bind="text: $data"></div>
        </div>
    </div>
    ...
```

Refresh the browser and you'd see the new view.

LUI templates supports KnockoutJS 3.2's text,attr,if,ifnot,foreach,html,css,style and with bindings on HTML elements and
containerless text,if,ifnot,foreach and with bindings. Also supports all the binding contexts as KO 3.2.

Read [Htmlizer documentation](https://github.com/Munawwar/htmlizer/tree/v1) or [KnockoutJS documentation](http://knockoutjs.com/documentation/introduction.html) for more details on the above mentioned bindings.

##### Notes
##### Note 1
template binding is little different with LUI. It is used as follows:
```html
<!-- ko template: somePropertyInComponent --><!-- ko -->
```
KO's template binding constructs the template using 'id' attribute on script tags.
But LUI's template engine doesn't constructs the template, rather it needs an instance of Li.Template as a property in the ViewModel (component).
This way of stitching templates helps in inheriting parts of a component's view as well.

##### Note 2
**Component custom elements does not allow data-bind attribute at the moment.** Components can be initialized through config parameter. Example: `<li-box config="something: 'yes'"></li-box>`. The config is passed to component's constructor.

### Observables

LUI helps in keeping view updated as your data changes using Observables. Modify the same line to:
```js
    this.groceryList = Li.Observable(['Apple', 'Orange']);
    /* alternatively use Li.ObservableArray(['Apple', 'Orange']) to be
       more specific about array type */
```

Now you can use push,pop,splice,shift,unshift,sort,reverse or remove method on the Observable and the observable **will automatically update the view**.
ObservableArray.count() method can be used to get the length of the array.

ObservableArray is used only on arrays. To make a primitive value (like string,number..) observable use Li.Observable() instead.

For plain objects, one needs to make each property of the object an Observable. Li.toObservable(obj) is a function that helps in the conversion.

Li.isObservable(o) can be used check whether an object is a LUI observable or not.

Next we move on to understanding a [Component's lifecycle](Component-Lifecycle).