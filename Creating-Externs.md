## Why do we need externs?

When a ClojureScript project uses external JS libraries, the external
references to those libraries will be munged when compiling in
Advanced Optimizations mode.  This is the result of the Google Closure
compiler aggressively renaming all unexported symbols. [details here]

```
(CLJS code) -----------> (Closure-safe JS Code) ------------> (Optimized JS)
                 |                ^                   |
                CLJS              |         Google Closure Compiler
              Compiler            |            (Advanced Mode)
                                  | 
                                  |
                 Any external library symbols used here
                will be munged in the optimized JS unless
                  they are defined in an externs file.
```

Since the majority of Javascript libraries do not follow Google
Closure's coding standards for advanced optimization, they cannot
simply be fed into the Google Closure compiler.  Thus, the compiler
allows for an externs file describing which external symbols are not
to be touched during optimization.

## What are externs exactly?

An externs file is a normal Javascript file that only contains
functions and variable *declarations*.  Declared functions have empty
bodies.  Declared variables can be `var` statements without
assignment, or can be an object containing other variables and
functions.

```js
function hello() {}
var world;
var nested = {
   foo: {},
   bar: function() {}
};
```

The function and variable declarations can contain optional
[annotations] in the form of JSDoc comment tags.  This is mainly
useful for us to tell Google Closure which functions are constructors
for defining types, and if a variable is of a specific type.

```js
/** @interface */
function Foo() {}
Foo.prototype.bar = function() {};
```

```js
/** @type {!Foo} */
var foo;
```

## Document the extern creation process

It is useful to document the method you use to create the externs so that others will be able to update the extern if necessary. A good place for the documentation is the extern file itself.

Here are two examples:

- [react-grid-layout extern](https://github.com/cljsjs/packages/blob/master/react-grid-layout/resources/cljsjs/react-grid-layout/common/react-grid-layout.ext.js
) created using generator
- [bcrypt extern](https://github.com/cljsjs/packages/blob/master/bcrypt/resources/cljsjs/bcrypt/common/bcrypt.ext.js) from upstream project but modified
- [moment extern](https://github.com/cljsjs/packages/blob/2015d0801a97ff11cedcb99807edcaa99c1050e0/moment/resources/cljsjs/common/moment.ext.js#L254) is good example of auto generated and manually written parts

## Examples

- [chance externs](https://github.com/cljsjs/packages/blob/master/chance/resources/cljsjs/common/chance.ext.js)
- [csv externs](https://github.com/cljsjs/packages/blob/master/csv/resources/cljsjs/common/csv.ext.js)
- [d3 externs](https://github.com/cljsjs/packages/blob/master/d3/resources/cljsjs/d3/common/d3.ext.js)
- [firebase externs](https://github.com/cljsjs/packages/blob/master/firebase/resources/cljsjs/common/firebase.ext.js)
- [hammer externs](https://github.com/cljsjs/packages/blob/master/hammer/resources/cljsjs/common/hammer.ext.js)
- [jquery 2 externs](https://github.com/cljsjs/packages/blob/master/jquery_2/resources/cljsjs/common/jquery.ext.js)
- [moment externs](https://github.com/cljsjs/packages/blob/master/moment/resources/cljsjs/common/moment.ext.js)
- [openlayers externs](https://github.com/cljsjs/packages/blob/master/openlayers/resources/cljsjs/common/openlayers.ext.js)
- [pikaday externs](https://github.com/cljsjs/packages/blob/master/pikaday/resources/cljsjs/common/pikaday.ext.js)
- [react externs](https://github.com/cljsjs/packages/blob/master/react/resources/cljsjs/react/common/react.ext.js)

## Extra Resources

- [Using Javascript libraries in ClojureScript(A thorough guide to ClojureScript compilation, include externs)](http://lukevanderhart.com/2011/09/30/using-javascript-and-clojurescript.html)
- [Advanced Compilation and Externs](https://developers.google.com/closure/compiler/docs/api-tutorial3#externs)
- [Annotating Javascript for the Closure Compiler](https://developers.google.com/closure/compiler/docs/js-for-compiler)
- [Externs for Common Libraries](https://github.com/google/closure-compiler/wiki/Externs-For-Common-Libraries)

## Extern Generators

- [Generator written in ClojureScript](https://github.com/jmmk/javascript-externs-generator) (recommended)
- [Generate externs automatically](http://www.dotnetwise.com/Code/Externs/index.html)

## Tricks

If externs generated are empty:

```js
var Plyr = function () {};
```

It is possible that it is possible to generate externs from the object instance, instead of the class instead. Instantiate object in console and try generating externs for that instead. Open browser dev console, select `sandbox` frame and evaluate e.g. `PlyrFoo = new Plyr("#player");`. Then you might be able to generate externs:

```js
var PlyrFoo = {
  "captions": {
    "active": {},
    "currentTrack": {}
  },
  ...
};
```

## Open Questions

- How are some of the cljsjs package externs generated with so many annotations?
- Is there a way we can automate the testing externs to some extent?

[details here]:https://developers.google.com/closure/compiler/docs/api-tutorial3#externs
[annotations]:https://developers.google.com/closure/compiler/docs/js-for-compiler