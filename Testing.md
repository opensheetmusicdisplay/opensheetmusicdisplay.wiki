### Running our Test Suite (Karma)
We have a test suite of about 150 tests using Karma, Mocha and Chai.
You can find these in the test/ folder.
* `npm test` executes all tests.

These tests check that all major parts of OSMD (still) do what they are supposed to do.<br>
Ideally you should run these for every major code change before commiting.

Our continuous integration frameworks also run these for every commit (and PR) to the repository.

If you add major functionality, it would be nice to also add tests for it.

No test should fail. Except sometimes a timeout may be too short, we're looking to tune that.

### Adding XML files to the existing test set (not for .mxl).

1. Be sure that you have the right to publish the xml file (check for copyright).
2. add the xml file to /test/data
3. in /test/Common/FileIO/Xml_Test.ts add the filename to the xmlTestset: string[].