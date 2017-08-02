## Works

- React: works, externs are required due to: https://github.com/facebook/react/issues/9417

## Broken

- Lodash, Core-js and lots of others, fixed in master: https://github.com/google/closure-compiler/issues/2593
- Leaflet: Broken, UMD wrapper not detected: https://github.com/google/closure-compiler/issues/2586
- React-leaflet: Broken
  - Warning: Broken, uses `browser` field in `package.json`: https://github.com/google/closure-compiler/issues/2433 https://dev.clojure.org/jira/browse/CLJS-2289
     - Workaround: Manually edit the package.json file...
- Material-ui:
  - Bowser: Broken, UMD wrapper not detected: https://github.com/google/closure-compiler/issues/2586