This debugging guide assumes you have setup the project correctly, see [[Build Instructions]].

To debug sample MusicXML files or your own:
* run `npm start` in your cloned repository folder
* open `http://localhost:8000/` in your Browser
* To render your own MusicXML file, drag&drop it into the window.
* It should look similar to our [public demo](https://opensheetmusicdisplay.github.io/demo/), except for a different interface and state of code.<br>
The public demo is on the state of the last release, which can be useful to compare.

When you make changes to the code and _npm start_ (the webpack-dev-server) is still running, it will recompile necessary sources and your Browser page will refresh.<br>
If you change method or class signatures however, webpack-dev-server might encounter build errors, and you'll have to stop the server, `npm run build` and `npm start` again.

The local server will keep running until you close it (Ctrl-C in console), and you can't run two servers for this demo at the same time (on the same port).

For breakpoints, you can e.g. use the Chrome Developer Tools. If you only get a few lines of minified code in the Sources window, you might have to add the source map (right-click in the editor), or do `npm run build:webpack-dev`, which gives you a non-minified source. (then restart the server)

You can also do `npm run test` to run our karma tests and see if you broke anything. No test should fail, except if the timeout is too short, see [[Testing]].

## Debugging in Visual Studio Code
More convenient debugging can be done e.g. in Visual Studio Code (not Visual Studio!) and a Chrome instance, by putting this `launch.json` in your workspaceFolder/.vscode/:
<details>
<summary>launch.json for Chrome debugging</summary>

```javascript
{
    // Use IntelliSense to learn about possible attributes.
    // Hover to view descriptions of existing attributes.
    // For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Start chrome debugging",
            "type": "chrome",
            "request": "launch",
            "url": "http://localhost:8000",
            "sourceMaps": true,
            "timeout": 15000,
            "trace": true,
            "webRoot": "${workspaceRoot}/src",
            "sourceMapPathOverrides": { "webpack://opensheetmusicdisplay/./src/*": "${workspaceRoot}/src/*", },
        }
    ]
 }
```
</details>

<br>

You'll have to install the VSCode Debugger for Chrome Extension, see [guide here](https://code.visualstudio.com/blogs/2016/02/23/introducing-chrome-debugger-for-vs-code).

While you're at it, you could install the TSLint extension for Chrome, because your code will have to pass TSLint if you want to commit it to our repository (e.g. in a Pull Request).
Otherwise, run `npm run lint` to call eslint and tslint or just `npm run tslint`.

Sometimes, breakpoints will not register in the Chrome instance, especially if you've recently changed code.<br>
In that case:
* Restart your debugging session in VSCode
* Reset the breakpoints (yes, F9+F9 somehow does something sometimes)
* Reload the sample or do something in OSMD that leads to your breakpoint.

<!-- Not available anymore? In addition, if the tests are failing, one can debug the test code by using the tasks karma:debugWithFirefox and karma:debugWithChrome. Those will run all tests in the selected browser. -->