TessuMod has a battery of unit and behaviour tests.

To execute them you need:
 * Windows
 * Command Prompt
 * Python 2.7
 * [Behave](http://pythonhosted.org/behave/install.html) test runner
 * [Coverage.py](https://pypi.python.org/pypi/coverage)
 * [Nose](https://nose.readthedocs.org/en/latest)

Execute behavior tests in command prompt with:

    behave

Coverage report is shown at end of the execution and is also generated in html form to coverage_report subfolder.

For unit tests execute in command prompt:

    nosetests
