### Plan for LUI 2

(done) 1. Li.component('type-of-component', [baseClass=Li.Component], proto);
This reduces the feeling of inheritance. I want to discourage more than one level of inheritance, even though it is possible.

2. Observable syntax:
i. Keep same as is now
OR
ii. use mix of setters/getters and ES6 proxy (no IE support)

- detect simple objects and track them? i.e. Object.getPrototypeOf(x) === Object.prototype

(done) 3. Move from AMD to require(). Keep SystemJS dynamic loading (for IE debugging use make task to build with sourcemap).

4. Remove all "!plugin" suffixes from requires and map relevant file extensions by default to the plugins
(using SystemJS "meta" configuration property)

5. Use template tag instead of script tags.

-----
Other ideas
-----
6. Add 'event' binding like KO, that delegates events to root element.
Problem: How to add events to root element when inheriting?
7. Also start using super keyword?
8. use sass? stylus?
9. Simplify component on() and off() handling. How?

---------------------
Server-side rendering
---------------------
Prerequisites:
1. Make attributes, class and style properties in component using ES Proxy to control the root element.
2. Allow bindings attr, class and style that takes an object.
3. Make Li.Component root element use those bindings.
4. Remove this.outerTpl.firstElementChild adn $(this.el) from set() method, and instead use the proxies.

--
1. Use renderToString() - Htmlizer 2-like strategy. Since it is the fastest in performance.
2. DOM Transfer - In foreach loops, when replacing a component with a new one
- transfer view (and DOM nodes) from old component to new one.
Again observable detachment needed to prevent mem leak + DOMNode.liComponent ref needs to be replaced.
Also event listeners needs to be detached. (How to do that?)
3. Auto-detect SSR markup (on client-side) and use them rather than creating new nodes. This is to prevent "flash of content".
View creates element-by-element anyway. So, check if similar element already exists and sync/create it.


### Plan for LUI 3

- Move away from KO's data-bind syntax an instead use [this proposal](https://github.com/Munawwar/lithium-ui/issues/2). A script that can convert LUI 1 templates to that syntax is possible.
  
  Alternative to assetgraph's i18n syntax will have to be thought of as well.