Advantages of React
-------------------
- No need to make special data/state management proxies like Li.Observable(). However one should use React's setState() method every time a state needs to be changed.
- Supports server-side rendering. LUI *can* run on nodejs with jsdom, but it is intended only for running tests (and not for serving requests, since jsdom can be heavy).

Advantages of React?
--------------------
- Much more flexibility on rendering a component compared to LUI since one can define it anyway as he/she wants it with JS. However it can take a toll on readability (and thus maintenance) of the code, so is it an advantage?
- Huge community, but does not always work well with the bigger JS community (See what I mean at the first point of "disadvantages" section below)

Disadvantages of React
----------------------
- Can't use most vanilla JS/jQuery libraries without porting it to React. Porting libraries that heavily use DOM APIs to React is harder than many other frameworks since the code must respect React's component lifecycle (else any DOM mutation done between renders will be undone and replaced in the next render update).
- Focus, text cursor and DOM selection handling is more involving (if not unreliable) - https://github.com/facebook/react/issues/1791
- Triggering a state change on a child component is harder than it needs to be. With LUI, one can call a child component's method, which in turn will change it's internal state. React encourages to use `props`, listen to componentDidUpdate() and then change the internal state. This is unnecessary IMO. React also supports calling methods on child components but calls it an ["uncommon way of communication"](https://facebook.github.io/react/tips/expose-component-functions.html). IMO calling a child's method is perfectly valid for parent-to-child communication. It is simpler and thus should be encouraged.
- React's async rendering can visibly slow down a running animation (if it is using requestAnimationFrame())
- Unintentional complexity: One may need to use shouldComponentUpdate(), immutable data etc to improve performance.
- Incompatible with standards like Web Components.