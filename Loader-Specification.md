# DEPRECATED!!!

see [http://webpack.github.io/docs/loaders.html](http://webpack.github.io/docs/loaders.html)!

# Loader Specification

## require syntax

``` javascript
require("./file.js"); // no loader used
require("loaderA!./file.js"); // "loaderA" is used
require("loader3!loader2!first-loader!./file.js"); 
     // file.js is process by first-loader, loader2 and loader3 in this order
require("./file.jade"); // some configured extensions automatically use loaders
require("!./file.jade"); // this can be overwritten by a leading "!"
require("./myloader!loaderA/folder/abc!./file.js"); // files and folders possible
```

with webpack 0.8 queries are added:

``` javascript
require("loaderA?query!./file.js?another-query");
```

Queries can be any string not containing `!`. They are passed to the loader.

## resolve

loader "xyz" resolve to the package: (in this order)

* `xyz-vendor-web-loader`
* `xyz-vendor-loader`
* `xyz-web-loader`
* `xyz-loader`
* `xyz`

And "./abc" as loader resolve to the file: (in this order) 

* `abc.vendor-web-loader.js`
* `abc.vendor-loader.js`
* `abc.web-loader.js`
* `abc.loader.js`
* `abc.js`
* `abc`

`package.json` can contain a field `loader` which overwrites the used file in a package. Elsewise `index` is used and resolved like a file (above "./index")

vendor is a module system specific name, in example `webpack` for webpack.

## loader module

A loader module MUST export a function (called loader function).

The loader function will be called by the module system with one or more arguments. The module system provides a this context to the loader function with additional data.

<table>

<tr>
<td><code>this.request</code> string</td>
<td>required</td>
<td>the resolved request which results in querying the loader</td>
</tr>

<tr>
<td><code>this.async</code> function()</td>
<td>required</td>
<td>call it if you offer a asynchron behavior in your loader. It returns a function if the module system supports this. Call the function with (err, arg1, arg2, ...) if you are done. Fallback to synchron behavior if it returns <code>null</code>, <code>false</code> or <code>undefined</code>.</td>
</tr>

<tr>
<td><code>this.callback</code> function()</td>
<td>required</td>
<td>use this function to return multiple return values from your loader. Call it with (err, arg1, arg2, ...).</td>
</tr>

<tr>
<td><code>this.options</code> object</td>
<td>required</td>
<td>options of the module system. A loader may claim a member of options for own options.</td>
</tr>

<tr>
<td><code>this.context</code> string</td>
<td>optional</td>
<td>The path from which this request comes from. Can be used for more resolving.</td>
</tr>

<tr>
<td><code>this.web</code> boolean</td>
<td>optional</td>
<td><code>true</code>, if target is a browser</td>
</tr>

<tr>
<td><code>this.filenames</code> string[]</td>
<td>optional</td>
<td>the files providing the content of the arguments to the loader</td>
</tr>

<tr>
<td><code>this.query</code> string</td>
<td>optional</td>
<td>the query passed for this loader</td>
</tr>

<tr>
<td><code>this.resourceQuery</code> string</td>
<td>optional</td>
<td>the query passed for the resource</td>
</tr>

<tr>
<td><code>this.debug</code> boolean</td>
<td>optional</td>
<td><code>true</code>, if loader should emit debug info</td>
</tr>

<tr>
<td><code>this.minimize</code> boolean</td>
<td>optional</td>
<td><code>true</code>, if loader should minimize its output (except javascript)</td>
</tr>

<tr>
<td><code>this.resolve</code> function(context, path, callback)</td>
<td>optional</td>
<td>resolves a path in a context and callback is called with (err, absoluteFilename)</td>
</tr>

<tr>
<td><code>this.values</code></td>
<td>optional</td>
<td>A loader may write an array into this member which contains the result of execution of its returning javascript code.</td>
</tr>

<tr>
<td><code>this.inputValues</code> array</td>
<td>optional</td>
<td>if set it contains the <code>this.values</code> of the last loader. Item X should equal to <code>this.exec(argX)</code>, but a loader can use it for performance reasons.</td>
</tr>

<tr>
<td><code>this.exec</code> function(code, filenameOfCode)</td>
<td>optional</td>
<td>Executes javascript code like a module and returns the exports.</td>
</tr>

<tr>
<td><code>this.buffers</code> Buffer[]</td>
<td>optional</td>
<td>The arguments of the loader as <code>Buffer</code>s. This is useful if the file is not a text file.</td>
</tr>

<tr>
<td><code>this.emitFile</code> function(filename, content)</td>
<td>optional</td>
<td>Emits a file to the output. <code>content</code> may be a Buffer or a string, which is emitted as utf-8.</td>
</tr>

<tr>
<td><code>this.cacheable</code> function(flag = true)</td>
<td>optional</td>
<td>Flag the output of the loader as cacheable (or not cachable). Loader must call this.dependency() if it has more dependencies that its arguments.</td>
</tr>

<tr>
<td><code>this.dependency</code> function(filename)</td>
<td>optional</td>
<td>Add a dependency. If the loader is cacheable the cached version will not longer be used if the dependency has changed (timestamp). Additionally it's required for watch mode.</td>
</tr>

<tr>
<td><code>this.clearDependencies</code> function()</td>
<td>optional</td>
<td>Removes all dependencies from the loader, including arguments.</td>
</tr>

<tr>
<td><code>this.loaderType</code> string</td>
<td>optional</td>
<td>"loader", "preLoader", or "postLoader". The type of the current loader.</td>
</tr>

<tr>
<td><code>this.currentLoaders</code> string[]</td>
<td>optional</td>
<td>The list of loaders of the current loader type.</td>
</tr>

<tr>
<td><code>this.loaderIndex</code> number</td>
<td>optional</td>
<td>The index of the loader currently executed.</td>
</tr>

<tr>
<td><code>this.loaders</code> string[]</td>
<td>optional</td>
<td>The list of loaderss which are applied to the current file.</td>
</tr>

<tr>
<td><code>this.preLoaders</code> string[]</td>
<td>optional</td>
<td>The list of preLoaders which are applied to the current file.</td>
</tr>

<tr>
<td><code>this.postLoaders</code> string[]</td>
<td>optional</td>
<td>The list of postLoaders which are applied to the current file.</td>
</tr>

<tr>
<td>more</td>
<td>optional</td>
<td>A module system may provide more members</td>
</tr>

</table>

## loader options

Beside the loader function, a loader can export options to the module system.

``` javascript
module.exports = function(...) { ... };
module.exports.option1 = value1;
module.exports.option2 = value2;
```

### `separable`

(Boolean) default = false

Flag a loader as separable. This means it can run separate from the module system and other loaders. I. e. in a separate process. A module system may do this for performance reasons.

### `separableIfResolve`

(Boolean default = false

Like `separable` but only valid if resolving is allowed in separate process.