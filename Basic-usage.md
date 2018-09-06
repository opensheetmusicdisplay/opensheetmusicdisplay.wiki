How to include OSMD in your software depends on which dynamic module loader you use.

These usage examples for OSMD are available in the _opensheetmusicdisplay_ repository:
* [webpack](https://github.com/opensheetmusicdisplay/webpack-usage-example)
* [SystemJS](https://github.com/opensheetmusicdisplay/systemjs-usage-example)
* [browserify](https://github.com/opensheetmusicdisplay/browserify-usage-example)

We offer the npm package `opensheetmusicdisplay` containing our latest release build.

You can also import OSMD more simply with plain html and javascript:

## Raw Javascript
First, you need the .js binary. Either [build it](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay/wiki/Build-Instructions) to use the latest version, or check our [Github Releases](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay/releases).

When OSMD is loaded in the browser with a global statement like:
```html
<script src="opensheetmusicdisplay.min.js"></script>
```

This exposes the `OpenSheetMusicDisplay` object to the `window` scope.


To start displaying MusicXML documents, just pass the ID of a `div` element to the constructor :
```javascript
var osmd = new OpenSheetMusicDisplay("div-container");
```

This is equivalent to:
```javascript
var container = document.getElementById("div-container");
var osmd = new OpenSheetMusicDisplay(container);
```

A MusicXML document can be loaded with
```javascript
osmd.load("http://www.example.org/my-score.xml");
```

As the argument to `load`, one can specify the URL of a XML/MXL document, or pass the document itself (as a string, or as a Javascript `Document` object).

After setting the width of the music sheet container, just call the `render` method:
```javascript
container.style.width = "720px";
osmd.render();
```

### Automatic resize
OSMD supports automatically adapting the music sheet to the full page, when the browser is resized. Just pass a second option `true` to the constructor:
```javascript
var osmd = new OSMD(container, true);
```
This code attaches a handler to the `window.onresize` event, calling `osmd.render` whenever the size of the window changes.