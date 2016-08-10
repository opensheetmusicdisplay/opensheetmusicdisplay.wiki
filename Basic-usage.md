How to include OSMD in your software depends on which dynamic module loader one is using.

Many different examples for using OSMD are available in the _opensheetmusicdisplay_ repository. 
The following usage examples are available:
* [webpack](https://github.com/opensheetmusicdisplay/webpack-usage-example)
* [SystemJS](https://github.com/opensheetmusicdisplay/systemjs-usage-example)
* [browserify](https://github.com/opensheetmusicdisplay/browserify-usage-example)

## Raw Javascript
When OSMD is loaded in the browser with a global statement like:
```html
<script src="osmd.js"></script>
```

the library exposes to the `window` scope the `OSMD` object.


To start displaying MusicXML documents, just pass to the constructor the ID of a `div` element:
```javascript
var osmd = new OSMD("div-container");
```

This is equivalent to:
```javascript
var container = document.getElementById("div-container");
var osmd = new OSMD(container);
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