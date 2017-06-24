# Custom tags for components
All component classes created gets it's own custom tag that is valid/recognizable inside LUI templates of another component.

The first string parameter sent to Li.component() is used to form a name for the tag. E.g. if you do Li.component('web-app', ...), the element that can be used within another template is `<web-app></web-app>`.

# config attribute

Using a custom tag is similar to creating a component instance using it's constructor. Also one can pass an object to the constructor through the `config` attribute.

Example: `<web-app config="param1: '1', param2: {subprop: 3}"></web-app>`
is equivalent to calling `new webApp({param1: '1', param2: {subprop: 3}});`, with the exception that the former is attached to a parent (because it is defined inside another component's template) and the latter isn't attached to a parent yet.

# ref attribute

If you want to access (the instance of) a component created using a custom tag, from the parent component's JavaScript, then all you need to do is add a ref attribute with value as a variable name to the custom element. Then you can access that component from the parent using `this.variableName`.

Example, inside App.ko, if you declared a Select component, and also add a ref attribute:
```
...
   <li-select ref="genderSelect">
      <option>Male</option>
      <option>Female</option>
   </li-select>
...
```
then you can access the select component from App.js simply by doing `this.genderSelect`.

Also note that the reference is created on the immediate parent. If you use a component tag inside another component tag, but you want to access it from root, then you will have to add a "../" prefix (like going to parent directory).

In the following example:
```
<li-card ref="card">
   <li-select ref="genderSelect">
      <option>Male</option>
      <option>Female</option>
   </li-select>
</li-card>
```
genderSelect can be accessed only through `this.card.genderSelect`. But if you change that ref attribute to `ref="../genderSelect"`, then it can be accessed through `this.genderSelect`.