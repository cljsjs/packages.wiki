## Works

- React: works, externs are required due to: https://github.com/facebook/react/issues/9417

## Broken

- Leaflet: Broken: https://github.com/google/closure-compiler/issues/2586
- React-leaflet: Broken
  - Warning: Broken, uses `browser` field in `package.json`: https://github.com/google/closure-compiler/issues/2433 https://dev.clojure.org/jira/browse/CLJS-2289
- Material-ui:
  - Bowser: Broken: https://github.com/google/closure-compiler/issues/2586