### Visual Regression Tests (cross-platform and fast now)
Visual Regression Tests allow you to quickly and automatically detect visual changes in OSMD output from code changes.<br>
This works by generating pngs of our sample sheets and comparing between commits. You can simply get a visual diff of your current generated images to the 'blessed' ones from a known good state (commit). This skips manually checking OSMD renderings of all your samples.

![image](https://user-images.githubusercontent.com/33069673/74853278-ffec2d00-533d-11ea-9fdc-faf8dbd6aa2a.png)

Grey is what both images have in common (unchanged).
Red is what the blessed image has and is missing in the current image.
Black (with a red border) is what the current image has and didn't exist in the blessed image.

These tests are also very fast now (typically <1 second), as byte-identical images simply skip pixel by pixel verification.

The procedure is explained in test/Util/visualRegression.mjs:
```sh
# 1. get blessed images:
# set your OSMD to the previous state to compare to, e.g. by checking out develop
git checkout develop
# run npm install if you haven't yet done so (only needs to be done once per package.json change)
npm install
# need to run an actual build every time if using browserless version, npm start doesn't update this.
npm run build
# npm run build:webpack # skip linting
npm run generate:blessed

# 2. get current images and run tests:
# apply your changes (switch branch):
git checkout my-branch-with-code-changes
# (replace my-branch-with-code-changes with your branch name)
# one line testing command (assuming you already have blessed images from develop, see 1.):
npm run test:visual:build
# this runs the 3 steps below: build, generate current, test:visual

# alternatively to npm run test:visual:build, run the steps one by one:
npm run build
npm run generate:current
npm run test:visual
```

Now you'll get reports for visual differences in the console, and there will be diff and current/blessed images in the visual_regression/diff folder if there were changes above threshold.

You can also run visual tests for single samples:
```sh
node test/Util/generateImages_browserless.js ../../build ./test/data ./visual_regression/current 0 0 mySampleFileNameRegExPrefix.* # 0 0 width and height makes the page endless, not dividing it into multiple pages/files
sh ./test/Util/visual_regression.sh ./visual_regression mySampleFileNamePrefix
# note that javascript expects a RegEx, while the shell script accepts a prefix x that will match 'x*' in the shell. We may use RegExes for both later on.
```

ps: the code is adapted with few core changes from Vexflow, so thanks to them! The bigger challenge was generating pngs in the first place.

See [#676](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay/issues/676), where this wiki entry is adapted from, for more details and related code/commits.

*Note on old .sh script*: if you run into difficulties with the npm task, it may be due to running with 'sh'. 
You might need to run in bash directly (from project root):
```
chmod +x ./test/Util/visual_regression.sh
./test/Util/visual_regression.sh ./visual_regression
```

### Running our Test Suite (Karma)
We have a test suite of about 150 tests using Karma, Mocha and Chai.
You can find these in the test/ folder.
* `npm test` executes all tests.

If you get the error `No binary for ChromeHeadless browser on your platform.`, you need to install Chrome or Chromium, then set e.g. `export CHROME_BIN='/usr/bin/chromium'`.
<br>*Note that if you're using Windows and OSMD is not on the C partition, npm test will currently probably fail due to bugs in karma-webpack 5.0.0. - try to move OSMD to the C partition, or use a Linux VM to run the tests.*

These tests check that all major parts of OSMD (still) do what they are supposed to do.<br>
Ideally you should run these for every major code change before commiting.

Our continuous integration frameworks also run these for every commit (and PR) to the repository.

If you add major functionality, it would be nice to also add tests for it.

No test should fail. Except sometimes a timeout may be too short, we're looking to tune that.

### Running a single Mocha/Karma test (or suite)

To run only a single specific test, open the test file, and replace `it.("myTest")` with `it.only("myTest")`.<br>
Or use `describe.only` for a whole test suite.

Then run npm test.

Of course, this change should later be undone and never committed.<br>
You can also temporarily skip a test with `it.skip("test name")`, but that should ideally not be committed either.

### Adding XML files to the existing test set (not for .mxl).

1. Be sure that you have the right to publish the xml file (check for copyright).
2. add the xml file to /test/data
3. in /test/Common/FileIO/Xml_Test.ts add the filename to the xmlTestset: string[].