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

TessuMod has also a battery of unit and functional tests.

To execute them you need:
 * Windows
 * Command Prompt
 * Python 2.7
 * [Mock](https://pypi.python.org/pypi/mock) (pip install mock)
 * [Nose](https://nose.readthedocs.org/en/latest) (pip install nose)
 * [Nosepipe](https://pypi.python.org/pypi/nosepipe) plugin for Nose (pip install nosepipe)
 * Patch C:\Python27\Lib\site-packages\nosepipe.py with https://github.com/dmccombs/nosepipe/pull/13 pull request

Execute all tests in command prompt with:

    nosetests -c all_tests.cfg