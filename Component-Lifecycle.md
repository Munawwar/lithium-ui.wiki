Here is a rough skeleton of all the overridable methods of a component:
```js
var MyComponent = Li.component('my-component', Li.Component, {
   afterExtend: function (prototype) {
      /* In here you can load template using Li.findTemplate() and add it to the prototype.
       * E.g. Li.Component automatically loads template from script elements with id=<component-name>-outer
       * and id=<component>-inner and then adds/overrides them into the prototype of the component class.
       * Check components/Modal.js for another example. */
      this.super(arguments); //Call base class's afterExtend as well.
   },
   
   makeConfigFromView: function (el, config) {
       /* One can do some special handling of attributes from component element (like <my-component
        * somespecialattribute="blah"></my-component>) into a config that will be passed to the constructor.
        * E.g. Li.Component has special handling for class and style attributes.
        * 
        * Also one can verify child elements. E.g. a Li.TabStrip component verifies whether
        * all children are button elements, else throws an error.
        * Of course, it is extremely rare that one needs to touch this method. */
       return this.super(arguments);
   },

   constructor: function (config) {
       this.super(arguments); // this calls base class constructor (which in turn calls
       //this.set() method) and also renders this component in-memory.
       
       // Add event listeners here. The component has been rendered in-memory at this point.
       // So you can even do a this.el.querySelector(). Also remember the useful this.on() and
       // Li.on() methods :)
   },

   // It is generally recommended to handle configs in this method than in the constructor.
   // (Since constructor will only be called once, and many a times, we need to set states
   // even after construction.)
   set: function (config) {
       return this.super(arguments);
   },

   //This method is called before attaching component's DOM elements to document.
   attach: function (target, childIndex) {
       //Do something before attaching.
       this.super(arguments); //add component to document
       //Do something after attaching.
   }
});
```

### Where to go from here?

Check some pre-written components at [tree/master/components](https://github.com/Munawwar/lithium-ui/tree/master/components).