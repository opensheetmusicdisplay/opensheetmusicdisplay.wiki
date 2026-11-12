This debugging guide assumes you have setup the project correctly, see [[Build Instructions]].

To run the local demo and test your MusicXML files:
* run `npm install` if you haven't already (usually only needs to be done once, or when the package.json was updated)
* run `npm start` in your cloned repository folder
* open `http://localhost:8000/` in your Browser
* To render your own MusicXML file (.xml, .musicxml or .mxl), drag&drop it into the window, or click "Open file...".
* It should look similar to our [public demo](https://opensheetmusicdisplay.github.io/demo/), except for a different interface and state of code.<br>
* There are url parameters you can add, like ?debugControls=0:<br>
`localhost:8000?debugControls=0`<br>
For their details, take a look at [index.js](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay/blob/develop/demo/index.js) (search for `findGetParameter`, e.g. `paramShowControls`)

| Parameter | Effect |
| --- | --- |
| `openUrl=<file or URL>&endUrl` | Opens a sample or a MusicXML URL at start, e.g. `?openUrl=OSMD_function_test_all.xml&endUrl` (`&endUrl` ends the URL, so it can contain `&` itself) |
| `debugControls=0` | Hides the debug controls |
| `zoom=1.5` | Zoom (0.1 to 5) |
| `pageFormat=A4_P` | Page format, e.g. `A4_P`, `Letter_L` (default `Endless`), or `pageWidth=210&pageHeight=297` |
| `measureRangeStart=5&measureRangeEnd=8` | Draws only these measures |
| `compactMode=1` | Compact mode (see [OSMD Options](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay/wiki/Getting-Started#osmd-options)) |
| `backendType=canvas` | Canvas instead of SVG |
| `pageBackgroundColor=FFFFFF` | Page background color (without `#`) |
| `darkMode=1` | Dark mode |
| `horizontalScrolling=1`, `singleHorizontalStaffline=1` | The score in one horizontal line |
| `braille=1` | Shows the Music Braille output below the score |
| `embedded=1` (with `showControls=0`, `showZoomControl=0`, `showPageFormatControl=0`, `showExportPdfControl=0`, `showHeader=0`, `overflow=hidden`) | For embedding the demo, e.g. in an iframe |

The public demo is on the state of the last release, which can be useful to compare.

Try [[Exploring the Demo]]!

In the local and public demo, the osmd object is accessible in the console.
You can call e.g. `osmd.Version` or `osmd.setOptions()` (see [here](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay/wiki/Getting-Started#osmd-options)), or explore `osmd.sheet` for useful info about the sheet and how OSMD processed it, like measures or meta info (title, etc).
After each change, you need to call osmd.render() to see the effects in the score (or click the Re-render button in the local demo).

When you make changes to the code and _npm start_ (the webpack-dev-server) is still running, it will recompile necessary sources and your Browser page will refresh.<br>
If you change method or class signatures however, webpack-dev-server might encounter build errors, and you'll have to stop the server, `npm run build` and `npm start` again.

The local server will keep running until you close it (Ctrl-C in console), and you can't run two servers for this demo at the same time (on the same port).

For breakpoints, you can e.g. use the Chrome Developer Tools. If you only get a few lines of minified code in the Sources window, you might have to add the source map (right-click in the editor), or do `npm run build:webpack-dev`, which gives you a non-minified source. (then restart the server)

You can also do `npm test` to run our tests (Vitest) and see if you broke anything. No test should fail, see [[Testing]].<br>
Also, try [Visual Regression Testing](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay/wiki/Testing).

## Debugging in Visual Studio Code
More convenient debugging can be done e.g. in Visual Studio Code (not Visual Studio!) and a Chrome or Edge instance, by putting this `launch.json` in your `osmdFolder/.vscode/`:

```js
{
    "version": "0.2.2",
    "configurations": [
      {
        "type": "chrome",
        "request": "launch",
        "name": "Launch Chrome Debugging",
        "url": "http://localhost:8000"
      },
      {
        "type": "msedge",
        "request": "launch",
        "name": "Launch Edge Debugging",
        "url": "http://localhost:8000"
      }
    ]
}
```

<br>

Now you can simply press F5, or go Run and Debug -> Launch Debugging to start debugging.
Set breakpoints in VSCode with F9. (at best after OSMD has finished loading initially)

Update: You don't have to install the VSCode Debugger for Chrome extension anymore, which is now deprecated.<br>
Also, the launch.json has changed.

If the debugging doesn't work, try restarting VSCode and Chrome/Edge, and updating your VSCode.

For further debugging options, see [VSCode's debugging pages](https://code.visualstudio.com/docs/nodejs/browser-debugging#_launch-configuration).

## Linting

Your code will have to pass linting (code style guidelines) if you want to commit it to our repository (e.g. in a Pull Request). Run **`npm run lint`** to call eslint. This will also automatically be executed with `npm run build`, and by a git pre-commit hook (husky, set up by `npm install`). It needs Node 22.22.2 / 24.15 or newer, see [[Build Instructions]].

The linting rules are configured in `eslint.config.mjs` (ESLint's flat config, since OSMD 1.9.8). `npx eslint --fix <file>` fixes many issues automatically.

If using **VSCode**, it's helpful to install the **ESLint extension**, to automatically check for linting issues while coding.
By default, it will only check opened/saved files.

To **run ESLint over the whole folder in VSCode** (and see the issues in `Problems`):
* Go to Preferences -> Settings -> Workspace -> search for `lint task`
* Check the checkbox to enable a task to lint the whole workspace.
* Open the Command Palette (View -> Command Palette)
* Enter `run tasks`, select **`Run Task` -> `eslint` -> `lint whole folder`**.

## Debugging the tests

`npm run test:watch` runs the tests in a visible browser window: open its developer tools to set breakpoints in the test or OSMD code, and use `it.only` or a file filter to run only the test you're debugging, see [[Testing]].