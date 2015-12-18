### Plan for LUI 2
- Use setters/getters for observing properties instead of Li.Observable().
  
  For Arrays, either use ES6 Proxy or setters/getters for each index. Proxy is x100 times slower than normal access whereas setters/getters are almost equal in performance to normal access. (Downside of setter/getters are 1. Setting an index beyond length of array through [] operator won't be detected. 2. `array.length = n` trick cannot be detected either. However both of these are fringe cases that could be ignored.)

- Move away from KO's data-bind syntax an instead use [this proposal](https://github.com/Munawwar/lithium-ui/issues/2). A script that can convert LUI 1 templates to that syntax is possible.
  
  Alternative to assetgraph's i18n syntax will have to be thought of as well.