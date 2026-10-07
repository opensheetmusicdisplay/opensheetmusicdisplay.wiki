## 1. Get npm: Download and install Nodejs (including npm)
https://nodejs.org/en/download/

npm is a package manager for javascript modules that is necessary to install OSMD and its necessary submodules (npm modules).
<br>Node 14 is recommended.

## 2. Get source code and install modules
```bash
$ git clone https://github.com/opensheetmusicdisplay/opensheetmusicdisplay.git
$ cd opensheetmusicdisplay
$ npm install
```

<details><summary>If you get errors on npm install on Mac or linux, try this:</summary>

```bash
$ CXX=gcc-10 npm i
```
See [here](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay/pull/1158#issuecomment-1083432299) for more info on the gl error (or [here](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay/pull/1158#issuecomment-1083404387) for the start of the discussion).<br>
If this doesn't work, try downgrading node to 14 (install nvm -> `nvm use 14`), or python to 3.8.
</details>


`npm install` will install npm node modules without which you can't run `npm build`.<br>
`npm install` will automatically run `npm build` after installing modules.<br>
If there is no change in npm dependencies (see package.json), you won't have to run `npm install` again.

If `npm install` returns an error code like `EINVAL`, you may have to run `npm cache clean --force` or even delete your node_modules folder and run `npm i` again. It's painful, because the node_modules folder can be 300MB big, but it always works (unless the package.json is faulty). This is an issue with npm.

## 3.1 Build for distribution
```bash
npm run build
```
You will find a minified `opensheetmusicdisplay.min.js` in the `build/` folder.<br>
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
This will run karma tests from the test/ folder. No test should fail.

To see how your changes affect the rendering of all our test samples, run the visual regression tests, see [[Testing]].

## Run the local server
To run your build on a local server (using webpack-dev-server), run:
```bash
$ npm start
```
the server will be available on localhost:8000.
For further details on running the server, see [[Debugging]].