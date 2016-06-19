#Testing

This project is setup with continuous integration that is run via [CircleCI](https://circleci.com/gh/samdmarshall/pyconfig). This gets run on each branch that gets created for this project. The tool that is used for running the tests is [`tox`](https://tox.readthedocs.io/en/latest/). The config file for this can be found at the root of the pyconfig repo named `tox.ini`.

The `tox` tool is setup to run a custom test runner script (`test_runner.py`, also located at the root of this repo). It will create environments for both Python 2.7 and 3.5 and will install pyconfig using the `setup.py` file in this repo. It will then execute the `test_runner.py` script which will find each test then call pyconfig as a subprocess to generate the corresponding `.xcconfig` file for each pyconfig file it is given. From there it will compare the results of the generated `.xcconfig` file against the contents of a file that contains the expected test output. If the contents do not match exactly then it will throw an exception indicating a test failure.

While tests are run automatically by the CI service, you should be running the tests prior to submitting any PRs to this project. To execute the test suite run `make test` in the root directory of the repo. This will check to see that you have `tox` installed and then execute the test suite.

If you cannot install `tox`, then you can run the test suite by running:

`$ python test_runner.py ./tests`

This will execute all of the tests in the `tests` directory. To execute individual tests you will do the same thing, but supply a specific pyconfig file instead:

`$ python test_runner.py ./tests/export/without-export/test.pyconfig`

If you are running individual tests then you should be executing them under both Python 2 and Python 3 environments to ensure that the code remains compatible.
