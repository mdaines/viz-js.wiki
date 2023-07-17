This page describes the API for the most recent release of Viz.js.

# Module: `@viz-js/viz` (3.1.0)

## `instance()`

Returns a `Promise` that resolves to a new instance of `Viz`.

## `graphvizVersion`

A string indicating the version of Graphviz used for this build of Viz.js.

## `engines`

An array of strings indicating the supported Graphviz layout engines.

## `formats`

An array of strings indicating the supported Graphviz output formats.

## Class: `Viz`

### `render(src[, options])`

* `src: string`: the graph to render in DOT format
* `options.format: string`: the output format to render (default is "dot")
* `options.engine: string`: the engine to use for graph layout (default is "dot")
* `options.yInvert: boolean`: invert y coordinates in output (default is false)

Returns an object with the result of rendering:

* `status: "success" | "failure"`: string indicating whether rendering succeeded or failed
* `output: string | undefined`: the rendered output, or undefined if rendering failed
* `errors: Array<{ level?: "error" | "warning", message: string }>`: an array of error message objects

### `renderString(src[, options])`

* `src: string`: the graph to render in DOT format

Returns a string with the output of rendering. If rendering failed, throws an error. This accepts the same options as `viz.render`.

### `renderSVGElement(src[, options])`

* `src: string`: the graph to render in DOT format

Convenience method that parses the output and returns an SVG element that can be inserted into the document. This accepts the same options as `viz.render`, except that the `format` option is always `"svg"`.

### `renderJSON(src[, options])`

* `src: string`: the graph to render in DOT format

Convenience method that parses the output and returns a JSON object. This accepts the same options as `viz.render`, except that the `format` option is always `"json"`.

### `graphvizVersion`

A string indicating the version of Graphviz used for this build of Viz.js.

### `engines`

An array of strings indicating the supported Graphviz layout engines.

### `formats`

An array of strings indicating the supported Graphviz output formats.
