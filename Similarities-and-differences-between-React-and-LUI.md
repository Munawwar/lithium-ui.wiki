ReactJS is relatively newer UI library (compared to KO etc) written and maintained by Facebook.

Similarities:

1. Both React and Lithium UI realized the need for wrapping up your view into components and providing a base component API. Components splits view and view logic into smaller manageable units. As for component API, it is minimal, but it is necessary to agree on a common interface rather than each developer reinventing the wheel. 

   You will also see some similarities in the API of LUI component and React component: such as LUI set method <-> React setState method, LUI afterRender <-> React componentDidMount, LUI render <-> React render.

2. One-way binding: React and LUI thinks that one-way binding is easier to debug and understand compared to two-way binding.

3. Component and view are by definition tied together. The difference is React went all out and made JS and virtual DOM their only render language. LUI took the approach of giving templates access to all the properties and methods of the component (so no need to spend unnecessary effort thinking of what properties to pass to template etc) and used KnockoutJS-ish templating syntax.

Differences:

1. Observable vs Virtual DOM diff: LUI asks to convert changing data into Observables. Whereas React re-renders the view constantly & asynchronously, diffing the virtual DOM and applying the changes (if view has changed).

Ultimately use what works for you. I can tell you that all of the libraries mentioned here - LUI, KO and React - works well. If you use one you don't need to add the other to the same project.