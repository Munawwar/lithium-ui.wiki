Fundamental difference in thinking
----------------------------------
React has been designed with the thought that "anything can change". That reflects in their approach: "Give us a hint (setState()) and we'll figure out what changed in the view & how to update it".

LUI assumes "data is constant and thus the view...until you tell me what needs to change & how".

Similarities
-----------
- Both libraries, assumes one-way data flow.
- Modularity: Both see everything in the view as components.

Advantages of React | Disadvantages of LUI
-------------------
- No need to make special data/state management proxies like Li.Observable(). However one should use React's setState() method every time a state needs to be changed.
- Supports server-side rendering. LUI runs on node.js with jsdom, but it is intended only for running tests (and not for serving web requests, since jsdom can be heavy).
- Animation needs to be done manually. LUI's view updates are synchronous. However frameworks like React/Vue.js, has extensions to make animation syntax much easier.

Debatable advantage/disadvantage
--------------------
- Much more flexibility on rendering a component compared to LUI since one can define it anyway as he/she wants it with JS. However readability is not as good as templates.
- ES6 is optional with LUI. Which is good or bad depending on who you ask.

Disadvantages of React | Advantages of LUI
----------------------
- Porting libraries that heavily use DOM APIs to React is harder than many other frameworks since the code must respect React's component lifecycle (else any DOM mutation done between renders will be undone and replaced in the next render update).<br>
On the other hand, LUI updates synchronously & has lesser lifecycle methods; so porting is easier. Also with LUI, if one has vanilla JS/jQuery code that is difficult to port, then one can leave it as is.


- Focus, text cursor and DOM selection handling is more involving (if not unreliable) - https://github.com/facebook/react/issues/1791.<br>
OTOH, LUI updates synchronously; so one can avoid such situations.


- Attaching event listeners on child components requires passing handlers (functions) through `props`, which then should be attached by the child. LUI provides API to easily attach events listener on root element of child components.

- LUI adds component type as a CSS class to root element of components to make styling easier out-of-the-box.

- Triggering a state change on a child component is harder than it needs to be. With LUI, one can call a child component's method, which in turn will change it's internal state. React encourages to use `props`, listen to componentWillReceiveProps() and then change the internal state. IMO calling a child's method is perfectly valid for parent-to-child communication. It is simpler.


- React's async rendering can visibly slow down a running animation (if it is using requestAnimationFrame())


- Unintentional complexity: One may need to use shouldComponentUpdate(), immutable data etc to improve performance.