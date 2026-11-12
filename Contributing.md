We welcome contributions of code or ideas from anyone who wants to improve OSMD.

If you're considering to contribute, please first look at our [Issues](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay/issues?&q=is%3Aissue) (also the closed ones) to see if your idea was discussed before.

Then, feel free to open a new Issue or a Pull Request with your changes, based on the develop branch.
For questions of understanding, our [Discussions](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay/discussions) are a good place.

To set up the project, see [[Build Instructions]] (Node 24 recommended) and [[Debugging]] (local demo, linting).
Your code has to pass linting (`npm run lint`, also run by `npm run build` and a pre-commit hook), and `npm test` (type check and tests), which our CI also runs for your pull request.

We write commit messages (and pull request titles, which become the commit message when we squash-merge) in the [Conventional Commits](https://www.conventionalcommits.org/) style, e.g. `fix(Slurs): Draw ...` or `feat(Transposing): Add ...`: the changelog is generated from the `feat`, `fix` and `perf` commits.

If your changes may affect how sheets are rendered, please run the [[visual regression tests|Testing]] against develop, and mention the result in your Pull Request, e.g. by pasting `visual_regression/diff/diffs.txt` (the compared commits and the changed samples), with images of the important changes, e.g. the crops from `visual_regression/diff/crops`. This helps us a lot to review it. Please also run the Karma tests (`npm test`), see [[Testing]].

We often first merge a Pull Request to a feature branch, and try to only merge polished and well tested code to develop.

When the develop branch has significant updates, it is merged to master for release. master is then tagged with a version number and released, see [releases](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay/releases). The new release is also [published on NPM](https://www.npmjs.com/package/opensheetmusicdisplay).

Other than that, we don't impose rules or templates for Issues and Pull Requests,
other than common sense polite and respectful behavior.