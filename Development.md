**Notes on JS to TypeScript migration (2019-07-15):** Vivliostyle.js is going to change its type check system from Google Closure Compiler to TypeScript. See the [JS-to-TS migration milestone](https://github.com/vivliostyle/vivliostyle.js/milestone/1), the working [TS-converted source](https://github.com/vivliostyle/vivliostyle.js/tree/TS/src/ts), and [Steps to test TS-converted vivliostyle.js](https://github.com/vivliostyle/vivliostyle.js/issues/520#issuecomment-511265378)

↓This document needs to be updated when the JS to TS migration is complete.

***

Vivliostyle Viewer consists of two components:
- [vivliostyle.js](https://github.com/vivliostyle/vivliostyle.js): Core page layout engine. Written in raw ES5 (with type annotations in comments), type-checked and minified with [Closure Compiler](https://developers.google.com/closure/compiler/).
- [vivliostyle-ui](https://github.com/vivliostyle/vivliostyle-ui): Viewer UI for Vivliostyle.js. Written in raw ES5 + ES6 modules. ES6 modules are concatenated with [Babel](https://babeljs.io/).

## Setting up development environment

Make sure that the followings are installed:

- [Node.js](https://nodejs.org)
- Java (To run Closure Compiler)
- [Compass](http://compass-style.org/) (To build vivliostyle-ui)

Clone [vivliostyle.js](https://github.com/vivliostyle/vivliostyle.js) and [vivliostyle-ui](https://github.com/vivliostyle/vivliostyle-ui):
```
git clone git@github.com:vivliostyle/vivliostyle.js.git
git clone git@github.com:vivliostyle/vivliostyle-ui.git
```

Vivliostyle.js is listed as a dependency in `package.json` of vivliostyle-ui. During development, you want to use the local copy of vivliostyle.js, rather than a package installed from npm. For this purpose, use `npm link` to make a symbolic link:
```
cd vivliostyle-ui
npm install
npm link ../vivliostyle.js
```

Build and serve with Node.js:
```
npm run serve-dev
```
With `npm run serve-dev`, vivliostyle-ui is built, a web server starts ([Browsersync](https://browsersync.io/) with live-reload enabled), and Google Chrome should automatically open. If no browser opens, open <http://localhost:3000/vivliostyle.js/test/files/>. On saving any source file, the browser automatically reloads.

If you want to start a web server on your own, run `npm run build-dev` instead of `npm run serve-dev`, then start your favorite web server.

## Viewer and test files

Viewer HTML file (in development mode) is located at `vivliostyle-ui/build/vivliostyle-viewer-dev.html`. You can open an (X)HTML file with a URL (relative to the viewer HTML file) specified to `x` hash parameter. For example, <http://localhost:3000/vivliostyle-ui/build/vivliostyle-viewer-dev.html#x=../../vivliostyle.js/test/files/print_media/index.html> opens a test file for print media located at `vivliostyle.js/test/files/print_media/index.html`. You can also open an EPUB directory (unzipped EPUB file) by `b` parameter. For example, <http://localhost:3000/vivliostyle-ui/build/vivliostyle-viewer-dev.html#b=../../vivliostyle.js/samples/niimi/> opens a sample EPUB directory located at `vivliostyle.js/samples/niimi/`. Note that you cannot omit the trailing slash.

Test HTML files, indented to be used during development, are located at `vivliostyle.js/test/files/`. You are encouraged to add test files useful for implementing and verifying features.

`vivliostyle.js/samples/` directory holds a public sample files, which are deployed to [the sample page on vivliostyle.com](http://vivliostyle.com/en/sample/).

## Testing

You need to run `npm install` under vivliostyle.js directory before running the followings.

JS files are type-checked and minified with Closure Compiler. To run the Closure Compiler, run `npm run build` (under vivliostyle.js directory). The sources are type-checked and the minified file is generated under `lib/` directory.

[Jasmine](http://jasmine.github.io/) is used for unit testing. Spec files are located under `test/spec/`. To run unit tests on a local machine, run `npm run test:local`.

[A forked version of CSSWG reftests](https://github.com/vivliostyle/csswg-test) can be run with vivliostyle.js. See files under `test/wpt/` for details.

The unit tests and reftests (listed in `test/wpt/metadata/MANIFEST.json`) are automatically run on push to GitHub on [Travis CI](https://travis-ci.org/vivliostyle/vivliostyle.js). When pushed to master, after all tests pass, the code will be automatically deployed to [the sample page on vivliostyle.org](https://vivliostyle.org/samples/), so please be careful when pushing to master (merging PR).

## Building production version

You can build a production version of Vivliostyle.js by running `npm run build` under vivliostyle-ui directory. All JS files of vivliostyle-ui and vivliostyle.js are concatenated to a single file.

## Development mode

In development mode (`npm run build-dev`/`serve-dev`), source JS files of vivliostyle.js (located under vivliostyle.js/src) are directly loaded by the browser. The loading order is written in `src/source-list.js`. When you add a new JS file, do not forget to add it to the list in a correct position.

## Maintaining documents

Please update following documents as developing.

- [`CHANGELOG.md`](https://github.com/vivliostyle/vivliostyle.js/blob/master/CHANGELOG.md)
- [`doc/property-doc-generated.md`](https://github.com/vivliostyle/vivliostyle.js/blob/master/doc/property-doc-generated.md)
 - This file can be generated with [`build/generate-property-doc.js`](https://github.com/vivliostyle/vivliostyle.js/blob/master/build/generate-property-doc.js) script as follows:
  ```sh
  cd doc
  curl -o anchors.json -H "Accept: application/json" 'https://test.csswg.org/shepherd/api/spec/?anchors&draft'  # Download spec data
  node ../build/generate-property-doc
  ```
- [`doc/supported-features.md`](https://github.com/vivliostyle/vivliostyle.js/blob/master/doc/supported-features.md)
 - Document about features (values, selectors, at-rules, media queries and properties) supported by Vivliostyle. Automatically deployed to https://vivliostyle.github.io/vivliostyle.js/docs/supported-features.html. Update this file using information in `property-doc-generated.md`.

## Code

Source files under `src/` are briefly described below.

<dl>
<dt>vivliostyle/viewer.js</dt>
<dd>Exposed interface of vivliostyle.js. To use vivliostyle.js, instantiate `vivliostyle.viewer.Viewer`, set options, register event listeners by `addListener` method, and call `loadDocument` or `loadEPUB` method.</dd>
<dt>vivliostyle/constants.js</dt>
<dd>Defines constants used throughout the library.</dd>
<dt>adapt/task.js</dt>
<dd>Task scheduling.</dd>
<dt>adapt/expr.js</dt>
<dd>Definitions for <a href="http://www.idpf.org/epub/pgt/#s2"><em>expressions</em> of Adaptive Layout</a>.</dd>
<dt>adapt/css.js</dt>
<dd>Definitions for various CSS values.</dd>
<dt>adapt/cssparse.js</dt>
<dd>CSS parser.</dd>
<dt>adapt/csscasc.js</dt>
<dd>Classes for selector matching and cascading calculation.</dd>
<dt>adapt/vtree.js</dt>
<dd>View tree data structures.</dd>
<dt>adapt/cssstyler.js</dt>
<dd>Apply CSS cascade to a document incrementally.</dd>
<dt>adapt/font.js</dt>
<dd>Web font handling.</dd>
<dt>adapt/pm.js</dt>
<dd>Classes for <a href="http://www.idpf.org/epub/pgt/#s3.4">page masters of Adaptive Layout</a>.</dd>
<dt>vivliostyle/pagefloat.js</dt>
<dd>Page floats.</dd>
<dt>adapt/vgen.js</dt>
<dd>Generation of view tree.</dd>
<dt>adapt/layout.js</dt>
<dd>Content layout inside regions, including column breaking etc.</dd>
<dt>vivliostyle/page.js</dt>
<dd>Support for <a href="https://drafts.csswg.org/css-page/">CSS Paged Media</a>.</dd>
<dt>adapt/ops.js</dt>
<dd>Select page master, layout regions (columns) one by one etc.</dd>
<dt>adapt/epub.js</dt>
<dd>Handling EPUB metadata, rendering pages etc.</dd>
</dl>