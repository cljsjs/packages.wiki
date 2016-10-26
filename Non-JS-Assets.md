The `:foreign-libs` feature provided by Clojurescript does not have
any support for non-JavaScript files like CSS files and images.

Many JavaScript libraries depend on additional assets like CSS and
images.

Currently there is no predefined way to solve this problem. This page
is meant to document and discuss ongoing efforts in this area.

- A Boot-specific solution utilizing the fileset is documented in
  [boot-cljsjs #21](https://github.com/cljsjs/boot-cljsjs/issues/21)
  (fleshing this out into a Wiki page would be welcome).
- A similar approach has been discussed in the [Hoplon forum](http://hoplon.discoursehosting.net/t/how-do-i-include-the-css-from-a-cljsjs-package/443/4)
- An example, using `cljsjs/c3`.
  In `build.boot`:

    ```clojure
    (deftask build []
      (comp (sift :add-jar {'cljsjs/c3 #"^cljsjs/c3/common/c3.min.css$"})
            (cljs)))
    ```

    In `index.html`:

    ```html
    <link rel="stylesheet" type="text/css" href="cljsjs/c3/common/c3.min.css">
    ```

## `from-jars` task

A minimal layer over the `sift` task above intended to take full paths as arguments.

**WARNING** This will break as soon as multiple files from a single jar are imported. A fix is left as an exercise to the reader.

```clojure
(deftask from-jars
  "Import files from jars (e.g. CLJSJS) and move them to the desired location in the fileset."
  [i imports IMPORT #{[sym str str]} "Tuples describing imports: [jar-symbol path-in-jar target-path]"]
  (let [add-jar-args (into {} (for [[j p]   imports] [j (re-pattern (str "^" p "$"))]))
        move-args    (into {} (for [[_ p t] imports] [(re-pattern (str "^" p "$")) t]))]
    (sift :add-jar add-jar-args :move move-args)))

(task-options!
 from-jars {:imports #{['cljsjs/emojione
                        "cljsjs/emojione/common/sprites/emojione.sprites.svg"
                        "public/img/emojione.sprites.svg"]}})
```


## Importing using Less/Sass compiler

[less4clj](https://github.com/Deraen/less4clj) and [sass4clj](https://github.com/Deraen/sass4clj) can import files directly from classpath. This makes it easy to embed files from jar dependencies in CSS.

To find the correct file path check the build.boot file for packages or inspect the jar file, e.g. by opening the jar file in you local maven repo (`~/.m2/repo`) with archive file manager.

### Less

To inline the css file contents one can use `(inline)` import directive: http://lesscss.org/features/#import-directives-feature.

```less
@import (inline) "cljsjs/production/fixed-data-table.min.inc.css";
```

### Sass

Sass4clj will inline the css file contents if you do not include `.css` file extension in the import path. Including the file extension would result in css `@import` rule being written.

```sass
@import "cljsjs/production/fixed-data-table.min.inc";
```

## Ring middleware

To serve files so that you can refer to them from `script` tags or such, one can use 
[Ring-cljsjs](https://github.com/Deraen/ring-cljsjs)