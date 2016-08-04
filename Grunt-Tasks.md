OSMD uses Grunt - the Javascript Task Runner. Its configuration is stored in the `Gruntfile.js` file.

One can run tasks with the command:
```bash
grunt <task name>
```

These are the most useful tasks:

* **lint** checks the quality of the source code. It runs _tslint_ on the Typescript code, and _jshint_ on the Javascript configuration files. The configuration for _tslint_ is in `tslint.json`.
* **test** runs the linters, creates a bundle with _browserify_, and runs the test code in the _PhantomJS_ browser.
* **publish** ...

<!--
    // Register tasks
    grunt.registerTask('all',     ['typings', 'default']);
    grunt.registerTask('start',   ['typings']);
    grunt.registerTask('default', ['browserify', 'lint', 'karma:ci', 'uglify']);
    grunt.registerTask('npmtest', ['typings', 'test']);
    grunt.registerTask('test',    ['browserify:debug', 'lint', 'karma:ci']);
    grunt.registerTask('fasttest', ['browserify:debug', 'karma:ci']);
    grunt.registerTask('rebuild', ['clean', 'default']);
    grunt.registerTask('publish', ['clean', 'typings', 'browserify:dist', 'uglify:bundle']);
    grunt.registerTask('lint',    ['jshint', 'tslint']);
-->