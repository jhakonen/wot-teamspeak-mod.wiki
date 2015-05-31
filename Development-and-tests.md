With bugs and improvement ideas please use the Issues to report them.
Also, pull requests are welcome. :)

To build the mod, you will need:
 * Windows
 * Command Prompt
 * Python 2.7
 * Visual Studio 2012 (Express works fine)
 * Qt 5.2.1 msvc2012 x86
 * Qt 5.2.1 msvc2012 x64

Set following environment variables:

    set QTDIR_X86=E:\Qt\Qt5.2.1\5.2.1\msvc2012
    set QTDIR_X64=E:\Qt\Qt5.2.1\5.2.1\msvc2012_64

Adjust the paths to match your Qt installation directories.

Execute in command prompt:

    package.py

Extract generated zip-archive to your WOT folder.

Easy one liner (using 7-zip's command line tool 7za.exe) to compile and install to WOT, e.g:

    package.py && 7za x tessumod*-bin.zip -oE:\Games\World_of_Tanks -y

TessuMod has also a battery of unit and behaviour tests.

To execute them you need:
 * Windows
 * Command Prompt
 * Python 2.7
 * [Behave](http://pythonhosted.org/behave/install.html) test runner
 * [Coverage.py](https://pypi.python.org/pypi/coverage)
 * [Nose](https://nose.readthedocs.org/en/latest)

Execute behavior tests in command prompt with:

    behave --tags=-disabled

Coverage report is shown at end of the execution and is also generated in html form to coverage_report subfolder.

For unit tests execute in command prompt:

    nosetests