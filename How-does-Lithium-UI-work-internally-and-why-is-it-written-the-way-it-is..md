Basics first 
------------
These are the stuff I learnt maintaining a huge JS app (like 900+ JS files) at work:

- Why components? The most valuable part of an SPA UI library/framework for an app of that size is componentization. Yes, be it React or LUI, modularizing the view into manageable parts prevents the app from being an unmaintainable entangled hairball. A component instance manages a rectangular region of the view. It should be easy to figure out what UI-related code is placed where just by looking at the view.

- Why Templates? We specifically used ExtJS 3 for the app I mentioned. However newbies take much more time getting used to Ext's view (which is all defined through plain JS objects). Esp when it comes to CSS styling, one *must* be able to visualize (in their head) how the rendered/generated markup and style will look like, by looking at the view defined in JS (else one will spend lots of time trying to figure out using dev tools). So when designing LUI I realized it is way easier for a beginner to understand HTML (or something close to HTML) rather than something entirely new. Also sticking to HTML helps in translation (using data-i18n attributes as used by [assetgraph-builder](https://github.com/assetgraph/assetgraph-builder/)).

Goals that LUI tries to achieve
-------------------------------
LUI data binding, change detection (and LUI in general) is a trade-off between several seemingly conflicting goals:

1. Maximize convenience.
2. Maximize performance.
3. Do #1 and #2, but also ensure that users knows about performance side-effects.
4. Ensure changes done to the view are predictable.

So why didn't I use KnockoutJS/EmberJS?
-------------------------------
Several reasons:

1. Not so impressive component architecture. (EmberJS has certainly improved since then though).
2. Two-way binding is a headache to debug. Also it is mostly redundant (since the state is accessible through the DOM input field/whatever).
3. Could not integrate KO with the better component architecture of LUI.

So how does LUI manage updates to templates?
-------------------------------
There were several ways to implement change detection. Have a look at [this article](http://teropa.info/blog/2015/03/02/change-and-its-detection-in-javascript-frameworks.html) on how several known frameworks manage change detection.

I believe a DOM/virtual DOM diff-patch is the heaviest of the approaches from among them. DOM/vDOM diff-patch libraries are only performant when used along with asynchronous rendering. And async rendering brings [other "gotcha"s](LUI-vs-React). And that, combined with a virtual DOM implementation, brings more of a learning curve for a newbie, compared to manipulating the DOM synchronously.
Since I was/am concerned of performance, and wanted the change reflected immediately/synchronously (since it is more predictable and compatible with vast number of JS/jQuery/DOM libraries), I wanted to choose the approach that gives both convenience and performance to developers.

The most performant way to manage change detection is to provide the developer with a proxy for changing a state/data. This means, one should update a state through the proxy rather than directly changing the state, and thus, the library can detect and intercept any change done to the state. This is done by using Li.Observable(). Plus, a strict templating syntax is a must, to know what data changed which element. This way, since the library knows exactly 1. what the changes to the data are, 2. the element to change and 3. how to change the element; the update to the view can be done very fast (O(1) time-complexity operation). This is a concept inspired from KnockoutJS.

There is, however, one case where the library cannot use the same approach for change detection - If one uses a foreach binding using a slice()ed/filter()ed observable array (e.g. `foreach: list().slice(2)`), and then updates the array (e.g. `list.unshift(1)`) then the only way to detect the change is by evaluating the binding (which can be any arbitrary JS), doing a diff between the result and the previous data array and then applying the changes to the view. (This is done in O(N) time using a [simple algorithm](https://gist.github.com/Munawwar/bb444b7d8e140e44be5584dbc17497b7)).