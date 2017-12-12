# Introduction
This page describes the current state of unit tests for the cowrie project, how to set up a test environment, and how to run unit tests.

# The `cowrie/test/` Directory
The following is a breakdown of the current version of the `cowrie/test/` directory:
```
cowrie/
    test/
        __init__.py
        expected_results.json
        fake_server.py
        fake_transport.py
        test_base_commands.py
        test_utils.py
        unittests.cfg
```
* **unittests.cfg** - A custom cowrie.cfg file used exclusively for unit testing
* **fake_server.py** and **fake_transport.py** - Used to create a dummy cowrie session to test against
* **test_base_commands.py** - A collection of unit tests to verify that the cowrie server responds correctly to the supported commands
* **expected_results.json** - A collection of expected responses to the commands tested in **test_base_commands.py**
* **test_utils.py** - A collection of unit tests to verify functionality of the cowrie core utilities
* **__init__.py** - Required to make Python treat the directory as a package

# How to Set Up a Python 2.7 Test System
If you install cowrie using the INSTALL.md instructions, your system should already be configured for testing using the cowrie account.  Make sure to export the PYTHONPATH: `$ export PYTHONPATH=/home/cowrie/cowrie` or the tests will fail due to Python failing to locate modules for the tests.  It's recommended to add `export PYTHONPATH=/home/cowrie/cowrie` to the `~/.bashrc` file if you plan on running tests over multiple sessions.

# How to Set Up a Python 3.x Test System
The same cowrie install can be tested with Python 3 by creating and activating a Python 3 virtual environment.  This procedure assumes that a) the desired version of Python 3 is installed and is located in `/usr/bin/` and b) the INSTALL.md procedure has already been followed using Python 2.7.

1. Go to the root cowrie directory: `$ cd ~/cowrie`
2. Deactivate the current virtual environment if activated: `$ deactivate` 
3. Create the virtual environment: `$ virtualenv -p/usr/bin/python3 cowrie3-env`
4. Activate the virtualenv: `$ source cowrie3-env/bin/activate`
4. Upgrade pip if necessary: `$ pip install --upgrade pip` (Warning: Do not run `sudo pip ...` because this will install the packages globally rather than for the virtual environment)
5. Install the cowrie Python dependencies: `$ pip install --upgrade -r requirements.txt`

# Run a Twisted Trial
Once the test system is configured, browse to the package root and run the twisted trials for the core commands and utilities:
1. `$ cd ~/cowrie`
2. `$ trial cowrie.test.test_base_commands`
3. `$ trial cowrie.test.test_utils`

You can use the results of the tests to confirm that the commands/utilities are functioning correctly or help debug if something is not working correctly.  It may be helpful to save the printed output to a file for review; you can do this easily by piping the output like so:
```
$ trial cowrie.test.test_base_commands &> test_base_commands.log
```
You can also test the whole package by running the following trial:
```
$ trial cowrie
```

# Travis-CI
Pull requests will be automatically tested by [Travis-CI](https://travis-ci.org/) for Python 2.7 and the latest Python 3 compatibility.  Travis-CI will run the same unit tests in the `cowrie/test` directory.  This is helpful for verifying compatibility of the pull request.  However, contributors should rely on local unit testing and/or Travis-CI testing on the cowrie fork before the pull request.

# Tox
[Tox](https://tox.readthedocs.io/en/latest/) is a useful way to quickly test code against multiple versions of Python rather than manually managing Python 2/3 virtual environments.  Tox can automatically spin up virtual environments for different Python versions and run tests against those versions.  The Twisted project uses Tox for unit testing.  Tox is currently not supported for the cowrie project mainly because a setup.py file is required for Tox to function.  Tox testing should be available once cowrie is pip compatible.