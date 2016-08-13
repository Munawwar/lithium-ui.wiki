Basics first 
------------
These are the stuff I learnt maintaining a huge JS app (like 900+ JS files) at work:

- Why components? The most valuable part of an SPA UI library/framework for an app of that size is componentization. Yes, be it React or LUI, modularizing the view into manageable parts prevents the app from being an unmaintainable entangled hairball. A component instance manages a rectangular region of the view. It should be easy to figure out what UI-related code is placed where just by looking at the view.

- Why Templates? We specifically used ExtJS 3 for the app I mentioned. However newbies take much more time getting used to Ext's view (which is all defined through plain JS objects). Esp when it comes to CSS styling, one *must* be able to visualize (in their head) how the rendered/generated markup and style will look like, by looking at the view defined in JS (else one will spend lots of time trying to figure out using dev tools). So I realized it is way easier for a beginner to understand HTML (or something close to HTML) rather than something entirely new. Also sticking to HTML helps in translation (using data-i18n attributes as used by [assetgraph-builder](https://github.com/assetgraph/assetgraph-builder/)).

So why didn't I use KnockoutJS/EmberJS?
-------------------------------
Several reasons:

1. Not so impressive component architecture. (EmberJS has certainly improved since then though).
2. Two-way binding is a headache to debug.
3. Could not integrate KO with a better component architecture I wrote.

So how does LUI manage updated to templates?
-------------------------------
I was/am concerned of performance, so the most performant way to manage change detection is to provide the developer with a proxy for changing state/data. This means, one does updates etc on this proxy rather than directly changing the state, and thus, the library can detect and intercept any change done to the state. This is by using Li.Observable(). Plus, a strict templating syntax is a must, as well, to know what data changed which element. So..since the library knows exactly 1. the changed data, 2. the binding and 3. the element to change; the update to the view can be done very fast. This is a concept inspired from KnockoutJS. I guess Ember.js does (or used to) take this approach as well. 

There is however one case, which cannot use the same approach. If someone uses a foreach binding using a slice()ed/filter()ed observable array (e.g. `foreach: list().slice(2)`), then the only way to detect the change is by running the binding (which is JS), doing a diff with the previous data array and then applying the changes to the view. (This is done in O(N) time - for the CS guys).

However there are other ways to implement change detection. Have a look at [this article](http://teropa.info/blog/2015/03/02/change-and-its-detection-in-javascript-frameworks.html) on how several known frameworks manage change detection. I believe a DOM/virtual DOM diff-patch is the heaviest of the approaches from among them.