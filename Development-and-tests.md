With bugs and improvement ideas please use the Issues to report them.
Also, pull requests are welcome. :)

To build the mod, you will need:
 * Windows
 * Command Prompt
 * Python 2.7
 * Visual Studio 2013 (Express works fine)
 * Qt 5.4.1 msvc2013 x86
 * Qt 5.4.1 msvc2013 x64

Execute in command prompt:

    pip install -r requirements.txt
    make.py configure --qmake-x86="E:\Qt\Qt5.4.1\5.4\msvc2013\bin\qmake.exe"
    make.py configure --qmake-x64="E:\Qt\Qt5.4.1_64\5.4\msvc2013_64\bin\qmake.exe"
    make.py configure --msvc-vars="C:\Program Files (x86)\Microsoft Visual Studio 12.0\VC\vcvarsall.bat"
    make.py configure --wot-install="E:\Games\World_of_Tanks"

Adjust the paths to match your environment.

To compile and package everything, execute command:

    make.py build

To compile, package and install the mod to World of Tanks's installation directory, execute command:

    make.py install

You can also follow python.log for changes with command:

    make.py tail

For running unit tests and functional tests execute command:

    make.py tests

To start from clean table, without previous build artifacts and packages execute command:

    make.py clean

If you're lazy and don't care to install Visual Studio and Qt libraries (or just want a fast build) you can skip building of TessuMod's TeamSpeak Plugin with command:

    make.py --exclude-tags=tsplugin install

All taken together for fast testing of your changes:

    make.py --exclude-tags=tsplugin clean install tail
