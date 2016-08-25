OSMD uses [Grunt](http://gruntjs.com/) - the Javascript Task Runner. Its configuration is stored in the `Gruntfile.js` file.

One can run tasks with the command:
```bash
$ grunt <task name>
```

These are the most useful tasks:
```grunt
          lint  Lints all JavaScript and TypeScript files.                     
          docs  Builds class documentation to /build/docs                      
    build:demo  Builds the demo.                                               
    build:test  Builds the tests                                               
    build:dist  Builds for distribution on npm and Bower.                      
          test  Runs unit, regression and e2e tests.                           
       default  Default task, running all other tasks. (CI)  
```