Here a rough skeleton of all the overridable methods of a component:
```js
var MyComponent = Li.extend('my.component', Li.Component, {
   afterExtend: function (prototype) {
      //In here you can load template using Li.findTemplate() and add it to the prototype.
      Li.MyComponent.superclass.prototype.afterExtend.call(null, prototype); //Call base class afterExtend as well.
   },
   
   makeConfigFromView: function (el, config) {
       //One can convert attributes from component element (like <my-component
       //data-special="blah"></my-component> into a config that will be passed to the constructor
       //Also one can verify child elements. E.g. a Li.TabStrip component verifies whether
       //all children are button elements, else throws an error.
   },

   constructor: function (config) {
       this.super(arguments);
       // Add event listeners here. The component has been rendered in-memory at this point. So
       // you can even do a this.el.querySelector().
       // Also remember the use full Li.on() method :)
   },

   //This method is called before attaching DOM element to document.
   render: function () {
       //Do something before attaching.
       this.super(arguments);
       //Do something after attaching.
   }
});
```