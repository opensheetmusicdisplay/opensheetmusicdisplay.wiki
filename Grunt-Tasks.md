OSMD uses [Grunt](http://gruntjs.com/) - the Javascript Task Runner. Its configuration is stored in the `Gruntfile.js` file.

One can run tasks with the command:
```bash
grunt <task name>
```

These are the most useful tasks:
* **start** retrieves the TypeScript type definitions for the dependencies (see [Typings](https://github.com/typings/typings))
* **clean** erases all the Javascript files generated at build time.
* **lint** checks the quality of the source code. It runs _tslint_ on the Typescript code, and _jshint_ on the Javascript configuration files. The configuration for _tslint_ is in `tslint.json`.
* **test** runs the linters, creates a bundle with _browserify_, and runs the test code in the _PhantomJS_ browser.
* by **default**, grunt generates the debug, the release, and the minified versions of the OSMD build, after running the tests and the linters.

Other custom tasks are useful during development. We use:
* **fast-test** to quickly execute the tests, with no code quality checking.

### Debugging

To debug the rendering of the sample MusicXML files, one can run the tasks **debug-build** and **debug-browser**. Build OSMD first with `grunt debug-build`, and after any change in the code. Then start OSMD by `grunt debug-browser`, use the browser Javascript Developer Tools, and just reload the page when necessary.

In addition, if the tests are failing, one can debug the test code by using the tasks **karma:debugWithFirefox** and **karma:debugWithChrome**. Those will run the tests in the selected browser.

<!--
    // Register tasks
    grunt.registerTask('all',     ['typings', 'default']);
    grunt.registerTask('start',   ['typings']);
    grunt.registerTask('default', ['browserify', 'lint', 'karma:ci', 'uglify']);
    grunt.registerTask('npm-test', ['typings', 'test']);
    grunt.registerTask('test',    ['browserify:debug', 'lint', 'karma:ci']);
    grunt.registerTask('fast-test', ['browserify:debug', 'karma:ci']);
    grunt.registerTask('rebuild', ['clean', 'default']);
    grunt.registerTask('publish', ['clean', 'typings', 'browserify:dist', 'uglify:bundle']);
    grunt.registerTask('lint',    ['jshint', 'tslint']);
-->