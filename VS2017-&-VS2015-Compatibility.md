**Building with Visual Studio 2017 (or VS2015 when both are installed) can be done, although you must use a [Supported Compiler](https://github.com/RegrowthStudios/SoACode-Public/wiki/Supported-Compilers).**

***
**Visual Studio 2017**

To use Visual Studio 2017 for development you must first insure that the vs2015 (v140) Platform Toolset is installed. This is _required_ for building with Visual Studio 2017, as the vs2017 (v141) Platform Toolset is currently [not supported](https://github.com/RegrowthStudios/Vorb/issues/116). The vs2015 (v140) Platform Toolset can be installed with the Visual Studio Installer.

Before running build.bat and generating your project files, you must edit build.bat:
Change line 118 in build.bat from:

`SET "CMAKE_COMMAND=cmake %CMAKE_PARAMS% " ../"`

to

`SET "CMAKE_COMMAND=cmake %CMAKE_PARAMS% -T v140 " ../"`
***

**Visual Studio 2015**

By default Visual Studio 2015 is supported, however if you have both vs2015 and vs2017 installed, (or just even the vs2017 (v141) Platform Toolset), then you must change your build.bat to support Visual Studio 2015 again.

Before running build.bat and generating your project files, you must edit build.bat:
Change line 118 in build.bat from:

`SET "CMAKE_COMMAND=cmake %CMAKE_PARAMS% " ../"`

to

`SET "CMAKE_COMMAND=cmake %CMAKE_PARAMS% -G "Visual Studio 14 2015 " ../"`