#Testing

This project is setup with continuous integration that is run via [CircleCI](https://circleci.com/gh/samdmarshall/pyconfig). This gets run on each branch that gets created for this project. The tool that is used for running the tests is **[tox](https://tox.readthedocs.io/en/latest/)**. The config file for this can be found at the root of the **pyconfig** repo named `tox.ini`.

**tox** is setup to run a series of unit-test that registered with the `setup.py` file as the test-suite. The test suite file can be found at [`pyconfig_test.py`](../../blob/develop/tests/pyconfig_test.py). The **tox** configuration file is setup to run these tests under both Python 2.7 and 3.5. This is done to ensure that the code remains compatible and operates correctly on the supported versions of Python.

To execute the test-suite, run the `make test` command in the root of the repository. To examine the test report, you can additionally run `make report`. This will generate an HTML report page in a directory called `htmlcov` in the root of the repository. This will also get run every time that a build is run on CircleCI and the results uploaded. If you look at the [CircleCI page for **pyconfig**](https://circleci.com/gh/samdmarshall/pyconfig) and look at the branches, any build you select will have an "Artifacts" tab where you should find the results of the tests.

Since the tests are always run by CircleCI, these results are going to be linked when performing a PR by [danger](http://danger.systems). This is done for each commit made to the branch since the creation of the PR on Github.
