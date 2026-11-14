## 1. Get npm: Download and install Nodejs (including npm)
https://nodejs.org/en/download/

npm is a package manager for javascript modules that is necessary to install OSMD and its necessary submodules (npm modules).
<br>Node 24 (the current LTS, also used by our CI) is recommended, see `.nvmrc` (with nvm: `nvm use`).
The minimum is Node 22.22.2 or 24.15: the linting in `npm run build` (eslint-plugin-jsdoc) needs it, and `npm start` (webpack-dev-server) Node 22.15.
Node 20 reached its end of life in April 2026.

## 2. Get source code and install modules
```bash
$ git clone https://github.com/opensheetmusicdisplay/opensheetmusicdisplay.git
$ cd opensheetmusicdisplay
$ npm install
```

<details><summary>If you get errors on npm install about canvas:</summary>

This only concerns OSMD up to 2.3.0: there, the image generation (`generateImages_browserless.mjs`, used by the [[visual regression tests|Testing]]) uses [node-canvas](https://github.com/Automattic/node-canvas), which downloads a prebuilt binary for common platforms and Node versions.
If there is none for yours, npm builds it from source, which needs the libraries listed in [node-canvas' compiling instructions](https://github.com/Automattic/node-canvas#compiling).
Using the recommended Node version (see above) usually avoids that.

Since 2.3.1, the image generation uses jsdom with [@napi-rs/canvas](https://github.com/Brooooooklyn/canvas) (Skia) instead, which comes as a prebuilt binary for your platform (an optional dependency of the package) and is never compiled on install. If the image generation can't load it, check that npm didn't skip optional dependencies (e.g. `--omit=optional`).
</details>


`npm install` will install npm node modules without which you can't run `npm run build`.<br>
`npm install` will automatically run `npm run build` after installing modules (and set up the git hook that lints before a commit).<br>
If there is no change in npm dependencies (see package.json), you won't have to run `npm install` again.

If `npm install` returns an error code like `EINVAL`, you may have to run `npm cache clean --force` or even delete your node_modules folder and run `npm i` again. It's painful, because the node_modules folder can be 300MB big, but it always works (unless the package.json is faulty). This is an issue with npm.

## 3.1 Build for distribution
```bash
npm run build
```
You will find a minified `opensheetmusicdisplay.min.js` in the `build/` folder, and the TypeScript type definitions in `build/dist/src/`.<br>
`npm run build` lints first (see [Linting](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay/wiki/Debugging#linting)); `npm run build:webpack` builds without linting.<br>
You can now also run the local demo with `npm start`, see [[Debugging]]

Note that npm will give some warnings (in yellow) about the size of the bundle, don't worry about it. There isn't much we can do there, as vexflow is the biggest part of OSMD's bundle.

## 3.2 Build for debugging
```bash
$ npm run build:webpack-dev
```
You will find a non-minified `opensheetmusicdisplay.js` in the build/ folder.
This means that the js is humanly readable and easy to debug, though also much bigger.
A more efficient debugging solution is using the minified version plus source maps.

## 3.3 Build with source map
```bash
$ npm run build:webpack-sourcemap
```
This will create a minified `opensheetmusicdisplay.min.js` plus source map `opensheetmusicdisplay.min.js.map` for debugging.<br>
Minified build plus source map will have a much smaller total filesize than a non-minified build.

## Run the tests
```bash
$ npm test
```
This type-checks the code (tsc) and runs the tests from the test/ folder with Vitest, in headless Firefox (Firefox needs to be installed). No test should fail. See [[Testing]].

To see how your changes affect the rendering of all our test samples, run the visual regression tests, see [[Testing]].

## Run the local server
To run the local demo with your code on a local server (webpack-dev-server, which compiles the code from src/ itself, independent of the build), run:
```bash
$ npm start
```
the server will be available on localhost:8000.
For further details on running the server, see [[Debugging]].