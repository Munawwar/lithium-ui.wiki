# Custom tags for components
All component classes created gets it's own custom tag that is valid/recognizable inside LUI templates of another component.

The first string parameter sent to Li.extend() is used to form a name for the tag. E.g. if you do Li.extend('web.App'), the element that can be used within another template is `<web-app></web-app>`.

# config attribute

Using a custom tag is similar to creating a component instance using it's constructor. Also one can pass an object to the constructor through the `config` attribute.

Example: `<web-app config="param1: '1', param2: {subprop: 3}"></web-app>`
is equivalent to calling `new webApp({param1: '1', param2: {subprop: 3}});`, with the exception that the former is attached to a parent (because it is defined inside another component's template) and the latter isn't attached to a parent yet.