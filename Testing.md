### Visual Regression Tests (cross-platform and fast now)
Visual Regression Tests allow you to quickly and automatically detect visual changes in OSMD output from code changes.<br>
This works by generating pngs of our sample sheets and comparing between commits. You can simply get a visual diff of your current generated images to the 'blessed' ones from a known good state (commit). This skips manually checking OSMD renderings of all your samples.

![image](https://user-images.githubusercontent.com/33069673/74853278-ffec2d00-533d-11ea-9fdc-faf8dbd6aa2a.png)

Grey is what both images have in common (unchanged).
Red is what the blessed image has and is missing in the current image.
Black (with a red border) is what the current image has and didn't exist in the blessed image.

These tests are also very fast now: generating the images of all samples takes about half a minute, and comparing them typically less than a second, as byte-identical images simply skip pixel by pixel verification.

The images stay on your machine (the `visual_regression/` folder is ignored by git), and our continuous integration doesn't run these tests.
So please run them before submitting a pull request that may change how sheets are rendered, and mention the result in the pull request (see [Results](#results)).

#### Running the tests
The procedure is explained in test/Util/visualRegression.mjs:
```sh
# 1. get blessed images:
# set your OSMD to the previous state to compare to, e.g. by checking out develop
git checkout develop
# run npm install if you haven't yet done so (only needs to be done once per package.json change)
npm install
# the images are rendered with the build (build/opensheetmusicdisplay.min.js), so build every time before generating images.
# npm start doesn't update the build.
npm run build && npm run generate:blessed
# (npm run build:webpack instead of npm run build skips linting)

# 2. get current images and run tests:
# apply your changes (switch branch):
git checkout my-branch-with-code-changes
# (replace my-branch-with-code-changes with your branch name)
# one line testing command (assuming you already have blessed images from develop, see 1.):
npm run test:visual:build
# this runs the 3 steps below: build, generate current, test:visual

# alternatively to npm run test:visual:build, run the steps one by one:
npm run build && npm run generate:current && npm run test:visual
```
Chain the commands with `&&` (bash, cmd, PowerShell 7+) rather than `;`, so that a failed build (e.g. a lint error) stops before the images are generated with the previous build.<br>
If the build is older than a file in src/, e.g. after switching branches or editing a file without building, the image generation warns you that the images may not show the checked out commit.

#### Results
The console output ends with the changed samples, and the states that were compared:
```
You have 1 changed sample(s):
  test_chord_whole_rest_overlap.musicxml_1: 1930 px (0.3385%) region x111-1246 y188-281

Compared:
  blessed: develop 52b16c29, generated 2026-10-07 14:03:12
    fix(Lyrics): Start a lyric with line breaks on the line of its verse, with its further lines below, ...

  current: my-branch-with-code-changes 1a2b3c4d + uncommitted changes in 2 file(s), generated 2026-10-07 14:10:40
    fix(Rests): Move a whole rest away from the chord of another voice
```
For each changed image, you see how many pixels differ, their share of the image, and the region that changed.

The visual_regression/diff folder then contains:
* `diffs.txt`: what to look at: the compared states, the changed samples (biggest change first), and warnings, e.g. for an image that exists only in blessed or only in current.
  Paste it into your pull request description, together with crops of the important changes (see [Crops of the changed regions](#crops-of-the-changed-regions)).
* `results.txt`: every compared image with its number of differing pixels (0 = identical).
* `warnings.txt`: the images that exist only in blessed or only in current, or that couldn't be compared.
* for each changed image: the diff `<name>.png` (red highlights, as above), and `<name>_Blessed.png` and `<name>_Current.png`.
  Flip between these two in an image viewer to see what moved.
* `crops/`: crops of the changed regions, see below.

#### Crops of the changed regions
On a large score, a change is hard to find on the whole page.
So `npm run test:visual` also crops each changed region of a changed image (up to 6 per image) into visual_regression/diff/crops:
* `<name>_crop<n>.png`: the blessed and the current crop next to each other (or one above the other if they're wide), small ones enlarged 2x, with the changed area outlined in red, and labeled with the compared states from source_commit.txt.
  Attach these to your pull request for the important changes.

![a crop of a changed region: blessed and current next to each other](images/visual-regression-crop.png)

* `<name>_crop<n>_Blessed.png` and `<name>_crop<n>_Current.png`: the same crop of each image alone, unscaled, below the same caption, in images of the same size.
  Flip between them in an image viewer: everything stays in place except what changed, so your eye spots the change at once.

![flipping between the blessed and the current crop](images/visual-regression-crop-flip.gif)

Changed rows less than 60 px apart form one region.
When the layout moves, e.g. a system gets taller, everything below the change differs, so a region taller than 400 px is cropped to its start.<br>
`npm run test:visual:nocrops` compares without writing the crops, e.g. for a quicker check whether anything changed (the crops of 36 changed images took about 5 seconds).

#### Which state is in which folder? (source_commit.txt)
The image generation writes a `source_commit.txt` into the image folder, e.g. into visual_regression/blessed:
```
branch: develop
commit: 52b16c293ca87542b480d72984cca38c6f96ad92
subject: fix(Lyrics): Start a lyric with line breaks on the line of its verse, with its further lines below, ...
uncommitted changes: none
built: 2026-10-07 13:58:40
generated: 2026-10-07 14:03:12
arguments: ../../build ./test/data ./visual_regression/blessed png 0 0 all --osmdtesting
```
With uncommitted changes, it lists the changed files. If the build was older than a file in src/, it adds a `warning:` line, which the test results show as well.<br>
So you can tell what a folder shows, even after generating images on several branches in a row, or switching the folders around.

To make your current images the new blessed ones, e.g. to compare your next change against them, delete `visual_regression/blessed` and rename `visual_regression/current` to `blessed`.
Rename the whole folder rather than copying only the PNGs, so that its source_commit.txt moves along.

#### Single samples
You can also run visual tests for single samples, or a few:
```sh
# render the samples whose file name matches a regular expression, with the test options of the npm scripts (--osmdtesting):
node test/Util/generateImages_browserless.mjs ../../build ./test/data ./visual_regression/current png 0 0 "^Beethoven" --osmdtesting
# (0 0 width and height makes the page endless, not dividing it into multiple pages/files)
# compare only the images whose file name starts with a prefix:
node test/Util/visualRegression.mjs ./visual_regression Beethoven
```

#### Tips
* Generate the blessed and the current images on the same machine: the fonts differ between Windows, macOS and Linux (and the installed fonts between machines), so text renders differently.
* Generate with `--osmdtesting`, like the npm scripts: it applies the test options some samples need, e.g. a transposition or a range of measures to draw.
* Every sample in test/data is rendered, so a new sample is included automatically (its images exist only in current, which is listed as a warning).
* `node test/Util/visualRegression.mjs <folder>` compares `<folder>/blessed` with `<folder>/current`, e.g. for images generated in two git worktrees.
  Optional environment variables: `CHANNEL_THRESHOLD` (the difference in a color channel that counts as a change, default 0 = any), `NPROC` (images decoded at once, default 8), `MAX_DIFF_IMAGES` (limits the image files written to the diff folder), `MAX_REGIONS` (crops per changed image, default 6).
  Add `--nocrops` to compare without writing the crops.
* Automated workflows and AI agents: please use these scripts as well, rather than writing your own image comparison.
  Then the results are comparable across pull requests, and known pitfalls are already handled, e.g. the per-sample test options, stale builds, and long paths and missing font fallbacks on Windows.

The old bash script, test/Util/visual_regression.sh (`npm run test:visual:old`, needs ImageMagick, run it with bash rather than sh), is obsolete.
It was adapted with few core changes from Vexflow, so thanks to them! The bigger challenge was generating pngs in the first place.

See [#676](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay/issues/676), where this wiki entry is adapted from, for more details and related code/commits.

### Running our Test Suite (Vitest)
We have a test suite of over 850 tests in about 150 files, run with [Vitest](https://vitest.dev/) in a real browser (Vitest's browser mode, through Playwright), with Chai assertions (`expect(...).to.equal(...)`).
You can find these in the test/ folder (`*_Test.ts`).
* `npm test` type-checks the code (`tsc --noEmit`) and then runs all tests in headless Firefox, which takes less than half a minute.
* `npm run test:watch` runs them in a visible browser window, and again when you change a file.

The tests use your installed Firefox, so Firefox needs to be installed (on Linux, the `firefox` on your PATH is used).
To run them in Chrome too, set `TEST_BROWSERS`, e.g. `TEST_BROWSERS=firefox,chrome npm test` (bash) or `$env:TEST_BROWSERS="firefox,chrome"; npm test` (PowerShell); this uses your installed Google Chrome.
On a machine with little free memory, `TEST_LOW_MEMORY=1` makes the browsers collect garbage more often.

These tests check that all major parts of OSMD (still) do what they are supposed to do.<br>
Ideally you should run these for every major code change before committing.

Our continuous integration ([GitHub Actions](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay/actions), `.github/workflows/ci.yml`) runs `npm install` (which builds and lints) and `npm test` for every push and pull request.
It runs the tests with `CI=true`, which shortens the names in src and VexFlow like the minified build does, so a test that relies on a class or function name fails there.
Run `CI=true npm test` to reproduce that locally.

If you add major functionality, it would be nice to also add tests for it.

No test should fail, and no test should be skipped.

### Running a single test file, test or suite

To run only some test files, add a part of their path: `npm test -- Cursor` runs the test files whose path contains `Cursor`, `npx vitest run test/MusicalScore/Graphical/GetNearestVoiceEntry_Test.ts` only that file (without the type check).
To run only the tests whose name contains a text, use `-t`: `npx vitest run -t "TAB chord"`.

Or, open the test file, and replace `it("myTest", ...)` with `it.only("myTest", ...)`, or use `describe.only` for a whole test suite.
This change should later be undone and never committed.<br>
You can also temporarily skip a test with `it.skip("test name")`, but that should not be committed either.

### Adding XML files to the existing test set (not for .mxl).

1. Be sure that you have the right to publish the xml file (check for copyright).
2. add the xml file to /test/data
3. Optionally, in /test/Common/FileIO/Xml_Test.ts add the filename to the xmlTestset: string[], a test that checks that the file loads.
   A test of your own that loads the file (e.g. to check what you fixed) is better, and covers that as well.

All files in /test/data are also rendered by the visual regression tests, so a new sample is covered there automatically.
