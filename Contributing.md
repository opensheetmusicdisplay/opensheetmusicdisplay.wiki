We welcome contributions of code or ideas from anyone who wants to improve OSMD.

If you're considering to contribute, please first look at our [Issues](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay/issues?&q=is%3Aissue) (also the closed ones) to see if your idea was discussed before.

Then, feel free to open a new Issue or a Pull Request with your changes.

If your changes may affect how sheets are rendered, please run the [[visual regression tests|Testing]] against develop, and mention the result in your Pull Request, e.g. by pasting `visual_regression/diff/diffs.txt` (the compared commits and the changed samples), with images of the important changes, e.g. the crops from `visual_regression/diff/crops`. This helps us a lot to review it. Please also run the Karma tests (`npm test`), see [[Testing]].

We often first merge a Pull Request to a feature branch, and try to only merge polished and well tested code to develop.

When the develop branch has significant updates, it is merged to master for release. master is then tagged with a version number and released, see [releases](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay/releases). The new release is also [published on NPM](https://www.npmjs.com/package/opensheetmusicdisplay).

Other than that, we don't impose rules or templates for Issues and Pull Requests,
other than common sense polite and respectful behavior.