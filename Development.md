**Update**
- 2019-10-08: [Change directory structure](https://github.com/vivliostyle/vivliostyle.js/pull/552)
- 2019-08-05: [JS-to-TS migration](https://github.com/vivliostyle/vivliostyle.js/pull/536) - Vivliostyle.js changed its type check system from Google Closure Compiler to TypeScript.

***

Vivliostyle Viewer consists of two components:
- [vivliostyle.js](https://github.com/vivliostyle/vivliostyle.js): Core page layout engine. Written in **TypeScript** now.
- [vivliostyle-ui](https://github.com/vivliostyle/vivliostyle-ui): Viewer UI for Vivliostyle.js. Written in JavaScript (ES6 modules).

## Setting up development environment

Make sure that the following is installed:

- [Node.js](https://nodejs.org)

Clone [vivliostyle.js](https://github.com/vivliostyle/vivliostyle.js) and [vivliostyle-ui](https://github.com/vivliostyle/vivliostyle-ui):

```
git clone https://github.com/vivliostyle/vivliostyle.js.git
git clone https://github.com/vivliostyle/vivliostyle-ui.git
```

Vivliostyle.js is listed as a dependency in `package.json` of vivliostyle-ui. During development, you want to use the local copy of vivliostyle.js, rather than a package installed from npm. For this purpose, use `npm link` to make a symbolic link:

```
cd vivliostyle-ui
npm install
npm link ../vivliostyle.js
```

## Build and serve

Build and serve with Node.js:

```
cd ../vivliostyle.js
npm run build
npm run build-dev
cd ../vivliostyle-ui
npm run build-dev
npm run serve-dev
```

With `npm run serve-dev`, a web server starts ([Browsersync](https://browsersync.io/) with live-reload enabled), and Google Chrome should automatically open. If no browser opens, open <http://localhost:3000/vivliostyle.js/test/files/>. On saving any source file, the browser automatically reloads.

If you want to start a web server on your own, run `npm run build-dev` instead of `npm run serve-dev`, then start your favorite web server.

## Viewer and test files

Viewer HTML file (in development mode) is located at `vivliostyle-ui/build/vivliostyle-viewer-dev.html`. You can open an (X)HTML file with a URL (relative to the viewer HTML file) specified to `x` hash parameter. For example, <http://localhost:3000/vivliostyle-ui/build/vivliostyle-viewer-dev.html#x=../../vivliostyle.js/test/files/print_media/index.html> opens a test file for print media located at `vivliostyle.js/test/files/print_media/index.html`. You can also open an EPUB directory (unzipped EPUB file) by `b` parameter. For example, <http://localhost:3000/vivliostyle-ui/build/vivliostyle-viewer-dev.html#b=../../vivliostyle.js/samples/niimi/> opens a sample EPUB directory located at `vivliostyle.js/samples/niimi/`. Note that you cannot omit the trailing slash.
The `b` parameter also accepts Web publications (multi-HTML documents). See the PR: [Support Web Publications and similar multi-HTML documents with TOC navigation](https://github.com/vivliostyle/vivliostyle.js/pull/511).

Test HTML files, intended to be used during development, are located at `vivliostyle.js/test/files/`. You are encouraged to add test files useful for implementing and verifying features.

`vivliostyle.js/samples/` directory holds a public sample files, which are deployed to [the sample page on vivliostyle.org](https://vivliostyle.org/samples/).

## Testing

You need to run `npm install` under vivliostyle.js directory before running the followings.

The TypeScript source files are compiled and minified by webpack with ts-loader. To build the minified JS file, run `npm run build` (under vivliostyle.js directory). The sources are type-checked and the minified file is generated under `lib/` directory.

[Jasmine](http://jasmine.github.io/) is used for unit testing. Spec files are located under `test/spec/`. To run unit tests on a local machine, run `npm run test-local`.

~~[A forked version of CSSWG reftests](https://github.com/vivliostyle/csswg-test) can be run with vivliostyle.js. See files under `test/wpt/` for details.~~ (Currently not working, need fix!)

The unit tests ~~and reftests (listed in `test/wpt/metadata/MANIFEST.json`)~~ are automatically run on push to GitHub on [Travis CI](https://travis-ci.org/vivliostyle/vivliostyle.js). When pushed to master, after all tests pass, the code will be automatically deployed to github pages and can be accessed from [the sample page on vivliostyle.org](https://vivliostyle.org/samples/), so please be careful when pushing to master (merging PR).

## Building production version

You can build a production version of Vivliostyle.js by running `npm run build` under both vivliostyle.js and  vivliostyle-ui directories. All JS files of vivliostyle-ui and vivliostyle.js are concatenated to a single file.

## Development mode

In development mode (`npm run build-dev`/`serve-dev`), the compiled JS file `vivliostyle.dev.js` and source map file `vivliostyle.dev.js.map` (both located under `vivliostyle.js/src`) are loaded by the browser and you can debug TypeScript  code in the browser's developer tools.

## To debug vivliostyle.js with other web app

When debug vivliostyle.js with a web app that uses `vivliostyle.min.js`, it will be useful if source-level debugging is possible without changing the file name `vivliostyle.min.js` to `vivliostyle.dev.js`. For this purpose use `npm run build-debug`. This build mode is almost same as `build-dev` but the output filename is same as production build, `vivliostyle.min.js`, and the source map file `vivliostyle.min.js.map` is generated.


## Maintaining documents

Please update following documents as developing.

- [`CHANGELOG.md`](https://github.com/vivliostyle/vivliostyle.js/blob/master/CHANGELOG.md)
- [`doc/property-doc-generated.md`](https://github.com/vivliostyle/vivliostyle.js/blob/master/doc/property-doc-generated.md)
  - ~~This file can be generated with [`build/generate-property-doc.js`](https://github.com/vivliostyle/vivliostyle.js/blob/master/build/generate-property-doc.js) script as follows:~~ (Currently not working, need fix!)
    ```sh
    cd doc
    curl -o anchors.json -H "Accept: application/json" 'https://test.csswg.org/shepherd/api/spec/?anchors&draft'  # Download spec data
    node ../build/generate-property-doc
    ```
- [`doc/supported-features.md`](https://github.com/vivliostyle/vivliostyle.js/blob/master/doc/supported-features.md)
  - Document about features (values, selectors, at-rules, media queries and properties) supported by Vivliostyle. Automatically deployed to https://vivliostyle.github.io/vivliostyle.js/docs/supported-features.html. ~~Update this file using information in `property-doc-generated.md`.~~

## Code

### Lint and code formatting

Run `npm run lint` for lint and code format check (using [ESLint](https://eslint.org/) with [eslint-plugin-prettier](https://github.com/prettier/eslint-plugin-prettier)) for the vivliostyle.js source code.

Run `npm run lint-fix` to fix fixable errors.

We use the [default options of Prettier](https://prettier.io/docs/en/options.html) for code formatting. Use `npm run lint-fix` to keep the code pretty.

### Source files

Source files under `src/ts/vivliostyle` are briefly described below.

<dl>
<dt>vivliostyle/viewer.ts</dt>
<dd>Exposed interface of vivliostyle.js. To use vivliostyle.js, instantiate vivliostyle.viewer.Viewer, set options, register event listeners by addListener method, and call loadDocument or loadPublication method.</dd>
<dt>vivliostyle/constants.ts</dt>
<dd>Defines constants used throughout the library.</dd>
<dt>vivliostyle/task.ts</dt>
<dd>Task scheduling.</dd>
<dt>vivliostyle/exprs.ts</dt>
<dd>Definitions for <a href="http://web.archive.org/web/20190506055550im_/http://www.idpf.org/epub/pgt/#s2"><em>expressions</em> of Adaptive Layout</a>.</dd>
<dt>vivliostyle/css.ts</dt>
<dd>Definitions for various CSS values.</dd>
<dt>vivliostyle/cssparse.ts</dt>
<dd>CSS parser.</dd>
<dt>vivliostyle/csscasc.ts</dt>
<dd>Classes for selector matching and cascading calculation.</dd>
<dt>vivliostyle/vtree.ts</dt>
<dd>View tree data structures.</dd>
<dt>vivliostyle/cssstyler.ts</dt>
<dd>Apply CSS cascade to a document incrementally.</dd>
<dt>vivliostyle/font.ts</dt>
<dd>Web font handling.</dd>
<dt>vivliostyle/pm.ts</dt>
<dd>Classes for <a href="http://web.archive.org/web/20190506055550im_/http://www.idpf.org/epub/pgt/#s3.4">page masters of Adaptive Layout</a>.</dd>
<dt>vivliostyle/pagefloats.ts</dt>
<dd>Page floats.</dd>
<dt>vivliostyle/vgen.ts</dt>
<dd>Generation of view tree.</dd>
<dt>vivliostyle/layout.ts</dt>
<dd>Content layout inside regions, including column breaking etc.</dd>
<dt>vivliostyle/pages.ts</dt>
<dd>Support for <a href="https://drafts.csswg.org/css-page/">CSS Paged Media</a>.</dd>
<dt>vivliostyle/ops.ts</dt>
<dd>Select page master, layout regions (columns) one by one etc.</dd>
<dt>vivliostyle/epub.ts</dt>
<dd>Handling EPUB metadata, rendering pages etc.</dd>
</dl>
(There are more files... See the `src/ts` directory)

## Other dev documents

- [Vivliostyle.js API Reference](https://github.com/vivliostyle/vivliostyle.js/blob/master/doc/api.md)
- [src/ts/README: Migration to TypeScript finished](https://github.com/vivliostyle/vivliostyle.js/blob/master/src/ts/README.md)
