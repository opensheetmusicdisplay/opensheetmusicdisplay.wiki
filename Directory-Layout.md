This is the general structure of the OSMD project:

* **build** contains build outputs.
* **dist** contains the output of the transpilation from TypeScript to Javascript.
* **src** contains all the source code.
* **test** contains code and resources for tests.
    * **data** contains sample MusicXML documents.
* **demo** contains the code for a sample sheet music browser.
* **external** contains the [typings](https://github.com/typings/typings) for [VexFlow](https://github.com/0xfe/vexflow) (which will hopefully be published in the registry)

After building OSMD, the following folders will appear:
* **node_modules** contains the npm packages which OSMD depends on.
* **typings** contains the type definitions for some dependencies.

## Structure of the source code